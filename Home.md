# Muvil

Welcome to the Muvil Wiki.

Use this space to document the project’s purpose, architecture, APIs, and workflows. Keep pages concise and link related content.

- [[SMART Criteria]]  
- [[User Stories]]  
- [[Requirements]]  
- [[Risks]]

## Skillingo Wiki — Unified MVP Documentation

### Project Overview

**Skillingo** is a dual-purpose mobile application inspired by **Duolingo**, designed to enhance **21st-century skills** through gamified, community-driven learning experiences.

The app combines **interactive lessons**, **progress tracking**, and a **collaborative knowledge hub**, where learners can create and share their own micro-challenges, tips, and insights to help others improve key soft skills.

---

### Core Concepts

1. **Learning Module — 21st-Century Skills**  
   A gamified educational platform focused on **Communication, Collaboration, Creativity, and Critical Thinking**, featuring structured lessons, interactive challenges, and progress analytics.

2. **Community Hub — Shared Learning**  
   A secondary module where users can **share short lessons, learning streaks, and insights**, reinforcing a culture of peer learning and continuous improvement.

---

### Objectives

| Module | Objective |
|--------|------------|
| **21st-Century Skills** | Provide an engaging and effective learning experience through lessons, challenges, and real-time feedback. |
| **Community Hub** | Enable users to share, explore, and rate community-created learning content to foster motivation and collaboration. |

---

### Success Criteria

#### 1. 21st-Century Skills Module

| Category | Criterion |
|-----------|------------|
| **Learning Engagement** | At least 85% of users complete 3 lessons per week. |
| **Progress Tracking** | Skill levels update in real time with less than 2 seconds delay. |
| **Gamification Impact** | 70% of users report higher motivation than with traditional learning tools. |
| **Usability** | App maintains 95% crash-free rate and loads under 3 seconds. |

#### 2. Community Hub

| Category | Criterion |
|-----------|------------|
| **Participation** | 60% of users post or rate at least one community challenge in their first month. |
| **Quality Control** | 90% of published content passes moderation checks. |
| **Engagement** | 75% of users interact weekly with shared lessons or discussions. |
| **Security** | 0 unauthorized content edits or data breaches. |

---

### Requirements & Constraints

| Type | 21st-Century Skills | Community Hub |
|------|---------------------|----------------|
| **Functional** | Real-time progress tracking, authentication, gamification. | User-generated content, moderation system, rating and feedback tools. |
| **Non-Functional** | Performance, accessibility, data protection. | Scalability, content validation, smooth integration with main learning module. |
| **Constraints** | 6-month development window, limited budget for adaptive AI feedback. | 8-month release target, limited cloud storage for user media. |

---

### Risks

| Type | Risk | Mitigation |
|------|------|-------------|
| **Technical** | Firebase cost overruns or performance bottlenecks. | Optimize queries, use caching and usage limits. |
| **Engagement** | Users may lose interest after initial use. | Progressive challenges, achievement badges, and community rewards. |
| **Community** | Low-quality or inappropriate shared content. | Content moderation, report system, and reputation-based posting limits. |
| **Scalability** | Slow performance under high load. | Implement lazy loading, pagination, and Firestore indexing. |

---

### Technical Architecture

#### Client-Server Model

# **(HERE I WILL PUT AN IMAGE LATER)**

---

### Database Design (Firestore)

#### Collections Overview

- **`users`** → Basic info, XP, level, stats  
- **`userProgress`** → Individual progress by skill  
- **`lessons`** → Lesson metadata (title, difficulty, XP, type)  
- **`communityPosts`** → User-created lessons, tips, or challenges  
- **`moderationQueue`** → Pending community submissions for review  

---

### Gamification System

| Event | XP Earned |
|--------|------------|
| Lesson completed | 10–50 XP |
| Daily login | 5 XP |
| 7-day streak | +10 XP/day |
| Approved community contribution | 20 XP |

**Level formula:** `level = floor(sqrt(totalXP / 100))`

#### Achievements

- *Hot Streak* — 7-day login streak  
- *Lesson Master* — Complete all lessons in one skill  
- *Community Mentor* — Share 5 approved micro-lessons  
- *Perfectionist* — Score 100% on 10 lessons  

---

### Security & Data Rules

- Users can only access and modify their own learning data.  
- Community posts are read-only after approval.  
- Admins and moderators manage reported content.  
- Session tokens expire after 30 days for security.  

---

### Performance Targets

| Feature | Target Load Time |
|----------|------------------|
| App Launch | < 2s |
| Lesson Load | < 1.5s |
| Community Feed | < 2s |
| Post Detail | < 2s |

**Optimization Strategies:**  
Firestore caching, compressed images, pagination, lazy loading, and code minification.

---

**Skillingo** empowers users to learn, create, and share — transforming personal growth into a collective journey through gamified education.
