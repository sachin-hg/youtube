# Server Infrastructure — The Backend Machinery

## What Is a Server?

A server is just a computer that runs continuously, waiting to respond to requests. Unlike your laptop (which you use interactively), a server typically:
- Has no screen/keyboard (you connect remotely)
- Runs 24/7
- May be one of thousands of identical machines in a data center
- Is optimized for network throughput and uptime, not general use

In cloud computing, you rent servers by the hour rather than buying hardware.

---

## Object Storage (S3)

### What Is It?

**Object Storage** (the most famous example is **Amazon S3** — Simple Storage Service) is a way to store and retrieve large files over HTTP.

Think of it as a giant hard drive in the cloud, accessible via URL:

```
Upload a file:
  PUT https://bucket-name.s3.amazonaws.com/videos/movie123/segment001.ts
  [file contents in request body]
  → Returns: 200 OK

Download a file:
  GET https://bucket-name.s3.amazonaws.com/videos/movie123/segment001.ts
  → Returns: [file contents]
```

### How It Differs From a Regular Filesystem

| Regular Filesystem | Object Storage |
|---|---|
| Folders → files (hierarchy) | Flat namespace (no real folders, just key names) |
| Modify files in place | Write once, replace entirely |
| Fast random access within files | Designed for whole-file reads |
| Limited to one machine | Scales to exabytes, any machine can access |
| Breaks if the machine fails | 99.999999999% durability (11 nines) |

**"11 nines" durability** means if you store 10 billion files on S3, you'd expect to lose 1 file per 100 years. S3 achieves this by storing multiple copies across multiple data centers automatically.

### Storage Structure for Video

```
s3://your-bucket/
├── raw/
│     movie123/
│         original.mp4          ← uploaded by user, not served publicly
│
├── transcoded/
│     movie123/
│         master.m3u8            ← HLS master manifest
│         720p/
│             playlist.m3u8
│             seg001.ts
│             seg002.ts
│         1080p/
│             playlist.m3u8
│             seg001.ts
│         en/
│             audio_playlist.m3u8
│             audio001.ts
│         hi/
│             audio_playlist.m3u8
│             audio001.ts
│
└── thumbnails/
      movie123/
          thumb_00m00s.jpg
          thumb_00m30s.jpg
```

**Alternatives to S3:** Google Cloud Storage (GCS), Azure Blob Storage, Cloudflare R2 (cheaper egress). All work similarly.

---

## Transcoding — Converting Video

### What Is Transcoding?

**Transcoding** = taking a video in one format/quality and converting it to another.

An uploaded file might be:
- A 4K file from a professional camera (ProRes codec, 800 Mbps)
- A 1080p MP4 from a phone (H.264, 20 Mbps)
- A 720p MOV from a Mac

You need to:
1. Convert all of them to standardized formats (H.264 + H.265 + AV1)
2. Produce multiple quality renditions (240p through 4K)
3. Package them for HLS and DASH
4. Extract audio tracks for each language

This process is CPU/GPU-intensive and time-consuming (a 2-hour movie can take 30–60 minutes to transcode).

### FFmpeg

**FFmpeg** is the open-source Swiss Army knife for video processing. Nearly every video platform (YouTube, Netflix, Facebook) uses it internally.

```bash
# Convert to 720p H.264 HLS
ffmpeg \
  -i input.mp4 \              # input file
  -vf scale=1280:720 \        # resize to 720p
  -c:v libx264 \              # video codec: H.264
  -b:v 2500k \                # video bitrate: 2.5 Mbps
  -c:a aac \                  # audio codec: AAC
  -b:a 128k \                 # audio bitrate: 128 Kbps
  -hls_time 6 \               # segment duration: 6 seconds
  -hls_segment_filename 720p/seg%03d.ts \
  720p/playlist.m3u8
```

### GPU Transcoding — Making It Fast

Software (CPU) transcoding is slow. A 2-hour film might take 4 hours on a CPU.

Modern GPUs have dedicated video encoding chips that are 10–50× faster:

- **NVENC** (NVIDIA) — on AWS `p3` instances, on consumer NVIDIA cards
- **AMD VCE** (AMD) — similar to NVENC
- **VideoToolbox** (Apple Silicon/M1/M2) — excellent AV1 encoding

