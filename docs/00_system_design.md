# Video Streaming Platform — Complete System Design

## What We're Building

A platform that handles three completely different types of video:

| Mode | Example | Latency Target | Protocol |
|---|---|---|---|
| Pre-recorded (VOD) | YouTube, Netflix | Doesn't matter | HLS / DASH |
| Live Stream | Coldplay concert, PM address | ≤ 2 seconds | LL-HLS / DASH-CMAF |
| Video Conference | Zoom, Google Meet | ≤ 150ms | WebRTC |

These are three separate pipelines. They share auth, CDN infrastructure, and monitoring — but the media path is completely different for each.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     CLIENT APPLICATIONS                         │
│   Browser | iOS | Android | TV | Windows | Mac                  │
└────────────────┬──────────────────────┬────────────────┬────────┘
                 │                      │                │
           VOD / Live             Live Stream       Conference
           (HLS/DASH)            (LL-HLS/CMAF)      (WebRTC)
                 │                      │                │
┌────────────────▼──────────────────────▼────────────────▼────────┐
│                        CDN LAYER                                │
│          (Cloudfront / Akamai / Fastly)                         │
└────────────────┬──────────────────────┬────────────────┬────────┘
                 │                      │                │
        ┌────────▼────────┐   ┌─────────▼──────┐  ┌─────▼──────┐
        │  VOD Ingest &   │   │  Live Ingest & │  │    SFU     │
        │  Transcoding    │   │  Real-time     │  │  Cluster   │
        │  Pipeline       │   │  Transcoding   │  │ (WebRTC)   │
        └────────┬────────┘   └─────────┬──────┘  └─────┬──────┘
                 │                      │                │
        ┌────────▼──────────────────────▼────────────────▼────────┐
        │               CORE SERVICES                             │
        │  API Gateway | Auth | Signaling | Metadata | Analytics  │
        └─────────────────────────────────────────────────────────┘
```

---

## Pipeline 1: Pre-recorded Video (VOD)

### Upload Flow

```
User ──HTTPS──► Upload Service (TUS resumable protocol)
                     │
                     ▼
              Object Storage (S3)
              raw/video-id/original.mp4
                     │
                     ▼
              Job Queue (Kafka/SQS)
              "transcode job: video-id"
```

The upload service uses the TUS protocol so that if a 4GB upload fails at 3.9GB, the user resumes from where it stopped — not from scratch. This is critical for mobile uploads on flaky connections.

---

### Transcoding Pipeline

```
Transcoding Workers (GPU fleet, auto-scaled)
        │
        ├── Split into chunks (GOP-aligned, ~30s each) → parallel workers
        │
        ├── Per chunk, encode all renditions in parallel:
        │       4K    → 15-25 Mbps  (3840×2160)
        │       1080p → 4-8 Mbps   (1920×1080)
        │       720p  → 2.5-4 Mbps (1280×720)
        │       480p  → 1-2 Mbps   (854×480)
        │       360p  → 0.5-1 Mbps (640×360)
        │       240p  → 0.2-0.5 Mbps
        │       Audio-only → 64/128 Kbps AAC
        │
        ├── Codecs:
        │       H.264  → broad compatibility (TVs, old devices)
        │       H.265  → better compression (newer devices)
        │       AV1    → best compression (modern browsers)
        │       → serve each client the best codec their device supports
        │
        ├── Package into HLS (.m3u8 + .ts) AND DASH (.mpd + .mp4/fmp4)
        │   Segment duration: 4–6 seconds
        │
        ├── Extract/generate thumbnails + sprite sheets
        │
        └── Push all segments + manifests → Object Storage
```

### Multi-language Audio

Each language is a separate audio rendition embedded in the master manifest:

```
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="en",NAME="English",URI="en/audio.m3u8"
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="hi",NAME="Hindi",URI="hi/audio.m3u8"
#EXT-X-MEDIA:TYPE=SUBTITLE,LANGUAGE="fr",NAME="French",URI="fr/subs.vtt"
```

The client switches audio tracks without re-fetching any video. The video stream is untouched. Language switch takes effect at the next segment boundary (~4–6s).

---

### CDN for VOD

```
Object Storage (Origin)
        │
        ▼
CDN Origin Shield (single region — protects origin from being hammered)
        │
        ▼
CDN Edge PoPs (100s globally)
        │
        ▼
