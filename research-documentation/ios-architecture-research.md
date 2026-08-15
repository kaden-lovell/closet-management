# iOS Architecture Research: Closet Management App

**Date:** 2026-08-15
**Scope:** Architecture, tech stack, media pipeline, backend, codebase organization, and testing strategy for a new iOS-first closet/wardrobe management app. Android/web come later; nothing here should preclude a later port, but nothing is compromised to accommodate one prematurely.
**Status:** Research document only. No application code or Xcode project exists yet; this is the blueprint for the first implementation milestone.

---

## 1. Executive summary

The app's shape is an **image-heavy, offline-first personal library**: capture/import photos of clothing, cut out the garment, tag and categorize it, browse and search a large thumbnail grid, compose outfits as collages, and plan outfits on a calendar. The hard problems are the **media ingest pipeline, local persistence/query performance, and eventual sync** - infrastructure concerns - not deeply composed UI state. The recommendations follow from that shape:

| Decision | Recommendation | One-line rationale |
|---|---|---|
| Architecture pattern | **MVVM with `@Observable` models + an explicit domain/service layer**, database-observation-driven UI; not TCA | The complexity lives in services (pipeline, persistence, sync), not in composed view state; vanilla SwiftUI in 2026 makes this low-boilerplate and dependency-free |
| UI framework | **SwiftUI-first**, targeted UIKit interop escape hatches (camera; grid only if profiling forces it) | SwiftUI is the 2026 default; the two known risk areas have well-understood interop fallbacks |
| Minimum OS | **iOS 18** | Everything load-bearing (Vision foreground masks, `@Observable`, CKSyncEngine) needs iOS 17+; 18 gives headroom without giving up reach |
| Local persistence | **GRDB (SQLite)** with images as files on disk; not SwiftData, not Core Data | Fast filtered queries, FTS5 search, explicit migrations, testability, and a portable schema; SwiftData's limitations are disqualifying for this data shape |
| Networking | **URLSession + async/await**, thin typed client; no networking framework | v1 has almost no networking; do not buy a dependency for it |
| Dependencies | **SPM only**, local packages, tiny third-party surface (GRDB; swift-snapshot-testing test-only; RevenueCat and Nuke when their phase arrives) | Every dependency is a liability on a decade-scale codebase |
| Background removal | **On-device** (Vision `VNGenerateForegroundInstanceMaskRequest`), original + mask stored separately | Free, private, offline; cloud APIs cost $0.10+/image and break offline-first |
| Thumbnails | **Ingest-time derivatives** (thumb + preview) via ImageIO downsampling, NSCache in memory | Grid scroll performance is won at ingest time, not at render time |
| Backend | **Phased: v1 local-only → v1.x CloudKit private sync via CKSyncEngine → Supabase/custom Postgres when sharing/Android arrive**, behind a `SyncService` seam | Local-first makes the backend a replaceable transport, not a source of truth |
| Monetization | **StoreKit 2 + RevenueCat** | Entitlements are orthogonal to backend choice; RevenueCat carries them to Android later |
| Code organization | **Hybrid modularization**: thin layered core packages + feature packages in one local SPM package, thin app shell as composition root | Compile-time boundary enforcement without multi-package ceremony |
| Testing | **Swift Testing** for unit, **swift-snapshot-testing** for UI regression, minimal XCUITest smoke suite | Fast, parallel, deterministic; UI automation kept to the flows that must never break |

---

## 2. App architecture pattern

### 2.1 What shape is this app, really?

Before comparing patterns, it is worth being precise about where this app's complexity actually is:

1. **A long-running, failure-prone ingest pipeline**: capture/import → orientation/normalization → background removal → derivative generation → file writes → DB commit. This is asynchronous service code with retry/partial-failure semantics, not view state.
2. **A local database projected onto screens**: the closet grid, search results, outfit lists, and calendar are all *queries*. The UI's job is to render query results and issue writes.
3. **One genuinely stateful interactive surface**: the outfit composer (drag/scale/layer/undo of garment cutouts on a canvas).
4. **Eventual sync**, which is again a service concern that must not leak into views.

Most screens are therefore "render a query, write on intent" - CRUD with excellent ergonomics. That observation drives the recommendation.

### 2.2 Candidates considered