```bash
# GPU-accelerated H.264 with NVENC (NVIDIA)
ffmpeg \
  -hwaccel cuda \             # use NVIDIA GPU for decoding
  -i input.mp4 \
  -c:v h264_nvenc \           # NVIDIA hardware H.264 encoder
  -preset fast \
  -b:v 2500k \
  output_720p.ts
```

A 2-hour film can transcode in 10–20 minutes with GPU acceleration.

### Parallel Transcoding

For large videos, you don't wait for the whole video to finish before starting. Split into 30-second chunks, process in parallel:

```
2-hour movie = 240 × 30-second chunks

Worker 1: transcode chunks 1–40    (chunk 1 to 20 minutes)
Worker 2: transcode chunks 41–80   (chunk 20 to 40 minutes)
Worker 3: transcode chunks 81–120  (chunk 40 to 60 minutes)
...

All workers finish simultaneously → stitch together → done in ~10 minutes total
instead of ~60 minutes sequentially
```

**"GOP-aligned" splitting:** Chunks must be split at keyframes (I-frames) to ensure each chunk is independently decodable. FFmpeg handles this automatically with the right flags.

---

## Job Queues — Managing Work Asynchronously

### The Problem

A user uploads a 4GB video. Transcoding takes 20 minutes. You can't make them wait at an HTTP endpoint for 20 minutes — the connection would time out.

**Solution:** Decouple upload from transcoding with a **job queue**.

```
Upload request:
1. User uploads → Upload Service receives file, stores in S3
2. Upload Service → puts a job in the queue: "transcode video-id-123"
3. Returns to user: "Upload complete! Processing will take ~20 minutes"

Meanwhile:
4. Transcoding Worker → picks up the job from the queue
5. Downloads raw file from S3
6. Transcodes all renditions
7. Uploads segments to S3
8. Marks job as complete in database
9. User is notified via websocket/email: "Your video is ready!"
```

The queue decouples the two services. The upload service doesn't know or care how many workers exist. Workers don't care about uploads — they just process whatever's in the queue.

### Kafka

**Apache Kafka** is a high-throughput, distributed message queue used by most large-scale streaming platforms.

```
Producer (Upload Service)        Kafka                Consumer (Transcoding Worker)
         │                         │                            │
         │── publish message ──────►│                            │
         │   {"video_id": "123",    │── deliver to consumer ────►│
         │    "s3_path": "raw/..."}  │                            │
```

**Key Kafka concepts:**

- **Topic:** A named channel (e.g., `transcoding-jobs`, `notifications`)
- **Producer:** Something that writes messages to a topic
- **Consumer:** Something that reads messages from a topic
- **Consumer group:** Multiple workers reading from the same topic — Kafka distributes messages so each job goes to exactly one worker
- **Retention:** Kafka keeps messages for a configurable period (7 days default). If a worker crashes, the job can be retried.

**Why Kafka over a simple database queue?**
- Handles millions of messages per second
- Messages are never lost (replicated across servers)
- Can replay historical messages (useful for reprocessing)

### SQS

**Amazon SQS** (Simple Queue Service) is AWS's managed queue. Simpler than Kafka, easier to operate, sufficient for most video platforms at startup:

```
SQS Queue: "transcoding-jobs"
[job1][job2][job3][job4][job5]

Worker 1 polls: "give me a job" → receives job1, processes it
Worker 2 polls: "give me a job" → receives job2, processes it
(Kafka pushes; SQS workers pull — different model)
```

When to use what:
- SQS: simpler, managed, great for < 1M messages/day
- Kafka: complex, self-managed or Confluent Cloud, great for > 10M messages/day, need replay

---

## Load Balancer — Distributing Traffic

A single server handles maybe 1,000–10,000 requests per second. Your platform needs to handle millions. **Load balancers** distribute requests across multiple servers.

```
Internet
    │
    ▼
Load Balancer (single entry point, e.g., AWS ALB or Nginx)
    │
    ├── Server 1  (handles requests 1, 4, 7, 10...)
    ├── Server 2  (handles requests 2, 5, 8, 11...)
    └── Server 3  (handles requests 3, 6, 9, 12...)
```

