# US-003-Community-Contribution

As an active learner, I want to create and share short challenges or wiki-style insights so that others can learn from my experience and earn community XP.

## Acceptance Criteria

- [ ] Given I finish a lesson, when I tap “Share a tip,” then I can post a 200-character insight tagged by skill.  
- [ ] Given a community post is submitted, when it passes moderation, then it becomes visible in the Community Hub.  
- [ ] Given I browse a skill’s wiki section, when I open a post, then I can rate it (👍/👎) or report inappropriate content.

## Notes

- Functional: moderation queue, XP reward system, community feed pagination.  
- Dependencies: Firestore rules, Cloud Functions for content validation.

## Traceability

- Requirement(s): [[R-002-Community-Performance]] (future addition)  
- Tests: Moderation workflow tests, feed performance, and rating logic validation.  
- Related: “Community Hub” module in technical architecture.