**MVVM (with `@Observable`).** The de-facto default for SwiftUI in 2025-2026: predictable, low ceremony, natively supported by the framework via the [`@Observable` macro (iOS 17+)](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro), which removed most of the boilerplate and over-invalidation problems of `ObservableObject`. Industry surveys of 2026-era iOS architecture consistently position MVVM (plus routing and DI conventions) as the production default and TCA as the heavier opt-in for teams that specifically want it ([7Span: MVVM vs Clean Architecture vs TCA](https://7span.com/blog/mvvm-vs-clean-architecture-vs-tca), [TCA vs MVVM in SwiftUI](https://medium.com/@chathurikabandara0701/tca-vs-mvvm-in-swiftui-which-architecture-should-you-choose-f4cd21315329)).

**TCA (The Composable Architecture).** Point-Free's unidirectional, reducer-based framework. Its genuine strengths: exhaustively testable state transitions, principled effect management, composition of deeply nested features, and first-class tooling for navigation and dependencies. Comparisons consistently recommend it for apps "where state complexity grows" and for teams already invested in it ([TCA vs MVVM](https://medium.com/@chathurikabandara0701/tca-vs-mvvm-in-swiftui-which-architecture-should-you-choose-f4cd21315329), [MVVM-C 2026 playbook](https://www.forasoft.com/blog/article/advanced-ios-app-architecture-explained-on-mvvm-977)). Its costs are equally real: a steep learning curve, a third-party framework woven through *every* feature (the largest possible dependency surface), churn tracking Point-Free's release cadence, and documented friction adopting Swift 6 strict concurrency in TCA apps ([converting a TCA app to Swift 6](https://gist.github.com/lukeredpath/a04051224bedffad3fdac3aeb1c6a124), [Sendable-conformance documentation gaps in swift-dependencies](https://github.com/pointfreeco/swift-dependencies/discussions/245)).

**Clean Architecture variants (VIPER-ish layering, use-case interactors).** Strict layer separation (entities / use cases / interface adapters). The valuable part - a dependency rule where domain code depends on nothing - is worth keeping. The ceremony (one interactor + presenter + router per screen) is not, for an app where most screens are database projections.

### 2.3 Recommendation: MVVM + explicit domain/service layer, database observation as the unidirectional loop

Concretely:

- **Domain layer** (pure Swift, zero framework imports): entities (`GarmentItem`, `Outfit`, `OutfitPlacement`, `Tag`, `WearEvent`), value logic, and *protocols* for repositories and services (`GarmentRepository`, `MediaPipeline`, `SyncService`). This is the Clean Architecture dependency rule without the ceremony.
- **Service layer**: the ingest pipeline, image cache, sync engine, purchases - actor-based where they own mutable state, injected via initializer into view models from a single composition root in the app target. Plain protocol-based initializer injection; no DI framework.
- **Presentation**: one `@Observable` view model per screen. View models take intents, call repositories/services, and expose state. With Swift 6.2's default MainActor isolation mode (on by default for new Xcode 26 projects), view models are main-actor by default and only pipeline/sync code opts out - which matches this app exactly ([Donny Wals: Approachable Concurrency in Xcode 26](https://www.donnywals.com/what-is-approachable-concurrency-in-xcode-26/), [setting default actor isolation](https://www.donnywals.com/setting-default-actor-isolation-in-xcode-26/)).
- **The unidirectional loop comes from the database, not a framework**: views observe database queries (GRDB `ValueObservation`, section 3.2); user intent → repository write → database commit → observation fires → UI updates. Every screen showing closet content is automatically consistent with every other screen, including after background sync writes. This is the same loop TCA provides, obtained from the persistence layer instead of a state-management framework - and it is exactly the pattern Android's Room + Flow + Compose uses, which matters for the later port (section 7).
- **Navigation**: typed route enums per tab driving `NavigationStack` paths, owned by a small `@Observable` router in the app layer. No coordinator framework.
- **The outfit composer** gets the one bespoke treatment: a dedicated canvas state model (placements, transforms, z-order) with explicit undo via `UndoManager`, implemented as a plain-Swift reducer-style type so it is exhaustively unit-testable. This captures TCA's testing benefit precisely where this app needs it, without adopting TCA everywhere.

**Why not TCA, specifically for this app:** TCA's payoff is proportional to how much *composed view state* an app has. This app has little - its screens are shallow projections of one shared database - so the payoff is small, while the costs (learning curve, all-features dependency, Swift 6 churn) are constant. Additionally, weaving a Swift-only framework through every feature makes the domain logic *less* portable to a future Android/KMP port, whereas plain protocol-driven domain code translates almost mechanically. If a future feature genuinely develops deep composed state, the door stays open to adopt Point-Free's smaller à-la-carte libraries (e.g. swift-dependencies) in that module alone.

---

## 3. iOS tech stack

### 3.1 UI framework: SwiftUI-first, with named escape hatches

SwiftUI is the default for a new 2026 iOS app; that part is no longer controversial. What matters is naming where this specific app might hit its limits and pre-approving the interop pattern:

- **Camera capture**: `PhotosPicker`/[`PHPickerViewController`](https://developer.apple.com/documentation/photokit/phpickerviewcontroller) covers library import out-of-process (no photo-library permission prompt for picking). In-app capture uses AVFoundation (`AVCaptureSession` + `AVCapturePhotoOutput`) hosted in a `UIViewRepresentable` preview layer - this is standard, not a compromise. Apple's current capture guidance, including deferred/high-resolution processing tradeoffs, is in [WWDC26 "Implement high resolution photo capture"](https://developer.apple.com/videos/play/wwdc2026/304/).
- **The closet grid**: start with `LazyVGrid`. Lazy containers instantiate views on demand but are documented (by practitioners) to accumulate memory for scrolled-past content and to degrade with heavy cells, unlike `UICollectionView`'s cell reuse ([CodeWithChris: memory management for a photo-grid UI](https://codewithchris.com/photo-gallery-app-swiftui-part-2/), [tuning lazy stacks and grids](https://medium.com/@wesleymatlock/tuning-lazy-stacks-and-grids-in-swiftui-a-performance-guide-2fb10786f76a)). The mitigation is mostly on the image side (small ingest-time thumbnails, NSCache, no full-resolution decodes in cells - section 4.4). If profiling on the oldest supported device still shows jank at target library sizes, the escape hatch is a `UIViewControllerRepresentable`-wrapped `UICollectionView` with `UICollectionViewDiffableDataSource` *for that one screen*. This is a contained, well-trodden fallback; it does not change the architecture.

Everything else in the app (forms, detail screens, calendar, collage canvas via SwiftUI `Canvas`/gestures) is squarely inside SwiftUI's comfort zone.

### 3.2 Local persistence: GRDB, with images on the file system

This is the most consequential stack decision, so the comparison is spelled out.

**Requirements from this app's data shape:**
- Thousands of rows with many-to-many tags, filtered/sorted every time the grid renders (category + season + color + favorite + free-text, combined).
- Full-text search over names, brands, notes.
- Frequent background writes from the ingest pipeline and (later) sync engine, concurrent with UI reads.
- Schema will evolve for years; migrations must be explicit and testable.
- Offline-first: the local store is the source of truth, with a sync layer *added on top* later - which requires controlling sync semantics, not inheriting opaque ones.
- Images are multi-megabyte blobs that do not belong in any of these stores; they live as files, with the DB holding metadata and relative paths.

**SwiftData** is the greenfield default in much 2026 commentary ([iOS Databases in 2026](https://fractal-dev.com/blog/ios-databases)), and its `@Model`/`@Query` ergonomics are genuinely excellent. But its documented limitations map directly onto this app's requirements: it supports only lightweight migrations (custom migrations push you back to Core Data or risk data loss) ([fractal-dev](https://fractal-dev.com/blog/ios-databases)); practitioners advise against it beyond roughly 50-70k records or complex relationship graphs; performance is meaningfully behind direct SQLite access because it wraps Core Data which wraps SQLite (one 2026 benchmark measures ~20x slower inserts than GRDB - single-source, treat as directional) ([fractal-dev](https://fractal-dev.com/blog/ios-databases)); its CloudKit sync is an opaque `NSPersistentCloudKitContainer` wrapper with no API to control sync timing and no way to fully opt out of automatic container pickup ([Fatbobman: key considerations before using SwiftData](https://fatbobman.com/en/posts/key-considerations-before-using-swiftdata/), [Apple forums: disable automatic iCloud sync with SwiftData](https://developer.apple.com/forums/thread/731375), [BrightDigit: should you SwiftData?](https://brightdigit.com/articles/swiftdata-considerations/)). Apple's investment also remains incremental: WWDC25's only notable SwiftData addition was model inheritance ([WWDC25 session 291](https://developer.apple.com/videos/play/wwdc2025/291/), [Michael Tsai's roundup](https://mjtsai.com/blog/2025/06/19/swiftdata-and-core-data-at-wwdc25/)). For a notes-style app, fine; for this app's query-heavy, migration-heavy, sync-controlled store, disqualifying.

**Core Data** is mature and would work, and `NSPersistentCloudKitContainer` gives turnkey private-DB sync. But it is object-graph-oriented rather than query-oriented (no FTS5 without dropping to SQLite anyway), migrations and concurrency (`NSManagedObjectContext` choreography) are perennial complexity sources, and its sync wrapper has the same opacity problem as SwiftData's, because SwiftData's *is* Core Data's ([mjtsai](https://mjtsai.com/blog/2025/06/19/swiftdata-and-core-data-at-wwdc25/)).

**[GRDB](https://github.com/groue/GRDB.swift)** treats data as a database rather than an object graph, which is exactly this app's mental model ([Fatbobman's framing of the abstraction difference](https://fatbobman.com/en/posts/key-considerations-before-using-swiftdata/)). What it buys, requirement by requirement: near-direct SQLite performance for bulk ingest and filtered queries ([fractal-dev](https://fractal-dev.com/blog/ios-databases)); FTS5 full-text search; explicit, ordered, unit-testable migrations; value-type records (`Codable` structs) that keep the domain layer free of managed-object lifetime rules; WAL-mode concurrent reads during background writes; in-memory databases making persistence tests trivial; and `ValueObservation`, which turns any query into a stream that drives SwiftUI - the backbone of the architecture in section 2.3. It also keeps the schema *portable*: a plain SQLite schema is re-implementable on Android (Room/SQLDelight) as-is, unlike a SwiftData model graph. The tradeoff - GRDB is a community project with a dominant single maintainer - is named in section 8.

**Files, not blobs:** originals, cutouts, and derivatives live under `Application Support/Media/` keyed by item UUID; the database stores relative paths plus metadata (dimensions, byte size, content hash for future sync dedup). This is standard practice for multi-megabyte images and keeps DB backups/sync payloads small.

### 3.3 Networking: URLSession + async/await, nothing else

v1 is offline-first with essentially no first-party networking; the phase-2 CloudKit path speaks through the CloudKit SDK, not raw HTTP. A thin, typed async client over `URLSession` (an `Endpoint` value type, a protocol-fronted `APIClient` actor for testability) covers everything until a custom backend exists - at which point the right move is the backend SDK ([supabase-swift](https://github.com/supabase/supabase-swift)) or an OpenAPI-generated client, not a general networking framework. Alamofire-class dependencies add nothing over modern `URLSession` for this app's needs.

### 3.4 Dependency management: SPM only, and deliberately few dependencies

Swift Package Manager is both the dependency manager and the modularization mechanism (section 6). Conventions:

- **Local packages** for all first-party code; the Xcode project is a thin shell ([modularization with SPM](https://decode.agency/article/project-modularization-swift-package-manager/), [Nimble's SwiftUI + SPM approach](https://nimblehq.co/blog/modern-approach-modularize-ios-swiftui-spm)).
- **Exact-version pinning** for third-party packages via `Package.resolved` committed to the repo.
- **Third-party budget, phased**: v1 ships with GRDB plus test-only [swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing). RevenueCat ([purchases-ios](https://github.com/RevenueCat/purchases-ios)) arrives with monetization. [Nuke](https://github.com/kean/Nuke) arrives if/when images are ever served remotely (CDN-backed sharing); until then images are local files and a hand-rolled two-tier cache is smaller than any library. Nuke is the pre-selected choice for that day: well-maintained, SwiftUI-supported, and measured as more memory-frugal than Kingfisher ([SwiftLee on image caching options](https://www.avanderlee.com/swiftui/downloading-caching-images/), [image caching performance comparison](https://medium.com/@binshakerr/image-caching-libraries-in-swift-bfcb9d7e7fe7)).

---

## 4. Media / image pipeline

The pipeline is the app's crown jewel and deserves to be a standalone module with no UI dependencies.

### 4.1 Ingest flow

```
capture (AVFoundation) or import (PhotosPicker)
        │
        ▼
normalize: fix orientation, downscale to max ~3024px, strip location EXIF
        │
        ▼
persist original            → Media/<uuid>/original.heic
        │
        ▼
Vision foreground mask      → Media/<uuid>/mask.png          (iOS 17+ API)
        │
        ▼
cutout composite (CI)       → Media/<uuid>/cutout.heic       (alpha)
        │
        ▼
derivatives                 → Media/<uuid>/thumb@512.heic    (grid)
                            → Media/<uuid>/preview@1600.heic (detail)
        │
        ▼
single DB transaction: item row + media rows + tags
```

Each stage is resumable: the DB row records pipeline state, so a crash mid-ingest leaves a recoverable partial rather than an orphan. The pipeline runs on a dedicated actor off the main actor; the capture UI stays responsive.

### 4.2 Background removal: on-device, with the original always kept

**Recommendation: on-device via Vision.** iOS 17+ provides [`VNGenerateForegroundInstanceMaskRequest`](https://developer.apple.com/documentation/vision/vngenerateforegroundinstancemaskrequest), the programmatic form of the system's "subject lift" - explicitly designed for subjects like clothing and shoes, not just people ([WWDC23: Lift subjects from images in your app](https://developer.apple.com/videos/play/wwdc2023/10176/), [session notes](https://wwdcnotes.com/documentation/wwdc23-10176-lift-subjects-from-images-in-your-app/)). The mask is applied via Core Image (`CIBlendWithMask`) to produce a transparent-background cutout ([Create with Swift tutorial](https://www.createwithswift.com/removing-image-background-using-the-vision-framework/)). VisionKit's `ImageAnalysisInteraction` additionally gives the system's interactive subject-lift UI nearly for free where a tap-to-lift experience fits.

**Why not cloud:** commercial background-removal APIs run roughly $0.10-0.20 per image at retail (remove.bg), with cheaper tiers still carrying real per-image cost at scale ([background removal API pricing comparison](https://medium.com/@ai-engine/5-best-background-removal-apis-pricing-comparison-22ae9e76b67c)). A user onboarding a 300-item closet would cost dollars per user in COGS for a task the device does free, offline, and privately. Cloud segmentation also breaks the offline-first capture flow (closets, by nature, are photographed in closets with bad Wi-Fi) and adds a privacy story (user photos leaving the device) that on-device processing simply avoids.

**Quality hedge:** Apple's generic subject lift will sometimes underperform garment-specialized models (flat-lay wrinkles, thin straps, translucent fabrics). Therefore: (a) the original is never discarded; (b) the mask is stored separately from the composite so removal can be toggled or re-run; (c) the review step after capture lets the user accept the original instead; (d) a later premium "enhanced cutout" could add a garment-tuned Core ML model or an optional cloud pass without changing the pipeline's shape. A quality spike on real closet photos is flagged in section 9.

### 4.3 Formats and sizes

- **HEIC** for originals and opaque derivatives: hardware-accelerated on all supported devices, roughly half the size of JPEG at equivalent quality (a 12MP capture lands around 1.7MB) ([iOS image best practices](https://kumarreddy-b.medium.com/best-practices-for-using-the-images-in-ios-applications-f71e8e543e66)); quality 0.8 for originals is the sweet spot. HEIC also supports alpha for cutouts; if Android/web export later demands it, a JPEG/PNG export path is a converter, not a migration (section 7).
- **Size ladder:** original ≤3024px, preview 1600px, thumb 512px (~2x the largest grid cell). Back-of-envelope: a 500-item closet ≈ 500 × (1.7MB + ~0.6MB derivatives) ≈ ~1.2GB - comfortably local, worth surfacing in a storage settings screen.

### 4.4 Thumbnail and caching strategy

Grid performance is determined at ingest time: cells must never decode originals. Rules:

1. **Pre-generate derivatives at ingest** (above) - the grid reads 512px thumbs only.
2. **Decode without full loads** using ImageIO's `CGImageSourceCreateThumbnailAtIndex` with `kCGImageSourceCreateThumbnailFromImageAlways` + max-pixel options, which decodes only the pixels needed instead of materializing the full bitmap (a 2000×2000 decode is ~16MB of RAM; a 4-across grid of full decodes is how photo apps die) ([downsampling for improved performance](https://www.linkedin.com/pulse/ios-downsampling-improved-performance-adi-mizrahi-nkqbf), [IMG.LY on large image files in Swift](https://img.ly/blog/working-with-large-video-and-image-files-on-ios-with-swift/)).
3. **Two-tier cache:** `NSCache<NSString, UIImage>` (cost-limited by pixel bytes) over the derivative files; decode off-main via the pipeline actor. This is deliberately hand-rolled while images are local-only; Nuke replaces it if a remote tier appears (section 3.4).
4. **Lazy-container hygiene:** fixed-size cells, no shadows/blurs in cells, stable identities - the known `LazyVGrid` failure modes are heavy cells and unbounded imagery, both designed out here ([CodeWithChris photo-grid memory guide](https://codewithchris.com/photo-gallery-app-swiftui-part-2/)).

### 4.5 Outfit collages

Store outfits as **data, not flattened images**: ordered placements of item IDs with transforms (position/scale/rotation/z). Render live with SwiftUI `Canvas` from cutout images; export/share by rendering the same scene to an image via `ImageRenderer`. A cached rendered snapshot per outfit (regenerated on edit) keeps outfit lists as cheap as the closet grid. This keeps collages editable forever, tiny to sync, and portable across platforms.

### 4.6 Storage/CDN at scale (when sync/sharing arrive)

- **CloudKit phase:** images ride as `CKAsset`s in the user's **private database**, which consumes the *user's* iCloud quota, not the developer's - Apple's CloudKit page is explicit that private data counts against the user's account while an app's public database gets its own allocation ([CloudKit](https://developer.apple.com/icloud/cloudkit/)). Developer cost: ~zero. Real limitation: users with full iCloud storage will see sync failures; the UX must surface this rather than silently wedge.
- **Custom-backend phase:** image traffic is read-heavy (every shared closet view downloads thumbnails), which makes egress the dominant cost. Cloudflare R2's zero-egress pricing beats S3+CloudFront by an order of magnitude for user-generated-content serving (illustrative: 500GB stored / 2TB served ≈ $7.50/mo on R2 vs ~$190 on S3, and R2 serves through Cloudflare's edge without a separate CDN) ([R2 vs S3 for developer teams](https://blog.codercops.com/blog/cloudflare-r2-vs-s3-2026), [R2 pricing explained](https://mecanik.dev/en/posts/cloudflare-r2-pricing-explained-real-costs-vs-s3-and-backblaze/), [where S3 still wins](https://leanopstech.com/blog/cloudflare-r2-vs-aws-s3-decision-framework-2026/)). Upload originals + thumbs from device (derivatives are cheap to make on-device and expensive to make serverless-side); serve thumbs by default.

---

## 5. Backend / data architecture

### 5.1 The framing: local-first makes the backend replaceable

The single most important decision is that **the on-device database is the source of truth** and any backend is a *sync transport* behind a domain-owned `SyncService` protocol. Because every device holds its full closet, migrating backends later is a re-upload, not a data-hostage negotiation. That framing lets each phase pick the backend that is right *for that phase* without fear:

### 5.2 Options compared

| | CloudKit (private DB + CKSyncEngine) | Firebase (Firestore) | Supabase (Postgres) | Custom backend |
|---|---|---|---|---|
| Device sync fit | Purpose-built; free; no sign-in UX (Apple ID is ambient) | Excellent listeners/offline cache | Good (Realtime, offline needs work) | You build it |
| Accounts required | No | Yes | Yes | Yes |
| Future sharing/social | CKShare exists but Apple-only, clunky (participant/zone limits, broken web fallbacks) | Good | Good (RLS is a strong sharing model) | Full control |
| Android/web later | **Dead end** (no first-party Android SDK; web via CloudKit JS is weak) | First-class | First-class ([supabase-swift](https://github.com/supabase/supabase-swift), Kotlin SDKs) | Full control |
| Cost at v1 scale | $0 developer-side; user's iCloud quota holds their images | Free tier, then usage-based; egress on images adds up | Free tier, then predictable; pair with R2 for images | Highest |
| Lock-in risk | High if canonical store; low as transport over local-first | Firestore data model is sticky | Low (open-source Postgres) | None |

Sources: [CKSyncEngine, WWDC23 session 10188](https://developer.apple.com/videos/play/wwdc2023/10188/) and [Apple's sample app](https://github.com/apple/sample-cloudkit-sync-engine); [Superwall's CKSyncEngine walkthrough](https://superwall.com/blog/syncing-data-with-cloudkit-in-your-ios-app-using-cksyncengine-and-swift-and-swiftui); CKShare's practical rough edges and limits ([CloudKit sharing tips](https://contagious.dev/blog/cloudkit-sharing-five-tips-and-tricks/), [CloudKit limitations thread](https://developer.apple.com/forums/thread/96831)); Supabase vs Firebase tradeoffs ([Supabase's own comparison](https://supabase.com/alternatives/supabase-vs-firebase), [2025 field comparison](https://dev.to/bytebase/supabase-vs-firebase-a-complete-comparison-in-2025-1k80), [iOS backend roundup](https://ramamtech.com/blog/best-ios-backend-firebase-supabase-amplify-swift)).

### 5.3 Recommendation: phased, behind one seam

- **v1: no backend at all.** Offline-only closet. Ship faster, learn what users do. `SyncService` exists as a protocol with a no-op implementation; the schema carries sync-ready columns from day one (UUID keys, `modifiedAt`, soft-delete tombstones, per-record change counters) because retrofitting those is the actually-expensive part.
- **v1.x: CloudKit private database via CKSyncEngine** (not `NSPersistentCloudKitContainer`, and not SwiftData's wrapper - both hide sync timing and conflict handling that an offline-first app must own; CKSyncEngine hands the app record-level control while the system handles scheduling, push, and change tokens ([WWDC23 10188](https://developer.apple.com/videos/play/wwdc2023/10188/), [Superwall guide](https://superwall.com/blog/syncing-data-with-cloudkit-in-your-ios-app-using-cksyncengine-and-swift-and-swiftui))). This buys cross-device sync with zero server cost, zero sign-in friction, and images in the user's own iCloud quota ([CloudKit](https://developer.apple.com/icloud/cloudkit/)) - the correct amount of backend for a single-user personal-library app.
- **v2+: when sharing/social features or the Android port become real, add Supabase (or a custom Postgres service)** as the multi-platform backend, migrating by re-upload from local stores. Supabase over Firebase because the relational model matches this schema, RLS maps cleanly onto "share this closet/outfit with this person", and open-source Postgres keeps exit costs low ([Supabase vs Firebase](https://supabase.com/alternatives/supabase-vs-firebase), [2025 comparison](https://dev.to/bytebase/supabase-vs-firebase-a-complete-comparison-in-2025-1k80)). Firebase would win only if the roadmap pivoted to realtime-collaborative/chat-like features ([iOS backend roundup](https://ramamtech.com/blog/best-ios-backend-firebase-supabase-amplify-swift)).

### 5.4 Monetization is orthogonal to the backend - keep it that way

Subscriptions ("premium: unlimited items, enhanced cutouts, packing lists...") run on **StoreKit 2 + RevenueCat**: StoreKit 2 handles the on-device purchase; RevenueCat adds server-side receipt validation, a single entitlement API, webhooks, paywall remote-config/experiments, and - decisively for section 7 - cross-platform entitlements that carry to Android/web without building an entitlement service ([StoreKit 2 vs RevenueCat](https://theswiftk.it.com/blog/storekit-2-vs-revenuecat-ios-subscriptions), [build-vs-buy analysis](https://vmobify.com/blog/storekit-vs-revenuecat)). Consequences:

- No backend choice is forced by monetization: CloudKit's lack of server-side logic does not matter because RevenueCat *is* the entitlement server.
- Entitlements are cached locally so premium features honor offline-first.
- A `Purchases` module wraps RevenueCat behind a domain protocol (`EntitlementsService`) so paywall UI and feature gates never import the SDK directly.

---

## 6. Codebase organization and testing

### 6.1 Modularization approach: hybrid (thin layers + feature modules)

Pure layer-modularization (Networking/Database/UI modules) couples every feature to every layer's churn; pure feature-modularization duplicates infrastructure. The hybrid - a small set of core packages with a strict dependency rule, plus one package per user-facing feature - is the consensus structure for SPM-modularized apps ([DECODE on SPM modularization](https://decode.agency/article/project-modularization-swift-package-manager/), [Nimble's modular SwiftUI approach](https://nimblehq.co/blog/modern-approach-modularize-ios-swiftui-spm), [Kyle Browning's SPM modularization](https://kylebrowning.com/posts/modularizing-swift-apps-with-spm/)). SPM enforces the boundaries at compile time: a feature literally cannot import what it has not declared ([manu.show's simple modularization setup](https://manu.show/2025-02-27-simple-modularization-setup/)).

**Mechanically: one local package, many targets** (single `Package.swift`), which keeps ceremony near zero while preserving compile-time boundaries and per-target test bundles ([manu.show](https://manu.show/2025-02-27-simple-modularization-setup/), [local-SPM modularization series](https://medium.com/@guycohendev/local-spm-mastering-modularization-with-swift-package-manager-xcode-15-e37b14c36199)). Splitting into multiple packages later is renames, not rearchitecture.

### 6.2 Recommended structure

```
closet-management/
├── ClosetApp/                          # Xcode project: thin shell only
│   ├── ClosetApp.xcodeproj
│   ├── Sources/
│   │   ├── ClosetApp.swift             # @main; scene setup
│   │   ├── CompositionRoot.swift       # builds live services, injects into features
│   │   └── RootView.swift              # TabView, NavigationStacks, router
│   └── Resources/                      # asset catalog, Info.plist, entitlements
│
├── Packages/
│   └── ClosetKit/
│       ├── Package.swift               # one package, many targets
│       ├── Sources/
│       │   ├── Domain/                 # entities, value logic, service/repo protocols
│       │   │                           #   depends on: nothing (pure Swift)
│       │   ├── Persistence/            # GRDB schema, migrations, repositories,
│       │   │                           #   ValueObservation publishers
│       │   ├── MediaPipeline/          # ingest actor, Vision masking, derivatives,
│       │   │                           #   image cache
│       │   ├── SyncKit/                # SyncService protocol impls: NoopSync (v1),
│       │   │                           #   CloudKitSync via CKSyncEngine (v1.x)
│       │   ├── Purchases/              # EntitlementsService; StoreKit2/RevenueCat wrap
│       │   ├── DesignSystem/           # tokens, components, ViewModifiers, previews
│       │   ├── FeatureCloset/          # grid, item detail, tagging/editing
│       │   ├── FeatureCapture/         # camera, import, cutout review
│       │   ├── FeatureOutfits/         # composer canvas, outfit list
│       │   ├── FeaturePlanner/         # calendar, outfit scheduling, wear log
│       │   └── FeatureSearch/          # search & filter surfaces
│       └── Tests/
│           ├── DomainTests/
│           ├── PersistenceTests/       # in-memory GRDB
│           ├── MediaPipelineTests/     # fixture images, golden masks
│           ├── SyncKitTests/
│           └── Feature*Tests/          # VM unit tests + snapshot tests
│
├── research-documentation/
└── fastlane/ (later)                   # CI lanes: test, snapshot-record, beta
```

**Dependency rules (enforced by target declarations):**
- `Domain` depends on nothing.
- `Persistence`, `MediaPipeline`, `SyncKit`, `Purchases` depend on `Domain` (+ their system/third-party frameworks). They never import SwiftUI.
- `Feature*` depend on `Domain` + `DesignSystem` only - features receive services as protocol values, never import `Persistence`/`SyncKit` concretions, and never import each other. Cross-feature navigation goes through the app-layer router.
- `ClosetApp` (composition root) is the only place that sees every concrete type and wires live implementations ([DECODE's dependency-graph guidance](https://decode.agency/article/project-modularization-swift-package-manager/)).

### 6.3 Testing strategy

- **Unit tests: Swift Testing** (`@Test`/`#expect`), Apple's XCTest successor since Xcode 16. Parallel-by-default execution keeps the suite honest about shared state and fast on CI ([Swift Testing vs XCTest comparison](https://blogs.infosys.com/digital-experience/mobility/swift-testing-vs-xctest-a-comprehensive-comparison.html), [what stays in XCTest](https://blakecrosley.com/blog/swift-testing-vs-xctest)). Highest-value targets in this codebase: the outfit-composer reducer, tag/filter query logic against in-memory GRDB, migration tests (open old-schema fixture DBs), pipeline state-machine transitions, and sync conflict resolution.
- **Snapshot tests: [pointfreeco/swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing)** for DesignSystem components and each feature's key screens, recorded on one pinned simulator/OS in light+dark and at accessibility text sizes - the cheap way to hold pixel-level quality on an app whose product *is* visual ([snapshot testing SwiftUI](https://medium.com/@ashokrwt/snapshot-testing-in-swiftui-d88640b4906d)). Deterministic inputs (fixture images, frozen dates) are prerequisites; the DI seams above provide them.
- **UI tests: minimal XCUITest smoke suite** - UI automation and performance testing remain XCTest-only ([Swift Testing coverage limits](https://blakecrosley.com/blog/swift-testing-vs-xctest)) - covering exactly the flows that must never break: add item (import path) → appears in grid → create outfit → plan on calendar. Camera-hardware flows are excluded from simulator CI and hand-verified on device.
- **Per-target test bundles** keep feedback local: touching `FeatureOutfits` runs its tests in seconds without building the world.

---

## 7. Cross-platform posture

No cross-platform framework now; the app ships iOS-native. But today's choices change tomorrow's port cost:

**Choices made above that make a later Android/web expansion easier:**
- **Local-first with a plain SQLite schema**: the schema, migrations, and query semantics port to Room/SQLDelight nearly verbatim, and every user's device holds their full data, so no platform migration ever needs a data-hostage negotiation.
- **Database-observation UI loop**: intent → write → observe is exactly Room + Flow + Compose on Android; the app's mental model transfers even though no code does.
- **Pure-Swift `Domain` with protocol seams**: framework-free business logic is the easiest kind to re-express - or to replace wholesale with a KMP shared module later, since KMP shares exactly this layer (business logic, not UI) and explicitly supports starting from an isolated core ([Kotlin Multiplatform docs](https://kotlinlang.org/docs/multiplatform/build-ios-android-app.html), [KMP overview](https://kotlinlang.org/multiplatform/)).
- **CloudKit confined to a `SyncKit` transport implementation**: CloudKit has no Android story, so keeping it out of the domain and out of the canonical data path caps the blast radius of replacing it with Supabase/custom sync ([CloudKit's cross-platform weakness](https://developer.apple.com/forums/thread/96831)).
- **RevenueCat entitlements**: cross-platform subscription state from day one of monetization ([StoreKit 2 vs RevenueCat](https://theswiftk.it.com/blog/storekit-2-vs-revenuecat-ios-subscriptions)).
- **Outfits stored as data** (section 4.5): collages render on any platform; no iOS-only baked artifacts.

**Choices that would make it harder, consciously accepted:**
- SwiftUI UI code (all of `DesignSystem` and `Feature*`) is not portable - accepted; UI is exactly what "iOS-native first" means.
- Vision-based background removal is Apple-only; Android needs its own segmentation (MLKit or a bundled model). The pipeline's stage boundaries make that a swap, not a redesign.
- HEIC-everywhere needs a JPEG/PNG export-conversion path for web/Android sharing.
- SwiftData or `NSPersistentCloudKitContainer` would have been the *actually* hard-to-port choices (opaque store + Apple-only sync as source of truth); avoiding them was partly a portability call.

**What was deliberately not done:** adopting KMP/Flutter/React Native now. The camera/ML/scroll-performance quality bar of this app is exactly where cross-platform frameworks bleed, and KMP-from-day-one would put a second toolchain in the critical path of an iOS-only release ([KMP's own guidance frames it as sharing logic under native UIs](https://kotlinlang.org/docs/multiplatform/build-ios-android-app.html)). If Android demand materializes, the decision point is "re-implement Domain in Kotlin vs adopt KMP for shared domain" - both are open because Domain is small, pure, and seam-fronted.

---

## 8. Risks and tradeoffs (what is being traded away)

1. **GRDB over SwiftData trades Apple-paved convenience for control.** No `@Query` property wrappers, no free CloudKit toggle; the team writes SQL-adjacent code and owns its migrations. Also a bus-factor risk: GRDB is community-maintained with a dominant single maintainer. Mitigation: it is mature, widely deployed, and confined behind `Persistence`; the fallback (Core Data) sits behind the same repository protocols.
2. **Skipping TCA trades enforced consistency for convention.** MVVM's discipline lives in code review, not the compiler; view-model sprawl is a real failure mode as the team grows. Mitigation: the database-observation loop removes most cross-screen state bugs by construction; the one complex surface (composer) gets a reducer-style, exhaustively-tested state model; conventions are documented in the repo.
3. **On-device segmentation trades peak cutout quality for cost/privacy/offline.** Apple's generic subject lift will lose to garment-tuned cloud models on hard cases. Mitigation: originals + masks retained, re-runnable, user-reviewable; premium cloud-assist remains an additive option.
4. **CloudKit in v1.x trades multi-platform reach for zero-cost, zero-friction sync.** It is a conscious dead end for Android/web, capped by local-first + the `SyncService` seam; the exit is a re-upload to the v2 backend. The other direction (Supabase from day one) was rejected because it buys nothing for a single-user iOS app while adding accounts, server cost, and ops.
5. **Deferring any backend in v1 trades early web presence and server-side telemetry for shipping speed and privacy simplicity.** Accepted for a personal-utility v1.
6. **SwiftUI-only rendering risks grid jank on older devices at large library sizes.** Mitigation: ingest-time thumbnails + cache discipline, a profiling gate in the beta checklist, and a scoped `UICollectionView` escape hatch.
7. **HEIC-everywhere trades interop friction for storage efficiency.** Export paths convert; nothing is lossy-recompressed twice in normal use.
8. **Hand-rolled image cache in v1 trades a solved library problem for a smaller dependency surface.** Bounded risk: it is ~200 lines over NSCache + ImageIO, and Nuke is pre-selected if requirements outgrow it.

---

## 9. Assumptions and gaps

**Assumptions (revisit if wrong):**
- Single-user personal closet at launch; sharing/social is post-v1. Closet sizes assumed in the hundreds to low thousands of items (the persistence choice holds far beyond that; the *UI* assumptions were made at this scale).
- Minimum deployment target iOS 18 (everything load-bearing needs 17+; 18 assumed acceptable for reach in late 2026). SwiftData-style iOS 26-only features were treated as unavailable as baseline.
- Team is small (1-3 iOS engineers) without prior TCA investment; a TCA-fluent team could reasonably weigh section 2 differently.
- Monetization is subscription-shaped and iOS-App-Store-only initially.

**Gaps requiring a prototype spike (in priority order):**
1. **Segmentation quality on real closet photos** - flat-lay, on-hanger, worn, dark garments on dark backgrounds, translucent fabrics. Build a 50-image fixture set; score `VNGenerateForegroundInstanceMaskRequest` masks by eye against a remove.bg baseline. This decides how prominent the "keep original" path must be.
2. **Grid scroll performance** at 2,000 items with 512px HEIC thumbs on the oldest supported device; validates the LazyVGrid-first bet before any UIKit fallback work.
3. **GRDB + CKSyncEngine integration effort** - the pattern is documented ([Superwall's walkthrough](https://superwall.com/blog/syncing-data-with-cloudkit-in-your-ios-app-using-cksyncengine-and-swift-and-swiftui), [Apple's sample](https://github.com/apple/sample-cloudkit-sync-engine)) but this repo's conflict policy (last-writer-wins per field vs per record, tombstone GC) needs a spike before the v1 schema freezes its sync columns.
4. **Composer rendering** with 10+ alpha cutout layers under gesture load (Canvas vs layered `Image` views).
5. **Storage growth telemetry** - validate the ~2.3MB/item estimate against real captures before writing the settings/storage UX.

**Known unverifiables (flagged inline where used):**
- The "GRDB ~20x faster inserts than SwiftData" figure is a single third-party benchmark ([fractal-dev](https://fractal-dev.com/blog/ios-databases)); treat as directional until the persistence spike reproduces it on this schema.
- All pricing (remove.bg, R2/S3, RevenueCat's fee structure) is as-published in 2025-2026 sources and drifts; re-quote at decision time.
- CKShare participant/record limits are as reported by practitioners ([contagious.dev](https://contagious.dev/blog/cloudkit-sharing-five-tips-and-tricks/), [Apple forums](https://developer.apple.com/forums/thread/683185)); Apple does not publish all of them crisply, which is itself a mark against CloudKit for the sharing phase.
