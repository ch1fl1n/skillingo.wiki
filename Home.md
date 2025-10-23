# Muvil

Welcome to the Muvil Wiki.

Use this space to document the project’s purpose, architecture, APIs, and workflows. Keep pages concise and link related content.

- [[SMART Criteria]]
- [[User Stories]]
- [[Requirements]]
- [[Risks]]

#Skillingo Wiki — Unified MVP Documentation

## Project Overview

**Skillingo** is a dual-purpose mobile application designed to enhance **21st-century skills** through gamified learning while also offering a **community-driven video game wiki platform**.

### Core Concepts

1. **Learning Module — 21st-Century Skills**  
   A gamified educational platform focused on **Communication, Collaboration, Creativity, and Critical Thinking**, with interactive lessons and real-time progress tracking.

2. **Video Game Wiki Module**  
   A collaborative and structured environment for users to discover, search, and contribute information about various video game universes.

---

## Objectives

| Module | Objective |
|--------|------------|
| **21st-Century Skills** | Provide an engaging and effective learning experience through lessons, challenges, and real-time feedback. |
| **Video Game Wiki** | Deliver a fast, reliable, and community-driven mobile platform to organize and share video game knowledge. |

---

## Success Criteria

### 1. 21st-Century Skills App

| Category | Criterion |
|-----------|------------|
| **Learning Engagement** | At least 85% of users complete 3 lessons per week. |
| **Progress Tracking** | Skill levels update in real time with less than 2 seconds delay. |
| **Gamification Impact** | 70% of users report higher motivation than with traditional learning tools. |
| **Usability** | App maintains 95% crash-free rate and loads under 3 seconds. |

### 2. Video Game Wiki

| Category | Criterion |
|-----------|------------|
| **Performance** | Pages and searches load in under 2 seconds 95% of the time. |
| **Content Coverage** | Each major game universe has at least 50 verified entries in the first release phase. |
| **Community Interaction** | 60% of users contribute edits or comments within their first month. |
| **Security** | 0 unauthorized edits thanks to moderation and verification systems. |

---

## Requirements & Constraints

| Type | 21st-Century Skills | Video Game Wiki |
|------|---------------------|------------------|
| **Functional** | Real-time progress tracking, authentication, gamification. | User registration, wiki browsing, content contribution. |
| **Non-Functional** | Performance, security, accessibility. | Fast loading, cross-platform design, data protection. |
| **Constraints** | 6-month development window, limited budget for advanced AI feedback. | 8-month release target, limited backend for heavy media hosting. |

---

## Risks

| Type | Risk | Mitigation |
|------|------|-------------|
| **Technical** | Firebase cost overruns or data leaks. | Strict Firestore rules, usage monitoring, aggressive caching. |
| **Gamification** | Low engagement or poor reward balance. | A/B testing, adaptive rewards, user feedback analysis. |
| **Community** | Malicious or false wiki submissions. | Mandatory moderation queue, content validation, reputation system. |
| **Scalability** | Performance degradation at scale. | Pagination, lazy loading, Firestore transactions. |

---

## Technical Architecture

### Client-Server Model

#**(HERE I WILL PUT AN IMAGE LATER)**


---

## Database Design (Firestore)

### Collections Overview

- **`users`** → Basic info, XP, level, stats  
- **`userProgress`** → Individual progress by skill  
- **`lessons`** → Lesson metadata (title, difficulty, XP, type)  
- **`wikiEntries`** → Video game articles with moderation status  
- **`moderationQueue`** → Pending entries and admin notes  

---

##  Gamification System

| Event | XP Earned |
|--------|------------|
| Lesson completed | 10–50 XP |
| Daily login | 5 XP |
| 7-day streak | +10 XP/day |
| Approved wiki contribution | 20 XP |

**Level formula:** `level = floor(sqrt(totalXP / 100))`

### Achievements
-  *Hot Streak* — 7-day login streak  
-  *Lesson Master* — Complete all lessons in one skill  
-  *Wiki Contributor* — 5 approved entries  
-  *Perfectionist* — Score 100% on 10 lessons  

---

##  Security & Data Rules

- Users can only access their own progress data.  
- Public wiki entries are read-only once published.  
- Only admins can moderate or delete content.  
- Session tokens expire after 30 days.  

---

##  Performance Targets

| Feature | Target Load Time |
|----------|------------------|
| App Launch | < 2s |
| Lesson Load | < 1.5s |
| Wiki Search | < 2s |
| Wiki Page | < 2s |

**Optimization Strategies:**  
Firestore caching, compressed images, pagination, lazy loading, and code minification.

---

##  Testing Strategy

- **Unit Tests:** ViewModel logic, repositories, XP calculations.  
- **Integration Tests:** Authentication, lesson flow, wiki contributions.  
- **Firebase Test Lab:** 5+ devices (Android 8–14).  
- **Crash Monitoring:** Firebase Crashlytics and Analytics.

---

##  Analytics & KPIs

### Key Events
- `lesson_completed` → Lesson performance and time spent.  
- `wiki_contribution` → Submission type and moderation result.  
- `weekly_engagement` → Lessons completed per week.  

### Key Metrics
- Weekly retention rate.  
- Average XP per user per day.  
- Contribution approval ratio.  

---

##  Development Roadmap (6 Months)

| Month | Focus | Deliverables |
|--------|--------|--------------|
| **1** | Setup | Firebase, authentication, MVVM structure |
| **2** | Skills Module | Lessons, XP system, progress dashboard |
| **3** | Wiki Module | Browsing, search, contribution system |
| **4** | Integration | Cross-module features, optimization |
| **5** | Testing | QA, device testing, bug fixes |
| **6** | Launch | Documentation, Play Store release |

---

##  UI/UX Guidelines

- Consistent **Material Design** style.  
- Bottom navigation tabs: **Skills**, **Wiki**, **Profile**.  
- Accessibility: TalkBack, high-contrast mode.  
- **Color Palette:**  
  - Primary: `#4CAF50` (Growth / Learning)  
  - Secondary: `#2196F3` (Trust / Knowledge)  
  - Accent: `#FF9800` (Gamification / Energy)  
  - Background: `#FAFAFA`  
  - Text: `#212121`  

---

##  Budget & Tools

| Item | Description | Cost |
|-------|--------------|------|
| **Firebase Free Tier** | Suitable for MVP (50k reads/day, 20k writes/day) | Free |
| **Firebase Blaze Plan** | For scaling if needed | $25–50/month |
| **Android Studio** | Development environment | Free |
| **Design Tools** | Figma / Adobe XD | Free–$10/month |
| **Project Management** | Trello / Jira / Notion | Free–$10/month |

---

##  Resources

- [Firebase for Android](https://firebase.google.com/docs/android/setup)  
- [Android Developer Guide](https://developer.android.com/guide)  
- [Kotlin Documentation](https://kotlinlang.org/docs/home.html)  
- [Material Design Guidelines](https://material.io/design)  

---

##  Definition of Done (MVP)

The MVP is considered **complete** when:

-  Users can register, log in, and manage profiles.  
-  20 lessons are active across 4 skill categories.  
-  Real-time progress tracking (<2s delay).  
-  XP, leveling, and achievement systems are functional.  
-  At least 50 wiki entries are live.  
-  Contribution and moderation systems work correctly.  
-  App maintains 95% crash-free rate.  
-  Success metrics are measurable in Firebase.  
-  Internal Play Store release is deployed.  

---

**Skillingo** merges learning and community — empowering users to grow skills, share knowledge, and engage through gamified experiences. 🚀