Client
```

**Caching strategy:**

| Content | TTL | Why |
|---|---|---|
| Video segments (.ts/.mp4) | 1 year | Immutable content-addressed filenames |
| Master manifest | 5 min | May change if new rendition added |
| Media manifests | 1 min | Segment list is final once transcoded |
| Thumbnails | 7 days | Rarely change |

---

## Pipeline 2: Live Streaming (≤ 2s latency)

### Why Not Regular HLS?

Regular HLS uses 6-second segments → minimum 12–18s latency. You need **Low Latency HLS (LL-HLS)** or **DASH-CMAF** with chunked transfer.

### Ingest

```
Broadcaster
   │
   ├── OBS / Encoder ──RTMP/SRT──► Ingest Server (closest, by anycast routing)
   │
   └── Browser ──WebRTC──► Ingest Server → MediaStream extracted
```

- **RTMP** — old but universal (every encoder supports it)
- **SRT** — better for professional streamers, survives packet loss without killing stream
- Ingest servers are geographically distributed. Anycast DNS routes the broadcaster to the nearest server automatically.

---

### Real-time Transcoding

```
Ingest Server
    │
    ▼
Real-time Transcoder (1 GPU instance per stream)
    │
    ├── Encode to 3–4 bitrates simultaneously (GPU parallelism)
    │
    ├── Segment size: 1–2 seconds (vs 6s for VOD)
    │
    ├── LL-HLS: produce partial segments every 200–500ms
    │   → CDN starts serving these BEFORE the full segment is done
    │
    └── Push segments to CDN Origin via HTTP/2 as they are generated
```

**How 2-second latency is achieved:**

```
t=0ms    Encoder starts encoding a new 1-second segment
t=200ms  First partial segment ready → pushed to CDN → available to clients
t=400ms  Second partial segment → pushed
t=600ms  Third partial segment → pushed
...
t=1000ms Full segment complete

Client requests partial segments as they appear.
Effective latency ≈ 1–2 segment durations = 1–2 seconds.
```

---

### CDN for Live

```
Transcoder ──HTTP PUSH──► CDN Origin
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
                 PoP-Asia  PoP-EU    PoP-US
                    │
                millions of viewers
```

**Key differences from VOD CDN:**
- Manifest TTL: 1–2 seconds (client polls constantly for new segments)
- Segments pushed proactively to CDN before anyone requests them
- Chunked Transfer Encoding: CDN starts serving a segment before it's fully received from origin
- CDN must support LL-HLS (Fastly and Akamai do; not all CDNs do)

---

## Pipeline 3: Video Conference (Real-time)

### Why WebRTC?

WebRTC is UDP-based, browser-native, handles NAT traversal, and achieves sub-100ms latency. Nothing else comes close for real-time interactive communication.

### SFU Architecture

**Why not pure P2P mesh?** With 10 people, each person uploads 9 streams. That's 90 video streams total — kills mobile bandwidth.

**Why not MCU (mixing server)?** Server decodes all streams and composites them into one video. Massive CPU cost, adds 200–500ms latency.

**SFU (Selective Forwarding Unit):** Each participant uploads once to the SFU. SFU forwards the right streams to each participant. No decoding or re-encoding.

```
┌─────────────────────────────────────────────────────────────┐
│                    CONFERENCE ROOM                          │
│                                                             │
│  Alice ──WebRTC──► SFU ──WebRTC──► Bob                     │
│  Bob   ──WebRTC──► SFU ──WebRTC──► Alice                   │
│  Carol ──WebRTC──► SFU ──WebRTC──► Alice, Bob              │
│                                                             │
│  Each person: sends 1 stream, receives N-1 streams          │
└─────────────────────────────────────────────────────────────┘
```

### Simulcast

Alice sends three quality layers simultaneously:

```
Layer 0: 180p  @ 150 Kbps   (for viewers on poor connections)
Layer 1: 360p  @ 500 Kbps   (default)
Layer 2: 720p  @ 1.5 Mbps   (for viewers on good connections)
```

The SFU selects which layer to forward to each recipient based on their available bandwidth. No re-encoding — just forwarding the right UDP packets.

---

### Connection Establishment

```
Client A               Signaling Server (WebSocket)          SFU
   │                           │                              │
   │── join room ─────────────►│                              │
   │                           │                              │
   │◄── SFU address ───────────│                              │
   │                           │                              │
   │── SDP Offer ─────────────────────────────────────────►  │
   │◄── SDP Answer ───────────────────────────────────────── │
   │                           │                              │
   │   ICE candidates exchanged via signaling server          │
   │                           │                              │
   └───────── UDP media (DTLS-SRTP encrypted) ──────────────►│
                               │
                             SFU forwards to all other participants
