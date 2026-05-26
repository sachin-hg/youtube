# Monitoring and QoE — Measuring What the Viewer Actually Experiences

## Why Monitoring Matters

You can have perfectly designed infrastructure and still give users a terrible experience. A CDN edge node in Seoul might be misconfigured. An ABR algorithm might be too aggressive in dropping quality. A transcoding bug might produce corrupt audio at 720p.

Without monitoring, you learn about these problems from angry user tweets. With monitoring, you catch them in minutes.

**QoE** (Quality of Experience) — measuring the viewer's actual experience, not just whether your servers are up.

---

## QoE vs QoS

**QoS** (Quality of Service) = server-side metrics: CPU usage, bandwidth, uptime.  
"Our servers are running fine."

**QoE** (Quality of Experience) = client-side metrics: what the user actually saw.  
"Our users experienced 3 minutes of buffering during the 8pm peak."

A server can be "healthy" (low CPU, no errors) while users experience terrible video quality. QoE catches what QoS misses.

---

## The Key QoE Metrics

### 1. Rebuffering Ratio

**What it is:** The fraction of time the video was stalled (spinning circle) vs total playback time.

```
User watches for 60 minutes. Video stalled for 90 seconds total.

Rebuffering ratio = 90s / (60 × 60s) = 0.0025 = 0.25%
```

**Why it matters:** Research (by Conviva, Akamai) shows that:
- Each 1% rebuffering ratio reduces engagement by ~3%
- A single buffering event of >5 seconds causes 25% of viewers to abandon

**Target:** < 0.1% rebuffering ratio

**What causes it:** Network too slow for selected quality, CDN edge overloaded, ABR too slow to downgrade quality.

---

### 2. Video Startup Time (VST)

**What it is:** Time from the user pressing Play to the first video frame appearing.

```
User presses Play at t=0
DNS lookup:               0ms → 20ms
TCP + TLS handshake:      20ms → 80ms
Manifest fetch:           80ms → 150ms
First segment fetch:      150ms → 600ms
Decode first frame:       600ms → 700ms

Video Startup Time = 700ms
```

**Target:** < 2 seconds. < 1 second is excellent.

**Research finding (Akamai):** If video startup takes > 2 seconds, 6% of viewers abandon. Every additional second of startup costs ~6% more abandonment.

**What causes high VST:** Cold CDN cache (content not cached near user), slow origin response, large first segment size, slow DNS resolution.

---

### 3. Average Played Bitrate

**What it is:** The average bitrate of the video quality actually delivered to the user, weighted by viewing time.

```
User watched:
  10 min at 240p  (300 Kbps)
  25 min at 720p  (2500 Kbps)
  25 min at 1080p (5000 Kbps)

Average bitrate = (10×300 + 25×2500 + 25×5000) / 60 = 3258 Kbps
```

Higher = better quality. If this drops for a specific region or CDN node, something is wrong.

---

### 4. Quality Switches Per Minute (QPM)

**What it is:** How often the ABR algorithm changes video quality.

**Target:** < 1 switch per 5 minutes for a stable connection.

**Too many switches** = ABR algorithm is too sensitive. The video quality flickers up and down visibly. Annoying to the viewer.

**Zero switches** on a variable connection = ABR not working properly. User stuck at a quality that may not match their bandwidth.

---

### 5. Concurrent Viewers

Not a QoE metric, but critical for capacity planning:

```
Peak concurrent viewers × bitrate per viewer = required CDN bandwidth

Example: 100,000 concurrent viewers at average 2 Mbps each
= 200,000 Mbps = 200 Gbps CDN throughput
```

---

## Telemetry — Collecting Data From Clients

Every player sends events to your analytics backend as they occur:

```javascript
// In the player (HLS.js / Shaka / ExoPlayer)
function reportEvent(event) {
    navigator.sendBeacon('/analytics', JSON.stringify({
        session_id: "abc123-def456",
        video_id: "movie123",
        user_id: "user789",          // anonymized or hashed
        timestamp: Date.now(),
        cdn_node: "edge-mumbai-03",  // extracted from response header
        ...event
    }));
}

// Events to track:
reportEvent({ type: "playback_start", startup_time_ms: 650 });
reportEvent({ type: "quality_change", from: "720p", to: "360p",
              reason: "buffer_low", buffer_level_s: 2.1 });
reportEvent({ type: "buffering_start" });
reportEvent({ type: "buffering_end", duration_ms: 3200 });
reportEvent({ type: "playback_ended", watched_percent: 94 });
reportEvent({ type: "error", code: "NETWORK_TIMEOUT", segment_url: "..." });
```

**`navigator.sendBeacon()`** is a browser API that sends data even if the user is closing the tab — important for end-of-session events.

### How to Get CDN Node Information

Ask your CDN to add a response header to every segment:
```
X-CDN-POP: edge-mumbai-03
X-Cache: HIT
X-Cache-Age: 3600
```

The player reads these headers and includes them in telemetry. Now you can see exactly which CDN edge node served each segment, which helps debug regional issues.

---

