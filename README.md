<div align="center">

<img src="docs/banner.png" alt="PulseFeed" width="100%" />

# ⚡ PulseFeed

**A mobile content feed engine built to explore how large-scale feeds handle scrolling, telemetry, and personalization.**

Virtualized lists · predictive image prefetching · batched telemetry outbox · on-device re-ranking

<br />

[![Expo](https://img.shields.io/badge/Expo-SDK_54-000000?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FlashList](https://img.shields.io/badge/FlashList-v2-95BF47?style=for-the-badge)](https://shopify.github.io/flash-list/)
[![Zustand](https://img.shields.io/badge/Zustand-v5-4338CA?style=for-the-badge)](https://github.com/pmndrs/zustand)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge)](LICENSE)

<br />

[🎬 Demo](#-demo) •
[✨ Features](#-features) •
[🧠 Architecture](#-architecture) •
[🔬 Deep Dives](#-deep-dives) •
[🎮 Dev HUD](#-dev-hud) •
[⚡ Quick Start](#-quick-start) •
[🧪 Testing](#-testing) •
[🗺️ Roadmap](#%EF%B8%8F-roadmap)

</div>

---

## 📖 Overview

Feeds like Instagram, TikTok, and X face the same client-side problems: smooth scrolling over thousands of items, loading images before the user reaches them, reporting what people actually saw without draining the battery, and ranking content for each person.

PulseFeed is a hands-on implementation of those four problems in one React Native app. It pulls live stories from **Hacker News** and **Dev.to**, and includes a built-in diagnostics HUD so you can watch each system work.

> [!NOTE]
> PulseFeed is a learning and portfolio project. The techniques mirror patterns used in large feeds, but it is not affiliated with any of those companies, and the analytics endpoint and ranking model are simplified.

## 🎬 Demo

<!-- Replace with a real GIF: fast scroll, HUD open, outbox flushing, affinity bars changing after a like. -->
<div align="center">
  <img src="docs/demo.gif" alt="PulseFeed demo" width="30%" />
</div>

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📜 | **Virtualized feed** | `@shopify/flash-list` v2 recycles cells so memory stays flat while scrolling |
| 📐 | **Stable layout** | Cards reserve their aspect ratio before images load, which avoids layout jumps |
| 🖼️ | **Predictive prefetch** | Scroll velocity drives how far ahead images are prefetched |
| 👁️ | **Viewport telemetry** | Tracks which cards are at least 50% visible and for how long |
| 📦 | **Batched outbox** | Impressions are queued and sent in batches, with retry and offline persistence |
| 🧬 | **On-device re-ranking** | A local topic-affinity profile re-sorts the *For You* feed |
| 🌐 | **Live ingestion** | Hacker News and Dev.to, with stale-while-revalidate caching |
| 🎮 | **Dev HUD** | Four diagnostic tabs showing the engine's internals live |

## 🧠 Architecture

```mermaid
flowchart TB
    subgraph Ingest["Ingestion"]
        HN["Hacker News<br/>Algolia API"]
        DV["Dev.to API"]
        SWR["SWR cache<br/>15 min TTL"]
        SEED["Offline seed data"]
    end

    subgraph Engine["Client engine"]
        RR["Edge re-ranker<br/>affinity + recency + popularity"]
        UI["FlashList v2<br/>FeedCard cells"]
        VEL["Velocity profiler"]
        PF["Image prefetcher<br/>bounded LRU"]
        TEL["Viewport telemetry<br/>qualified dwell"]
        OB["Outbox worker<br/>batch + retry"]
    end

    HN --> SWR
    DV --> SWR
    SEED -.->|fallback| SWR
    SWR --> RR
    RR --> UI
    UI -->|"scroll events"| VEL
    VEL --> PF
    UI -->|"visibility"| TEL
    TEL --> OB
    TEL -->|"dwell, likes, bookmarks"| RR
```

## 🔬 Deep Dives

<details open>
<summary><b>📜 1. List virtualization</b></summary>

<br />

- **Cell recycling:** FlashList v2 reuses native views instead of creating and destroying them, so memory use stays roughly flat as the list grows.
- **Layout stability:** each card reserves its aspect ratio up front, so images loading in don't push content around during a fling.
- **Image caching:** `expo-image` with explicit disk and memory cache policies and cross-fade transitions.

</details>

<details>
<summary><b>👁️ 2. Viewport telemetry</b></summary>

<br />

A card counts as **visible** when at least 50% of it is on screen. It becomes a **qualified impression** once it has stayed visible for at least **1.0 second**.

| Term | Rule |
|---|---|
| Visible | ≥ 50% of the card in the viewport |
| Qualified impression | Visible for ≥ 1.0 s |
| Dwell time | Continuous seconds the card stays visible |

</details>

<details>
<summary><b>📦 3. Batched telemetry outbox</b></summary>

<br />

**The problem:** sending one analytics request per scroll event keeps the cellular radio awake, which costs battery and data.

**The approach:** queue events locally and send them in batches.

```mermaid
sequenceDiagram
    participant T as Telemetry
    participant Q as Outbox queue
    participant S as AsyncStorage
    participant N as Network

    T->>Q: impression event
    Q->>S: persist queue
    alt 6+ events queued
        Q->>N: flush batch
    else 12 s heartbeat
        Q->>N: flush batch
    else app goes to background
        Q->>N: flush batch
    end
    alt success
        N-->>Q: ack
        Q->>S: clear sent events
    else failure
        N--xQ: error
        Q->>Q: retry with exponential backoff + jitter
    end
```

| Flush trigger | Value |
|---|---|
| Queue size | ≥ 6 events |
| Heartbeat | every 12 s |
| Lifecycle | app moves to background (`AppState`) |
| Retry | exponential backoff with jitter |
| Durability | queue persisted in `AsyncStorage`, so it survives app termination |

The HUD shows an estimate of overhead bytes saved by batching.

</details>

<details>
<summary><b>🖼️ 4. Predictive prefetcher</b></summary>

<br />

```text
velocity = Δy / Δt        (px per ms, measured in onScroll)
```

```mermaid
flowchart LR
    A["onScroll"] --> B["velocity = Δy / Δt"]
    B --> C{"v > 0.8 px/ms<br/>and scrolling down?"}
    C -->|yes| D["Pick items 4–8 ahead"]
    D --> E["Image.prefetch(url)"]
    E --> F["Bounded LRU set<br/>80 items"]
    C -->|no| G["Normal lookahead"]
```

The faster you scroll, the further ahead it prefetches. The LRU set is capped at **80 items** so prefetching can't grow memory without limit.

</details>

<details>
<summary><b>🧬 5. On-device re-ranking</b></summary>

<br />

The app keeps a local **topic-affinity vector** that updates as you use it.

| Signal | Affinity change |
|---|---|
| Qualified dwell | +0.75 per second |
| Like | +3.0 |
| Bookmark | +4.5 |

Each item is then scored and the *For You* feed is re-sorted:

```text
Score(item) = 0.40 · Affinity + 0.35 · Recency + 0.25 · Popularity
```

Cards get an explainable badge such as *"94% Match • High affinity with #AI"*.

> [!NOTE]
> This is a weighted heuristic, not a trained model. It is deliberately simple so the ranking is easy to inspect and explain.

</details>

<details>
<summary><b>🌐 6. Live ingestion with stale-while-revalidate</b></summary>

<br />

```mermaid
flowchart LR
    A["App opens"] --> B{"Cached data?"}
    B -->|yes| C["Show cache immediately"]
    B -->|no| D["Show offline seed"]
    C --> E["Fetch HN + Dev.to in background"]
    D --> E
    E --> F["Update cache + feed"]
```

Cached stories show immediately while fresh ones load in the background. The cache TTL is 15 minutes, and bundled seed data keeps the app usable offline.

</details>

## 🎮 Dev HUD

An in-app diagnostic console lets you watch the engine work.

| Tab | What it shows |
|---|---|
| 📊 **Telemetry** | Live dwell timer for the focused card, qualified impression count, and an audit log |
| 📦 **Outbox** | Queue depth, batches sent, estimated overhead saved, and a **Simulate Offline Radio** toggle |
| 🖼️ **Prefetch** | Count of prefetched images and current LRU set size |
| 🧬 **Edge AI** | Live bars of your topic-affinity weights, with a reset button |

## ⚡ Quick Start

### Prerequisites

![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A518-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![npm](https://img.shields.io/badge/npm-or_yarn-CB3837?style=flat-square&logo=npm&logoColor=white)

### Run it

```bash
git clone https://github.com/kelvinagyareyeboah/pulsefeed-mobile.git
cd pulsefeed-mobile
npm install
npx expo start
```

| Key | Target |
|:---:|---|
| `w` | Web browser |
| `a` | Android emulator, or scan the QR code with Expo Go |
| `i` | iOS simulator |

> [!TIP]
> To judge scroll performance, test a **release build on a real device**. Development mode, web, and emulators don't reflect real frame rates.

## 🧪 Testing

```bash
npm test          # systems verification suite
npx tsc --noEmit  # strict type check
```

The suite covers outbox overhead calculation, prefetch velocity and lookahead, category affinity weighting, and SWR cache expiry.

## 📁 Project Structure

<details>
<summary><b>Show the file tree</b></summary>

```text
pulsefeed/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Tab navigation (Pulse, Explore, Saved)
│   │   ├── index.tsx               # Feed with FlashList and velocity hook
│   │   ├── explore.tsx             # Channel discovery and trending tags
│   │   └── saved.tsx               # Offline archive with read/unread filters
│   ├── article/[id].tsx            # Reader with in-app browser and share sheet
│   ├── modal.tsx                   # Architecture and specs modal
│   └── _layout.tsx                 # Root stack navigator
├── src/
│   ├── components/
│   │   ├── FeedCard.tsx            # Aspect-ratio-locked cell with match badges
│   │   ├── TopicPillBar.tsx        # Category filter
│   │   └── TelemetryHud.tsx        # Multi-tab diagnostics console
│   ├── services/
│   │   ├── feedService.ts              # Feed coordinator and search
│   │   ├── liveFeedService.ts          # HN + Dev.to ingestion with SWR
│   │   ├── telemetryService.ts         # Visibility and dwell tracking
│   │   ├── telemetryOutboxService.ts   # Batched dispatch with backoff
│   │   ├── prefetchService.ts          # Velocity profiler and prefetcher
│   │   └── recommendationEngine.ts     # Affinity vector and re-ranking
│   ├── stores/
│   │   ├── useFeedStore.ts         # Pagination, category, likes
│   │   └── useBookmarkStore.ts     # Persistent bookmarks (AsyncStorage)
│   └── types/index.ts              # Domain, outbox, telemetry, affinity types
├── scripts/test-systems.js         # Systems verification suite
└── package.json
```

</details>

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Expo SDK 54, React Native 0.81 |
| Language | TypeScript 5.9 |
| Lists | `@shopify/flash-list` v2 |
| Images | `expo-image` |
| State | Zustand v5 |
| Storage | AsyncStorage |
| Data | Hacker News (Algolia), Dev.to |

## ⚠️ Known Limitations

| Limitation | Details |
|---|---|
| Telemetry endpoint | Batches are dispatched by the outbox worker, but the backend is a placeholder, not a production analytics service |
| Ranking | A local heuristic with fixed weights, not a trained or server-side model |
| Personalization | Affinity data stays on the device and isn't synced between devices |
| Performance numbers | Frame rate depends on the device, build type, and card complexity |

## 🗺️ Roadmap

- [x] FlashList v2 feed with stable card layout
- [x] Viewport dwell telemetry
- [x] Batched outbox with backoff and offline persistence
- [x] Velocity-based image prefetching
- [x] On-device affinity re-ranking
- [x] HN and Dev.to ingestion with SWR
- [x] Dev HUD
- [ ] Real analytics endpoint and schema
- [ ] Performance benchmarks (frame time, memory) on reference devices
- [ ] Affinity decay over time
- [ ] CI running tests and type checks
- [ ] Accessibility pass (screen reader labels, dynamic type)

## 🤝 Contributing

Contributions are welcome. For larger changes, please open an issue first.

```bash
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
```

Then open a Pull Request.

## 📄 License

Released under the [MIT License](LICENSE). © [Kelvin Agyare Yeboah](https://github.com/kelvinagyareyeboah).

<div align="center">

<br />

Built with ⚡ to learn how feeds really work.

⭐ **Star the repo if you found it useful.**

</div>