```

### STUN / TURN

- **STUN servers:** Tell a client its own public IP address (needed when behind a router/NAT). Free, minimal bandwidth.
- **TURN servers:** Relay UDP packets when two clients can't connect directly (e.g., both behind strict firewalls). ~15–20% of connections need this. Expensive — every media packet goes through your server.

---

## Adaptive Bitrate (ABR)

### The Core Loop

```
while (playing):
    bandwidth = measure_last_3_segment_downloads()  // bytes ÷ time
    buffer   = seconds_of_video_buffered_ahead()

    if buffer < LOW_THRESHOLD (4s):
        quality = lowest_safe_for_bandwidth(bandwidth × 0.8)
    elif buffer > HIGH_THRESHOLD (20s) and bandwidth supports upgrade:
        quality = upgrade_one_level()
    else:
        quality = maintain_current()

    request_next_segment(quality)
```

Buffer level is a more reliable signal than raw bandwidth (which fluctuates wildly). BOLA (Buffer Occupancy based Lyapunov Algorithm), used by Shaka Player, optimizes purely around the buffer.

### Pre-buffering Strategy

| Mode | Buffer Target | Why |
|---|---|---|
| VOD | 20–30 seconds | Smooth playback, absorb network dips |
| Live | 2–4 seconds | More buffer = more latency |
| Conference | 50–200ms jitter buffer | Absorb packet reorder, not pre-buffer |

**VOD startup sequence:**
1. Fetch first 1–2 segments at lowest quality (fast first frame)
2. Play immediately once 2–4s is buffered
3. Ramp up quality as buffer fills
4. Pre-fetch first 3–5 segments of next queued video silently

---

## Client by Platform

| Platform | VOD/Live Player | Conference | Notes |
|---|---|---|---|
| Web (Chrome/Firefox) | HLS.js or Shaka Player | WebRTC native API | Full support |
| Safari (iPhone/Mac) | AVPlayer / native HLS | WebRTC native API | No MSE on iOS, must use native HLS |
| Android | ExoPlayer / Media3 | WebRTC Android SDK | Full DASH+HLS support |
| Smart TV (Tizen/webOS) | Shaka Player | Not applicable | Lower resolution caps |
| Windows/Mac app | Electron + web stack | Same as web | Wraps the browser |

---

## DRM (Content Protection)

```
Widevine  → Chrome, Android, Firefox
FairPlay  → Safari, iOS
PlayReady → Edge, Smart TVs

Flow:
Client ─── license request + auth token ───► License Server
                                              ↓
                                  Validates token, returns decryption key
                                              ↓
Client decrypts segments inside CDM (Content Decryption Module)
The decryption key never touches JavaScript — fully sandboxed
```

Use a managed DRM provider (EZDRM, Axinom) rather than building this.

---

## Server Summary

| Server | Role | Scaling |
|---|---|---|
| Upload Service | Chunked ingest via TUS | Stateless, horizontal |
| Transcoding Workers | GPU encoding, segment packaging | Job queue, auto-scale |
| Ingest Servers (live) | RTMP/SRT/WebRTC receiver | Anycast, per-region |
| Live Transcoders | Real-time encode + CDN push | 1 instance/stream, auto-scale |
| SFU Cluster | WebRTC media forwarding | Room-affinity, auto-scale |
| Signaling Server | WebRTC connection setup (WebSocket) | Stateful, sticky sessions |
| API Gateway | Auth, routing, rate limiting | Stateless, horizontal |
| Metadata Service | Video catalog, user data | Read replicas |
| License Server | DRM key issuance | Stateless, horizontal |
| TURN Servers | WebRTC NAT relay | Per-region, capacity-limited |

---

## CDN — Full Request Lifecycle

```
1. Client DNS query → CDN resolves to nearest PoP IP (anycast or GeoDNS)

2. Client: GET https://cdn.example.com/video123/720p/seg047.ts

3. CDN edge node:
   ├── Cache HIT  → serve from memory/disk instantly
   └── Cache MISS → fetch from Origin Shield
                        └── MISS → fetch from S3 origin
                                   (only for the very first viewer)

4. Segment cached at edge, all subsequent viewers from that PoP get it instantly

5. For live: transcoder PUSHes new segments to origin proactively →
   edge pre-populates cache before anyone requests
```

**Origin Shield** is a single intermediate caching layer. Without it, 500 CDN edge nodes would all simultaneously hammer your S3 origin when a popular video misses cache.

---

## Monitoring & QoE

Every client sends telemetry:

```json
{
  "event": "bitrate_switch",
  "from": "720p",
  "to": "360p",
  "buffer_level_seconds": 2.1,
  "estimated_bandwidth_bps": 1800000,
  "cdn_node": "edge-mumbai-03",
  "session_id": "abc123"
}
```

Key metrics:
- **Rebuffering ratio** — stall time ÷ total play time — target < 0.1%
- **Startup time** — time from press-play to first frame — target < 2s
- **Average served bitrate** — higher = better quality
- **Quality switches per minute** — too many means ABR needs tuning

Feed into Grafana dashboards backed by ClickHouse or Druid (time-series databases built for billions of events per day).
