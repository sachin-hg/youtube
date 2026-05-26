# Conferencing Architecture — SFU, MCU, and P2P Mesh

## The Scaling Problem

A 1:1 video call with WebRTC is simple: Alice and Bob connect directly. But what happens when 10, 50, or 500 people need to be in the same call?

There are three architectures to choose from. Understanding why the first two fail leads you to the right answer.

---

## Architecture 1: P2P Mesh (Full Mesh)

Every participant connects directly to every other participant.

```
With 4 participants (Alice, Bob, Carol, Dave):

Alice ──────── Bob
  │  ╲      ╱  │
  │    ╲  ╱    │
  │    ╱  ╲    │
  │  ╱      ╲  │
Carol ─────── Dave

Each person: sends 3 streams, receives 3 streams
```

**Bandwidth math for 4 people at 720p (1.5 Mbps per stream):**
```
Each person uploads:   3 × 1.5 Mbps = 4.5 Mbps
Each person downloads: 3 × 1.5 Mbps = 4.5 Mbps

Total bandwidth consumed: 4 × 4.5 = 18 Mbps upload alone
```

**With 10 people:**
```
Each person uploads:   9 × 1.5 Mbps = 13.5 Mbps
Each person downloads: 9 × 1.5 Mbps = 13.5 Mbps

Your phone on LTE uploads max 5–10 Mbps. This is impossible.
```

**CPU problem:** Encoding one 720p stream uses significant CPU. Encoding 9 simultaneous streams for 9 different recipients? Your device overheats and lags.

**Conclusion:** P2P mesh works for 2–4 people maximum. Unusable beyond that.

---

## Architecture 2: MCU — Multipoint Control Unit

A central server receives all streams, **decodes them, composites them** into a single combined video (the "Brady Bunch" grid you see in Zoom screenshots), and sends that one combined video to each participant.

```
Alice ──video──► MCU ──combined grid──► Alice
Bob   ──video──►     ──combined grid──► Bob
Carol ──video──►     ──combined grid──► Carol

Each person: sends 1 stream, receives 1 stream
```

**Advantages:**
- Low bandwidth for participants (1 upload, 1 download regardless of group size)
- Works on weak connections

**Problems:**

**Massive server CPU cost:**
```
With 20 participants at 1080p:
  Server decodes: 20 × 1080p streams
  Server renders: composite 4×5 grid video
  Server encodes: 20 outputs at 1080p (one for each participant)

This requires a GPU or a cluster of CPUs per room.
Cost at scale: enormous.
```

**Added latency:** Decode → composite → re-encode adds 200–500ms. Feels sluggish.

**Rigid layout:** The server picks the grid. You can't let each participant choose who they want to see larger. Customization is hard.

**Conclusion:** MCU is used for large broadcasts and some enterprise systems, but the CPU cost makes it impractical for a general-purpose conferencing platform at scale.

---

## Architecture 3: SFU — Selective Forwarding Unit ✓

The SFU receives streams from each participant and **forwards** them — without decoding or re-encoding — to other participants.

```
Alice ──video──► SFU ──Alice's video──► Bob, Carol, Dave
Bob   ──video──►     ──Bob's video  ──► Alice, Carol, Dave
Carol ──video──►     ──Carol's video──► Alice, Bob, Dave

Each person: sends 1 stream, receives N-1 streams
SFU: just forwards UDP packets (no decode, no encode)
```

**Why "selective"?** In a 100-person call, you don't show 99 video tiles to each person. The SFU selects which streams to send:
- Active speaker → prioritize
- Off-screen participants → send audio only or nothing
- Pinned participant → send full quality

This is done without knowing the content of the packets (no decoding needed).

**Bandwidth math for 10 people at 360p (500 Kbps per stream):**
```
Each person uploads:   1 × 500 Kbps = 500 Kbps
Each person downloads: shows 8 tiles × 500 Kbps = 4 Mbps (manageable)

Server processes: 10 × 500 Kbps = 5 Mbps total
(just forwarding packets, minimal CPU)
```

**SFU CPU cost:** Tiny compared to MCU. A single SFU server can handle 100+ simultaneous rooms.

**Conclusion:** SFU is the right architecture for interactive video conferencing at scale. Zoom, Google Meet, Teams, Discord all use SFU architectures.

---

## Simulcast — Sending Multiple Quality Layers

The SFU's "selective forwarding" only works if there's something to select. Enter **simulcast**.

With simulcast, each sender transmits the **same video at 3 different quality levels simultaneously**:

```
Alice sends (all three, simultaneously):
  Stream A: 180p @ 150 Kbps  (tiny, for weak recipients)
  Stream B: 360p @ 500 Kbps  (medium, default)
  Stream C: 720p @ 1.5 Mbps  (full quality)

Alice's total upload: 150 + 500 + 1500 = 2150 Kbps ≈ 2.2 Mbps
```

The SFU receives all three layers from Alice. When forwarding to Bob:
- Bob is on fast WiFi → forward Stream C (720p)
- Bob is on slow LTE → forward Stream A (180p)
- Bob's bandwidth drops mid-call → switch from C to A instantly (no re-encoding)

This adaptation happens in real-time, per-recipient, without Alice doing anything.

