# Client Players — How Video Plays in the Browser and on Devices

## The Challenge

You can't just put an `<video src="movie.mp4">` tag and call it a day. That would:
- Download the entire file before playing (no streaming)
- Use one quality (no ABR)
- Not work with HLS or DASH (browsers don't speak `.m3u8` or `.mpd` natively — except Safari)
- Not handle DRM, multiple audio tracks, or subtitles

You need a **video player library** that implements ABR, speaks HLS/DASH, manages the buffer, and talks to the browser's media APIs.

---

## MSE — Media Source Extensions

**MSE** (Media Source Extensions) is a browser API that lets JavaScript feed video data to the browser's video decoder piece by piece, rather than giving it a whole file.

Without MSE:
```html
<video src="https://cdn.example.com/movie.mp4"></video>
<!-- Browser downloads the entire MP4 file, then plays it -->
```

With MSE:
```javascript
const video = document.getElementById('myVideo');
const mediaSource = new MediaSource();
video.src = URL.createObjectURL(mediaSource); // hook up the pipe

mediaSource.addEventListener('sourceopen', () => {
    const sourceBuffer = mediaSource.addSourceBuffer('video/mp4; codecs="avc1.42E01E"');
    
    // Fetch and append segments one by one
    fetch('/720p/segment001.ts').then(r => r.arrayBuffer()).then(data => {
        sourceBuffer.appendBuffer(data); // feed to decoder
    });
});
```

MSE gives the player library full control over:
- Which segments to fetch (ABR decisions)
- When to fetch them (buffering strategy)
- Which codec and quality to use

**MSE limitation:** Safari on iOS does not support MSE. iOS must use native HLS playback via `<video src="master.m3u8">` and AVPlayer under the hood. This is why the HLS format is non-negotiable — Safari requires it natively.

---

## HLS.js

**HLS.js** is an open-source JavaScript HLS player library created by Dailymotion, now maintained by the community. It runs in the browser on top of MSE.

**What it does:**
1. Fetches and parses the `.m3u8` manifest
2. Decides which quality rendition to download (ABR)
3. Fetches segments from CDN
4. Feeds them to the browser via MSE
5. Monitors buffer health and adjusts quality in real-time

```html
<video id="video"></video>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
  const video = document.getElementById('video');
  if (Hls.isSupported()) {
    const hls = new Hls({
      maxBufferLength: 30,        // buffer up to 30s ahead
      startLevel: -1,             // auto-start at best quality for bandwidth
    });
    hls.loadSource('https://cdn.example.com/movie123/master.m3u8');
    hls.attachMedia(video);
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    // Safari: use native HLS
    video.src = 'https://cdn.example.com/movie123/master.m3u8';
  }
</script>
```

**HLS.js is HLS-only.** If you also need DASH, use Shaka Player.

**Used by:** Twitter, Twitch, Vimeo, many others.

---

## Shaka Player

**Shaka Player** is Google's open-source video player. It supports both **HLS and DASH**, and has first-class **DRM support** (Widevine, FairPlay, PlayReady).

```javascript
const player = new shaka.Player(videoElement);

// Configure DRM
player.configure({
    drm: {
        servers: {
            'com.widevine.alpha': 'https://license.example.com/widevine',
            'com.apple.fps.1_0': 'https://license.example.com/fairplay',
        }
    },
    streaming: {
        bufferingGoal: 30,         // keep 30s buffered
        rebufferingGoal: 2,        // resume after 2s stall if enough buffered
    }
});

// Load content (HLS or DASH, Shaka detects automatically)
await player.load('https://cdn.example.com/movie123/master.m3u8');
```

**Shaka's ABR — BOLA algorithm:**
Shaka uses BOLA (Buffer Occupancy based Lyapunov Algorithm), which watches buffer levels rather than raw bandwidth measurements to make more stable quality decisions.

**Used by:** YouTube (internally), Google's own products. Good for any platform needing DRM + multi-format support.

---

## ExoPlayer / Media3 (Android)

**ExoPlayer** (now called **Media3 ExoPlayer** after Google rebranded it) is Android's primary open-source video player. Built by Google for Android.

- Full HLS and DASH support with ABR
- Hardware-accelerated decoding (uses Android's MediaCodec API)
- DRM via Widevine (built into Android)
- Handles audio focus (pausing when a call comes in)
- Works with Android TV, Chromecast

```kotlin
val player = ExoPlayer.Builder(context).build()
playerView.player = player  // bind to UI

// Create a media item from HLS URL
val mediaItem = MediaItem.Builder()
    .setUri("https://cdn.example.com/movie123/master.m3u8")
    .setMimeType(MimeTypes.APPLICATION_M3U8)
    .setDrmConfiguration(
        MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID)
            .setLicenseUri("https://license.example.com/widevine")
            .build()
    )
    .build()

player.setMediaItem(mediaItem)
player.prepare()
player.play()
```

The YouTube Android app is built on ExoPlayer. It's the de facto standard for Android video.

---

## AVPlayer (iOS / macOS)

**AVPlayer** is Apple's native media player framework for iOS, macOS, tvOS.

- Built into the OS — no external dependency
- Native HLS support (no MSE needed on iOS)
- Hardware decoding
- FairPlay DRM (Apple's DRM)
- AirPlay support built in

```swift
import AVKit

// Create player with HLS URL
let url = URL(string: "https://cdn.example.com/movie123/master.m3u8")!
let player = AVPlayer(url: url)
let playerViewController = AVPlayerViewController()
playerViewController.player = player

present(playerViewController, animated: true)
player.play()
```

**Why iOS needs native HLS:**
Safari on iPhone does not support MSE. JavaScript-based players (HLS.js, Shaka) cannot work on iOS Safari. Apple restricts video decoding to AVPlayer for battery and DRM reasons. Therefore, you **must** support HLS — Safari/iOS won't play DASH-only content.

---

## Service Workers — Offline and Caching

A **Service Worker** is a JavaScript script that runs in the background in the browser, separate from your web page. It can intercept network requests and serve cached content.

For video streaming, Service Workers enable:

**Pre-caching the next video:**
```javascript
// In service worker:
self.addEventListener('fetch', event => {
    // When browser requests a video segment
    if (event.request.url.includes('/segments/')) {
        event.respondWith(
            caches.match(event.request).then(cached => {
                return cached || fetch(event.request).then(response => {
                    // Cache it for future use
                    caches.open('video-cache').then(cache => cache.put(event.request, response.clone()));
                    return response;
                });
            })
        );
    }
});
```

**Download for offline:**
Netflix lets users download shows for offline viewing. The Service Worker stores encrypted segments locally. When offline, requests are served from local cache.

**Segment pre-fetching:**
When the player decides it will soon need segment 47 at 720p, the service worker can pre-fetch it in the background while the user is watching segment 45.

---

## Electron — Building Desktop Apps

**Electron** is a framework that lets you build Windows and Mac desktop applications using web technologies (HTML, CSS, JavaScript).

```
Electron app = Chrome browser (rendering engine) + Node.js (system access)
              wrapped in a native .exe (Windows) or .app (Mac) package
```

Your streaming platform's desktop app uses the same HLS.js/Shaka Player + WebRTC code as your website. Electron just provides:
- The shell (window, taskbar icon, menu bar)
- Access to OS features (notifications, file system, hardware acceleration)
- Distribution as a downloadable installer

**Examples of Electron apps:** Slack, Discord, VS Code, Figma.

**Trade-off:** Electron apps are large (adds ~80MB for the bundled Chrome engine) and use more RAM than a native app. But you write one codebase and get Windows + Mac for free.

---

## Smart TV Players

Smart TVs run custom OSes:
- **Samsung:** Tizen OS
- **LG:** webOS
- **Android TV / Google TV:** Android-based

Samsung (Tizen) and LG (webOS) TV apps are built with web technologies (HTML5/JavaScript), so **Shaka Player** works on them. The TV's browser has MSE support.

**Limitations on Smart TVs:**
- No WebRTC (no video conferencing on most TVs — makes sense)
- Older TVs may only support H.264 (not H.265 or AV1) — serve the right codec
- Hardware DRM (Widevine L1 vs L3) — L1 required for 4K, only available on certified devices

Android TV runs the full Android stack → ExoPlayer works natively.

---

## The Platform Matrix

| Platform | Player | DRM | Codecs Supported |
|---|---|---|---|
| Chrome (desktop) | Shaka / HLS.js + MSE | Widevine | H.264, H.265, AV1, VP9 |
| Firefox | Shaka / HLS.js + MSE | Widevine | H.264, AV1, VP9 |
| Safari (macOS) | Native HLS or Shaka | FairPlay | H.264, H.265, AV1 |
| Safari (iOS) | Native HLS (AVPlayer) | FairPlay | H.264, H.265 |
| Android app | ExoPlayer | Widevine | H.264, H.265, AV1, VP9 |
| iOS app | AVPlayer | FairPlay | H.264, H.265 |
| Samsung TV | Shaka (Tizen) | Widevine | H.264, H.265 |
| Windows app | Electron + Shaka | Widevine | H.264, H.265, AV1 |
| Mac app | Electron + Shaka | FairPlay/Widevine | H.264, H.265, AV1 |

**The universal baseline:** H.264 + HLS works on all of these. Build that first, then add H.265 and AV1 for devices that support them.
