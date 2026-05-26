# Adaptive Bitrate (ABR) — How the Player Decides Quality

## The Problem

The internet is not a stable pipe. Your bandwidth fluctuates constantly:

```
Time →   0s    5s    10s   15s   20s   25s   30s
Speed:   10    10    10    2     1.5   8     10   Mbps
                          ^WiFi interference or cell tower handoff
```

If your platform always streams 1080p (5 Mbps) and the network drops to 1.5 Mbps, the player runs out of video to show. It **stalls** (buffers). The user sees a spinning circle. That's the worst possible experience.

**Adaptive Bitrate (ABR)** solves this by dynamically switching video quality to match the available network speed — automatically, invisibly, and without stopping playback.

---

## Renditions — Multiple Versions of the Same Video

After transcoding, you don't have one video file. You have many:

```
The same movie, encoded at different quality levels:

240p  → 300 Kbps  → needs 0.3 Mbps
360p  → 700 Kbps  → needs 0.7 Mbps
480p  → 1.5 Mbps  → needs 1.5 Mbps
720p  → 2.5 Mbps  → needs 2.5 Mbps
1080p → 5.0 Mbps  → needs 5.0 Mbps
4K    → 20.0 Mbps → needs 20.0 Mbps
```

Each of these is called a **rendition**. All renditions are stored on the CDN. The client chooses which one to download at any moment based on its current network speed.

---

## How Segments Enable Seamless Switching

The video is split into small segments (typically 4–6 seconds each for VOD). Each rendition has the exact same number of segments, covering the same time ranges:

```
Segment 1 = seconds 0–6 of the movie
Segment 2 = seconds 6–12 of the movie
...

720p/segment001.ts  → 0–6 seconds at 720p
1080p/segment001.ts → 0–6 seconds at 1080p (same content, higher quality)
360p/segment001.ts  → 0–6 seconds at 360p
```

The player can switch renditions at any segment boundary. After finishing a 720p segment, it can fetch the next one at 1080p. The decoder handles the quality change smoothly — the content is continuous.

---

## The ABR Loop — What the Player Does

The player runs this loop continuously:

```python
while playing:
    # Measure current network speed
    # (download speed of the last few segments)
    bandwidth_estimate = measure_download_speed()

    # Check buffer health
    buffer_seconds = how_much_video_is_buffered_ahead()

    # Make a quality decision
    if buffer_seconds < 4:
        # DANGER: about to run out of video
        # Drop quality immediately to keep video playing
        target_quality = safest_quality_for(bandwidth_estimate × 0.7)

    elif buffer_seconds > 25 and bandwidth supports upgrade:
        # Buffer is healthy, we can afford better quality
        target_quality = upgrade_one_level()

    else:
        # Keep current quality, stay stable
        target_quality = current_quality

    # Request the next segment at the chosen quality
    fetch_segment(segment_number + 1, target_quality)
```

**Why use a safety margin (0.7×)?** Bandwidth estimates are noisy. If you estimate 3 Mbps and the 1080p stream needs 5 Mbps, you're in trouble. Always leave headroom.

---

## ABR Algorithms — Different Schools of Thought

### 1. Throughput-Based ABR

The simplest approach: measure how fast the last segment downloaded, use that to predict future speed.

```
Downloaded segment: 1.5 MB in 0.5 seconds
Estimated bandwidth: 1.5 MB / 0.5s = 3 MB/s = 24 Mbps
→ Can easily support 1080p (5 Mbps)
```

**Problem:** Bandwidth fluctuates wildly. A single slow segment might be a momentary blip, not a real drop. Purely throughput-based algorithms cause too many unnecessary quality switches.

---

### 2. Buffer-Based ABR (BOLA)

**BOLA** = Buffer Occupancy based Lyapunov Algorithm (fancy name, simple idea).

Instead of directly watching bandwidth, watch the buffer level. The buffer is a more *stable* signal:

```
Buffer level → Quality mapping:

Buffer < 4s   → lowest quality (emergency mode)
Buffer 4–8s   → 360p
Buffer 8–16s  → 720p
Buffer > 16s  → 1080p (reward stable buffer with better quality)
```