**Why 3 layers and not 10?**
- More layers = more upload bandwidth for the sender
- 3 layers covers the practical range (garbage connection → decent → good)
- 2 layers is the minimum for meaningful adaptation

---

## SVC — Scalable Video Coding

SVC is an alternative to simulcast that achieves the same goal more efficiently.

**Simulcast problem:** Alice sends 3 independent streams. The base layer (180p) is encoded independently in Stream A AND is also present within Stream C. Duplicate work.

**SVC approach:** Encode layers *hierarchically*. The 360p layer is built on top of the 180p layer. The 720p layer is built on top of 360p:

```
Layer 0 (base): 180p encoded fully
Layer 1 (enhancment): "here's what you need to get from 180p to 360p"
Layer 2 (enhancement): "here's what you need to get from 360p to 720p"

Total bits: Less than 3 independent streams
```

The SFU can forward only Layer 0 to a weak recipient and Layers 0+1+2 to a strong recipient.

**Practical use:** VP9 and AV1 support SVC. H.264 supports a basic form (temporal SVC). In practice, simulcast with H.264 is more widely deployed today. SVC with AV1 is the future.

---

## Jitter Buffer — Absorbing Network Chaos

Even on a good network, UDP packets don't arrive perfectly evenly. They arrive with **jitter** — variation in arrival time:

```
Packet sent at:     t=0ms   t=20ms  t=40ms  t=60ms
Packet arrives at:  t=35ms  t=38ms  t=41ms  t=90ms
                    (late)  (just right) (early) (very late)
```

If you played packets the instant they arrived, the audio would sound like:
- `[silence 35ms] [word] [word] [word] [silence 49ms] [word]`
- Choppy, unintelligible.

The **jitter buffer** is a small buffer (50–200ms) that holds incoming packets and releases them at a steady rate:

```
Jitter buffer (200ms deep):
  Receives packets as they arrive (irregularly)
  Holds them
  Releases one packet every 20ms (steady, predictable)

Result: smooth audio playback despite network jitter
```

**Trade-off:** Deeper buffer = smoother audio, more latency. Shallower buffer = lower latency, more choppy audio if network is bad.

WebRTC's jitter buffer is **adaptive** — it automatically adjusts depth based on observed jitter.

---

## Packet Loss Concealment (PLC)

Even with a jitter buffer, packets get lost sometimes (UDP doesn't retry). When a packet is lost:

**Without PLC:** Silent gap (click/pop in audio, frozen frame in video)

**With PLC for audio:** The codec estimates what the missing audio probably was and synthesizes a replacement:
```
Received: "hello [LOST] world"
PLC estimates: the LOST was probably a vowel continuing the "o" sound
Plays:    "hello o world" → sounds like natural speech, maybe a bit muddy
```

Opus codec has excellent PLC. Even with 20% packet loss, Opus audio remains intelligible.

**For video:** If a frame packet is lost, the decoder shows the previous frame (freeze) or blends frames. Less noticeable than audio glitches because video has 30+ frames/sec — one missing frame is barely visible.

---

## Audio/Video Synchronization

In a video call, Alice's lips must sync with her voice. These travel as separate RTP streams:

```
Audio packets: timestamps in 48kHz clock
Video packets: timestamps in 90kHz clock
```

Both share an underlying wall-clock time via **NTP** (Network Time Protocol). The receiver uses timestamps to align them:

```
Audio packet with timestamp 48000 = 1 second into the call
Video packet with timestamp 90000 = 1 second into the call
→ Play these together
```

In practice, audio and video don't arrive at exactly the same time. The player maintains a sync algorithm that delays whichever arrives first and waits for the other. Humans can tolerate up to ~40ms audio-video lag without noticing; above 160ms it becomes obviously out of sync.

---

## SFU Frameworks — Don't Build From Scratch

Building a production SFU from scratch takes a team 1–2 years. Use an existing framework:

### LiveKit
- Open source (Apache 2.0), actively maintained
- Can self-host or use LiveKit Cloud
- Excellent simulcast and SVC support
- Built-in TURN, recording, room management
- SDKs for web, iOS, Android, Unity, React Native
- **Best choice for most new projects**

### mediasoup
- Open source, Node.js-based
- More low-level — you build the room logic yourself
- Very flexible; used by Jitsi
- Harder to operate than LiveKit

### Janus
- Open source, written in C
- Plugin-based architecture
- Good for custom requirements
- Requires more expertise

### For Scale
- Each SFU instance handles ~100 rooms or ~2000 participants
- Auto-scale: when a room is created, assign it to an SFU with capacity
- If an SFU dies, its rooms must be recreated (participants reconnect)
- A "room router" service tracks which SFU owns which room

---

## Recording Conference Calls

The SFU receives all media streams. Recording is "just" capturing those streams:

```
SFU room: Alice, Bob, Carol each sending video + audio

Recording process:
1. SFU writes each participant's RTP stream to disk
2. After call ends: post-process
   → Mux audio + video for each participant
   → Composite into a grid view (if desired)
   → Encode as MP4
3. Feed into VOD pipeline: transcoding → CDN → available for playback
```

This is cheaper than recording with an MCU because the SFU already has the raw streams. The composition happens offline, not in real-time.
