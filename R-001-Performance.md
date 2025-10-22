# R-001-Performance

Type: Non-Functional
Title: Mobile and Wiki performance targets

## Description

The mobile app and in-app wiki must feel fast and responsive, with predictable latency for core user flows (onboarding, lesson start, search, and page view). Targets are inspired by widely-used benchmarks (e.g., Duolingo-like snappiness and Wikipedia-like page speeds).

## Acceptance / Validation

- Lesson screen load time (95th percentile): < 2 seconds
- App cold start on mid-range Android device: < 3 seconds
- Wiki page view and search result load (95th percentile): < 2 seconds
- Smooth scrolling stability: 60 FPS for typical content

Verification method:

- Automated performance tests and Firebase Performance (or similar) metrics; Android Studio profiler for local validation; server-side APM for wiki endpoints.

## Constraints & Assumptions

- Mid-range device profile used for targets; reasonable mobile network conditions (e.g., 4G/30 Mbps) assumed for p95 targets.
- CDN and caching configured for static assets and wiki content.

## Traceability

- User Story(ies): [[US-001-Onboarding]]
- Tests: instrumentation benchmarks; CI smoke perf checks.
- Related: caching strategy, image optimization, pagination/search tuning.
