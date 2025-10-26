# R-001-Performance

Type: Non-Functional  
Title: Mobile and In-App Wiki performance targets

## Description

The mobile app and integrated wiki must feel fast and responsive, with predictable latency for key user flows (onboarding, lesson start, progress updates, and wiki article views).  
Targets are inspired by popular learning platforms such as Duolingo and Notion-style wiki responsiveness.

## Acceptance / Validation

- Lesson screen load time (95th percentile): < 2 seconds  
- App cold start on mid-range Android device: < 3 seconds  
- Wiki article view (95th percentile): < 2 seconds  
- Smooth scrolling and animation stability: 60 FPS average  

**Verification method:**  
Automated performance tests, Firebase Performance metrics, and Android Studio profiler validation. Server-side APM used for wiki endpoints.

## Constraints & Assumptions

- Mid-range device profile used for benchmarks (4 GB RAM, 4G/30 Mbps).  
- CDN and caching for static lesson assets and wiki pages.  
- Progressive image loading for lightweight UX.

## Traceability

- User Story(ies): [[US-001-Onboarding]], [[US-002-Progress-Tracking]]  
- Tests: instrumentation benchmarks; CI smoke performance checks.  
- Related: caching and lazy loading strategy documentation.