The insight: if the buffer is steadily growing, the network is faster than what you're streaming. Go up. If the buffer is shrinking, slow down. The buffer acts as a shock absorber.

**Used by:** Shaka Player (Google's open-source player).

---

### 3. Hybrid ABR

Modern players combine both signals:
- Use throughput for fast reaction to big changes (network drops to 0)
- Use buffer for stable steady-state quality decisions
- Apply machine learning (Netflix's Pensieve project) to learn optimal decisions from historical data

---

## Startup Sequence — Getting the First Frame Fast

Users are impatient. Research shows that every 100ms added to startup time increases abandonment. The ABR strategy at startup is:

```
Press Play
    │
    ▼
1. Start at lowest quality (240p or 360p)
   → This downloads fast → first frame appears in <2 seconds
    │
    ▼
2. Download 3–5 seconds of that low-quality video
   → Enough to start playing without interruption
    │
    ▼
3. Play starts immediately at low quality
    │
    ▼
4. While playing, measure bandwidth and ramp up quality:
   360p → 480p → 720p → 1080p
   (Each step happens when buffer is healthy)
    │
    ▼
5. After ~30 seconds, reached optimal quality for the connection
```

This is why YouTube and Netflix sometimes look a bit blurry for the first few seconds then sharpen up — that's intentional.

---

## Pre-buffering — Smoothing the Experience

**Buffer** = video downloaded and ready to play, but not shown yet. Shown when the "current" playback position catches up to it.

```
Playback position:  0s ─────►  10s
Buffer end:         0s ──────────────────────────────► 35s
                                └───────────────────┘
                                    25 seconds buffered ahead
```

This 25-second cushion means if your network goes away entirely, you have 25 seconds before you'd see a stall. In practice, the network usually recovers within that window.

**Pre-buffering strategy for VOD:**
- Keep 20–30 seconds of buffer ahead during playback
- If buffer drops below 4–8 seconds, drop quality aggressively
- Never let buffer reach 0 (that's the stall)

**Pre-buffering for the next video:**
Netflix and YouTube pre-fetch the first few seconds of the next recommended video *while you're still watching the current one*. When you click, the video appears to start instantly.

```
User watching Video A (at 90% completion)
→ Platform predicts they'll click Video B next
→ Starts silently downloading the first 5 segments of Video B
→ User clicks Video B: starts playing instantly (already buffered)
```

---

## Segment Duration Trade-offs

| Segment Duration | Pros | Cons |
|---|---|---|
| 2 seconds | Fast quality switching, lower startup time | More HTTP requests, worse compression |
| 6 seconds | Fewer requests, better compression | Slower quality switch (waits up to 6s) |
| 1–2s (Live) | Low latency | More server/CDN load |
| 4–6s (VOD) | Sweet spot for efficiency | Standard for most platforms |

**Why does shorter = faster quality switching?**
Quality only changes at segment boundaries. If segments are 6 seconds, you might wait up to 6 seconds after deciding to switch quality before the switch actually happens. With 2-second segments, you switch in ≤2 seconds.

---

## Language Switching — Why It Doesn't Rebuffer

When you switch from English to Hindi audio mid-video:

```
Before switch:
  Video:  720p/video_segment042.ts  ← playing from CDN
  Audio:  en/audio_segment042.ts   ← playing from CDN

User selects Hindi

After switch:
  Video:  720p/video_segment043.ts  ← unchanged, continues
  Audio:  hi/audio_segment043.ts   ← starts fetching from Hindi path

Video was never touched. Only the audio URL changed.
The switch happens at the next segment boundary (up to 6 seconds later).
```

This works because HLS/DASH store audio and video in separate tracks. The player manages them independently. The video stays in the buffer while the player switches the audio source.

**Why live streams can't switch language:**
Live streams don't buffer enough audio ahead to make a seamless switch. The audio encoding of multiple languages adds significant CPU/cost for real-time encoding. Not worth it for a live event where everyone's listening to the same broadcast.
