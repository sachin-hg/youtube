# Video Fundamentals — From Pixels to Files

## What Is a Video?

A video is just a sequence of still images (called **frames**) shown fast enough that your brain perceives motion. That's it. Like a flipbook.

**Example:**
A 2-hour movie at 24 frames per second contains:
```
2 hours × 60 minutes × 60 seconds × 24 frames = 172,800 frames
```
Each frame is a full photograph of the scene.

---

## Resolution — How Many Pixels?

A frame is made of a grid of tiny colored dots called **pixels** (short for "picture elements").

Resolution describes how many pixels are in that grid, expressed as width × height.

| Name | Width × Height | Total Pixels | Common Use |
|---|---|---|---|
| 240p | 426 × 240 | ~100K | Very poor connections |
| 360p | 640 × 360 | ~230K | Mobile on weak signal |
| 480p (SD) | 854 × 480 | ~410K | Standard definition TV era |
| 720p (HD) | 1280 × 720 | ~920K | HD — the minimum decent quality |
| 1080p (FHD) | 1920 × 1080 | ~2M | Full HD — the current standard |
| 4K (UHD) | 3840 × 2160 | ~8.3M | Ultra HD — 4× the pixels of 1080p |

**Why does "p" mean?** The "p" stands for **progressive scan** — all lines of the frame drawn at once (as opposed to "i" for interlaced, where alternating lines are drawn, an old TV technique you mostly don't need to worry about today).

**Why is it called "1080p" and not "1920p"?** Convention — the number refers to the vertical height, not the width.

---

## Frame Rate — How Fast?

**FPS (Frames Per Second)** — how many still images are shown per second.

| FPS | Usage |
|---|---|
| 24 fps | Cinema — the classic "film look" |
| 30 fps | TV, YouTube (default) |
| 60 fps | Sports, gaming, smooth motion |
| 120 fps | High-end gaming monitors, slow-motion capture |

**Why 24fps for movies?** It was the minimum speed at which motion looked continuous, and it was chosen because it minimized the cost of film. It became the aesthetic standard.

**Why does 60fps feel "too smooth" or "soap opera effect"?** Your brain associates 24fps with cinema and 60fps with cheap video cameras. High frame rate removes motion blur that our brains expect. Some people love it (sports), some hate it (drama).

---

## Bitrate — How Much Data Per Second?

**Bitrate** is how many bits of data are needed every second to represent the video.

**Units:**
- **bps** = bits per second
- **Kbps** = kilobits per second (1,000 bps)
- **Mbps** = megabits per second (1,000,000 bps)

**Important:** These are **bits**, not **bytes**. 1 byte = 8 bits. A 4 Mbps video consumes 0.5 MB per second of storage/bandwidth.

**Example bitrates:**

| Quality | Bitrate | Data per hour |
|---|---|---|
| 240p | 300 Kbps | ~130 MB |
| 720p | 2.5 Mbps | ~1.1 GB |
| 1080p | 5 Mbps | ~2.25 GB |
| 4K | 20 Mbps | ~9 GB |

**Why do we care?** A user on a 2 Mbps mobile connection cannot stream a 5 Mbps video without constant buffering. This is why Adaptive Bitrate (ABR) exists — see `03_adaptive_bitrate.md`.

---

## Codecs — The Magic of Compression

**The raw problem:** An uncompressed 1080p/30fps video frame is:
```
1920 × 1080 pixels × 3 bytes per pixel (RGB) = 6.2 MB per frame
At 30fps: 6.2 MB × 30 = 186 MB per second
For a 2-hour film: 186 MB × 7200 seconds = 1.3 TB
```

That's completely impractical. You can't stream 186 MB/s over the internet.

A **codec** (short for **co**der-**dec**oder) compresses video down to a fraction of this size by exploiting redundancy.

### How Compression Works — Two Key Tricks

**Trick 1: Spatial compression** (within a single frame)
A clear blue sky is thousands of pixels that are all nearly the same color. Instead of storing each pixel separately, store "this region is all #87CEEB blue." Similar to how a ZIP file compresses repeated text.

**Trick 2: Temporal compression** (between frames)
If you're watching someone talk, the background doesn't change from frame to frame. Instead of storing the full background in every frame, store it once and then only record what *changed* (the mouth moving, facial expressions).

This is the key insight of all modern video codecs.

---

### Keyframes vs Delta Frames (I-frames, P-frames, B-frames)

```
Frame sequence:   I  P  P  P  P  P  B  P  P  P  P  I  P  P ...
                  │                              │
              Keyframe                       Next keyframe
              (full image)                  (full image)
                      └── Delta frames ──┘
                          (only changes from previous frame)
```

- **I-frame (Intra frame) = Keyframe:** A complete image, compressed only spatially. Can be decoded independently. Large.
- **P-frame (Predicted frame):** Only stores what changed since the last I or P frame. Small.
- **B-frame (Bidirectional frame):** References both the previous AND next frame to predict what changed. Smallest, but requires the decoder to have future frames.

**GOP (Group of Pictures):** The sequence of frames between two keyframes. GOP size = how many frames between keyframes. Common: GOP = 2 seconds of video.

**Why does GOP matter for streaming?**
- You can only start playback at a keyframe (I-frame) — so segment boundaries must align with keyframes
- Seeking ("scrubbing") jumps to the nearest keyframe
- Shorter GOP = faster seek, but larger file size

---

### The Major Codecs

#### H.264 (also called AVC — Advanced Video Coding)
- Released 2003. The most widely supported codec in history.
- Supported by: literally every device — smart TVs from 2010, old Android phones, Apple devices, browsers, everything.
- Compression: decent. A 1080p/30fps stream needs ~4–8 Mbps.
- **When to use:** When you need maximum compatibility.

#### H.265 (also called HEVC — High Efficiency Video Coding)
- Released 2013. About 40–50% better compression than H.264 for the same quality.
- A 1080p/30fps stream needs ~2–4 Mbps (half of H.264).
- Patent licensing issues made adoption slower. Supported by modern devices but not all browsers.
- **When to use:** 4K content, mobile (saves bandwidth/battery), modern smart TVs.

#### AV1
- Released 2018. Developed by Google, Mozilla, Netflix, Amazon, and others as a royalty-free alternative to H.265.
- About 30% better compression than H.265.
- Supported by: Chrome, Firefox, Edge, modern Android. Safari added support in 2022.
- Very slow to encode (10–50× slower than H.264). Requires serious GPU acceleration.
- **When to use:** Modern browsers, when bandwidth is precious, future-facing deployments.

#### Comparison:

```
Same visual quality at 1080p/30fps:
  H.264:  5 Mbps
  H.265:  3 Mbps  (40% smaller)
  AV1:    2 Mbps  (60% smaller than H.264)
```

---

### Audio Codecs

#### AAC (Advanced Audio Coding)
- The standard for most streaming platforms (YouTube, Netflix, Apple Music).
- Better quality than MP3 at the same bitrate.
- Bitrates used: 64 Kbps (low quality) → 128 Kbps (standard) → 256 Kbps (high quality)

#### Opus
- Newer, open-source. Used by WebRTC (video conferencing).
- Excellent at very low bitrates (6–40 Kbps) — critical for conference calls.
- Adapts dynamically to network conditions.

---

## Container Formats — The Wrapper

A **codec** is the compression algorithm. A **container** (or file format) is the file that *wraps* the compressed video + audio + subtitles + metadata together.

Think of it like: the codec is the compressed content inside a ZIP file; the container is the ZIP file itself.

| Container | Extension | Common Codecs Inside |
|---|---|---|
| MP4 | .mp4 | H.264, H.265, AAC |
| Fragmented MP4 | .mp4 / .m4s | H.264, H.265, AV1, AAC — used in DASH/CMAF |
| MPEG-2 Transport Stream | .ts | H.264, AAC — used in HLS |
| MKV | .mkv | Almost anything |
| WebM | .webm | VP8/VP9/AV1, Opus — Chrome's preferred format |

**For streaming, the containers that matter are:**
- `.ts` — the old HLS format, still very widely used
- `.mp4` / `.m4s` — fragmented MP4, used in DASH and modern HLS (CMAF)

A single video on your platform is stored as **hundreds of small segment files** (not one big file), each 4–6 seconds of video. More on this in `02_streaming_protocols.md`.