**Load balancing algorithms:**
- **Round Robin:** request 1 → server 1, request 2 → server 2, etc.
- **Least Connections:** new request goes to whichever server has fewest active connections
- **IP Hash:** same user always hits the same server (needed for stateful services)

**Health checks:** Load balancer pings each server every few seconds (`GET /health`). If a server returns an error or doesn't respond, it's removed from rotation automatically. This is how the system survives server failures without downtime.

---

## Stateless vs Stateful Services

**Stateless service:** Doesn't remember anything between requests. Each request contains all the information needed to process it.

```
Upload Service (stateless):
Request: "Here's my JWT auth token + the video file chunk"
Server: validates token, stores chunk in S3, returns success
No memory of this request needed for future requests

→ Any of 100 Upload Service instances can handle any request
→ Load balancer can route freely
→ A server can crash and restart with no consequence
```

**Stateful service:** Maintains state that future requests depend on.

```
WebRTC Signaling Server (stateful):
Connection 1: Alice joins room "abc" → server stores "Alice is in room abc"
Connection 2: Bob joins room "abc" → server knows Alice is there, notifies her

→ Alice's WebSocket MUST stay connected to the SAME server
→ If the server crashes, Alice and Bob must reconnect
→ Harder to scale (must use sticky sessions or shared state in Redis)
```

**Sticky sessions:** A load balancer feature where the same client always hits the same server (based on a cookie or client IP). Required for stateful services.

**Alternative:** Move state to a shared store (Redis) that all instances access. Then stateless instances can handle any request.

---

## Auto-scaling — Growing and Shrinking

Cloud servers can be provisioned in minutes. Auto-scaling automatically adjusts the number of servers based on load:

```
Normal hours (3pm):
  5 transcoding workers running
  Queue depth: 10 jobs → workers are keeping up

Release of a popular movie (8pm):
  500 users upload videos simultaneously
  Queue depth: 300 jobs → workers falling behind

Auto-scaler triggers:
  → Queue depth > 50 jobs? Add workers.
  → Provisions 20 additional transcoding workers within 5 minutes
  → Workers drain the queue

After the rush (11pm):
  Queue depth: 0 → workers idle
  Auto-scaler removes idle workers → saves money
```

**AWS Auto Scaling Groups** handle this automatically for EC2 instances.

---

## TUS Protocol — Resumable Uploads

**TUS** (Tus Uploadable Specification — the recursive acronym) is an open protocol for resumable file uploads.

The problem: A user tries to upload a 4GB video over mobile WiFi. At 3.8GB, the connection drops. Without TUS, they must start over from 0.

**TUS flow:**
```
1. Client: POST /upload (create upload, get upload URL)
   Server: "Your upload is at /upload/abc123"

2. Client: PATCH /upload/abc123
   Header: "Upload-Offset: 0"
   Body: [first 100MB of file]
   Server: "Received 100MB, offset now at 100MB"

3. Client: PATCH /upload/abc123
   Header: "Upload-Offset: 100MB"
   Body: [next 100MB]
   Server: "Received 200MB"
   ...

[Connection drops at 3.8GB]

4. Client reconnects, asks: HEAD /upload/abc123
   Server: "You're at 3.8GB"

5. Client resumes: PATCH /upload/abc123
   Header: "Upload-Offset: 3.8GB"
   Body: [remaining 200MB]
```

The server stores chunks in S3 with the offset as the key. Only the last chunk needs to be re-uploaded after an interruption.

---

## API Gateway — The Front Door

All external requests (from browsers, mobile apps) go through an **API Gateway** before reaching internal services.

The API Gateway handles:

**Authentication:** Validate JWT tokens (see `10_drm.md` for auth context)
**Rate limiting:** "This user can make 100 API calls per minute"
**Routing:** `/api/videos/*` → Video Service, `/api/users/*` → User Service
**SSL termination:** Handles HTTPS; internal services use plain HTTP
**Logging:** Every request is logged centrally

```
Internet
    │
    ▼
API Gateway (validates auth, rate limits, routes)
    │
    ├── /api/upload  → Upload Service
    ├── /api/videos  → Video Metadata Service
    ├── /api/rooms   → Conference Signaling Service
    └── /api/search  → Search Service
```

**AWS API Gateway**, **Kong**, and **Nginx** are common choices.
