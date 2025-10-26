# US-002-Progress-Tracking

As a returning learner, I want to see my progress and skill levels update in real time so that I can stay motivated and track my improvement.

## Acceptance Criteria

- [ ] Given I complete a lesson, when XP and skill progress are recalculated, then updates appear in <2 seconds.  
- [ ] Given I open the dashboard, when I view skill bars or stats, then they reflect my most recent activity.  
- [ ] Given I lose connection, when I complete a lesson offline, then progress syncs automatically once reconnected.

## Notes

- Non-functional: background sync within 5s of reconnect; offline cache for last 5 lessons.  
- Dependencies: Firestore real-time listeners and XP calculation logic.

## Traceability

- Requirement(s): [[R-001-Performance]]  
- Tests: Integration tests for XP updates, sync latency, and offline recovery.  
- Related: feature “Progress Dashboard” and local caching strategy.
