# US-001-Onboarding

As a new learner, I want to sign up and complete a guided onboarding so that I can start my first lesson quickly.

## Acceptance Criteria

- [ ] Given I open the Android app (built with Android Studio), when I choose Sign up with Email or Google, then my account is created and I enter the onboarding flow.
- [ ] Given I complete the tutorial, when I tap Start First Lesson, then the first lesson opens within 2 seconds on a mid‑range device.
- [ ] Given onboarding is complete, when I relaunch the app, then my progress is restored and visible on the Home screen.
- [ ] Given I skip onboarding, when I go to Home, then I can start the first lesson in 2 or fewer taps.

## Notes

- Non-functional: cold start < 3s; 95th percentile lesson load < 2s; analytics event for onboarding completion.
- Dependencies: performance targets and stable authentication provider configuration.

## Traceability

- Requirement(s): [[R-001-Performance]]
- Tests: UI tests for signup, onboarding flow, and first-lesson start; performance benchmarks.
- Related: design spec “Onboarding Flow” and initial Duolingo-style gamification cues.