## The Analytics Pipeline

```
Clients (millions of players)
    │
    │ sendBeacon() events
    ▼
Analytics Ingestion API (stateless, scales horizontally)
    │
    │ publish to stream
    ▼
Kafka (event stream)
    │
    │ consume
    ▼
Stream Processor (Apache Flink or Kafka Streams)
    │
    ├── Aggregate: "rebuffering ratio per CDN node per minute"
    ├── Alert: "if rebuffering > 0.5% for Mumbai node, page on-call engineer"
    └── Write to storage
    │
    ▼
Time-Series Database (ClickHouse or Druid)
    │
    ▼
Grafana (dashboards and alerts)
```

### Why a Specialized Time-Series Database?

You'll collect billions of events per day. A regular relational database (Postgres, MySQL) can't query "average rebuffering ratio for all Indian users in the last 5 minutes" over billions of rows in under a second.

**ClickHouse** and **Druid** are column-oriented databases optimized for analytics queries over huge datasets:
```sql
-- This query runs in <1 second on ClickHouse over 10 billion rows
SELECT 
    cdn_node,
    avg(rebuffering_ratio) as avg_rebuffer,
    count() as sessions
FROM playback_events
WHERE timestamp > now() - INTERVAL 5 MINUTE
  AND country = 'IN'
GROUP BY cdn_node
ORDER BY avg_rebuffer DESC;
```

---

## NTP — Why Timestamps Matter

**NTP** (Network Time Protocol) ensures all servers and clients have synchronized clocks.

Why does clock sync matter?

```
Event timeline for a buffering incident:
  Client:      "Buffering started at 14:30:00.150"
  CDN server:  "Segment requested at 14:30:00.300"
  Origin:      "Cache miss, fetching at 14:30:00.850"

Without NTP sync, each server's clock might be off by seconds.
You can't tell if the CDN request happened before or after the buffering.

With NTP sync (all clocks within 1ms of each other):
  You can see the exact sequence: client buffered → CDN missed cache → 
  went to origin → took 700ms → client stalled for 700ms
```

NTP syncs computer clocks to internet time servers (pool.ntp.org). Cloud servers do this automatically. Client timestamps are less reliable (user's phone clock can be wrong), but client-side timestamps combined with server receipt times give you the full picture.

---

## Grafana — Dashboards

**Grafana** is an open-source dashboard tool for visualizing time-series data. You connect it to ClickHouse or Druid and build dashboards:

```
Real-time dashboard panels:
  ┌────────────────────────┐  ┌────────────────────────┐
  │ Concurrent Viewers     │  │ Rebuffering Ratio      │
  │ ████████████ 142,847   │  │ ▁▁▂▁▁▁▂▃▁▁▁  0.08%    │
  └────────────────────────┘  └────────────────────────┘
  ┌────────────────────────┐  ┌────────────────────────┐
  │ Avg Startup Time (ms)  │  │ CDN Bandwidth (Gbps)   │
  │ ▁▁▁▂▁▁▁▁▁▁▁▁  734ms   │  │ ████████████  284 Gbps  │
  └────────────────────────┘  └────────────────────────┘
  
  Map: rebuffering ratio by region
  ┌──────────────────────────────────────┐
  │ 🟢 Mumbai:    0.05%  (good)           │
  │ 🟡 Delhi:     0.23%  (acceptable)     │
  │ 🔴 Kolkata:   1.2%   (ALERT!)         │
  └──────────────────────────────────────┘
```

**Alerts:** Grafana can send alerts via PagerDuty, Slack, email when a metric crosses a threshold. "Page on-call if rebuffering > 0.5% for 5 minutes."

---

## Synthetic Monitoring — Proactive Testing

Don't wait for real users to find problems. **Synthetic monitoring** runs automated players in different regions that continuously test your platform:

```
Every 5 minutes, a bot in Mumbai:
1. Opens your platform
2. Starts playing a test video
3. Records: startup time, rebuffering events, quality achieved
4. Reports to your monitoring system

Every 5 minutes, a bot in New York, London, Tokyo, São Paulo...
```

If your Mumbai CDN node starts having problems at 3am (no real users watching), your synthetic monitor catches it within 5 minutes and pages the on-call engineer — before any real user is affected.

Tools: **Catchpoint**, **Conviva**, **Mux Data** (streaming-specific synthetic monitoring), or build your own with Playwright (headless browser automation).

---

## Error Tracking

Beyond QoE, track errors:

```javascript
player.on('error', (event) => {
    reportEvent({
        type: "player_error",
        error_code: event.code,          // e.g., "NETWORK_ERROR"
        segment_url: event.url,
        http_status: event.status,       // e.g., 404, 500
        user_agent: navigator.userAgent, // browser/device info
        player_state: player.getStats()
    });
});
```

Common errors to track:
- **404 on segment:** Transcoding or CDN configuration error
- **403 on segment:** DRM or signed URL issue
- **Network timeout:** CDN edge unreachable
- **Decode error:** Corrupt segment from transcoding bug
- **DRM license failure:** License server down or auth issue
