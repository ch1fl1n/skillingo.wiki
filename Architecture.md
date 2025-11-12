# Architectural View Model

This document describes the architecture of the **Skillingo** system using **architectural view model**, which provides multiple concurrent views to represent different aspects of the software architecture.

---

## Overview

The architectural view model consists of:

1. **Logical View** — System functionality from the end-user perspective
2. **Process View** — Dynamic behavior and runtime processes
3. **Physical View** — System deployment from a system engineer's perspective
4. **Scenarios (Use Case View)** — Use cases that tie all views together

---

## 1. Logical View

The logical view represents the **functionality** that Skillingo provides to end-users, focusing on the system's structural organization.

### 1.1 Class Diagram

```mermaid
classDiagram
direction LR
namespace Skillingo {
    class User {
     +String uid
     +String email
     +String displayName
     +int totalXP
     +int level
     +Date createdAt
     +login()
     +updateProfile()
     +getProgress()
    }
    class UserProgress {
     +String userId
     +String skillId
     +int currentXP
     +int level
     +Date lastUpdated
     +updateProgress()
     +calculateLevel()
    }
    class Lesson {
     +String lessonId
     +String title
     +String skillType
     +int difficulty
     +int xpReward
     +String content
     +start()
     +complete()
     +getQuestions()
    }
    class CommunityPost {
     +String postId
     +String authorId
     +String content
     +String skillTag
     +int upvotes
     +int downvotes
     +Date createdAt
     +String status
     +submit()
     +moderate()
     +rate()
    }
    class Achievement {
     +String achievementId
     +String name
     +String description
     +int xpReward
     +String criteria
     +unlock()
     +isUnlocked()
    }
    class ModerationQueue {
     +String queueId
     +String postId
     +String status
     +Date submittedAt
     +approve()
     +reject()
     +flag()
    }
}
    User "1" --> "0..*" UserProgress : tracks
    User "1" --> "0..*" Lesson : completes
    User "1" --> "0..*" CommunityPost : creates
    User "1" --> "0..*" Achievement : earns
    CommunityPost "1" --> "0..1" ModerationQueue : queued
    Lesson "1" --> "1" UserProgress : updates
```

### 1.2 State Diagram - User Journey

```mermaid
stateDiagram
  direction LR
  [*] --> Unauthenticated
  Unauthenticated --> Onboarding:Sign Up
  Onboarding --> Active:Complete Tutorial
  Active --> InLesson:Start Lesson
  InLesson --> Active:Complete/Exit
  Active --> BrowsingCommunity:Open Community Hub
  BrowsingCommunity --> CreatingPost:Create Content
  CreatingPost --> BrowsingCommunity:Submit
  BrowsingCommunity --> Active:Return to Dashboard
  Active --> ViewingProgress:Check Analytics
  ViewingProgress --> Active:Return
  Active --> Inactive:7 Days No Activity
  Inactive --> Active:Login Again
  Active --> [*]:Logout
```

---

## 2. Process View

The process view describes the **dynamic aspects** of the system, including concurrency, synchronization, and runtime behavior.

### 2.1 System Processes

#### Frontend Processes (Expo App)

- **UI Thread**: Handles user interface rendering and interactions (React Native)
- **Background Sync**: Manages offline data synchronization
- **Cache Manager**: Handles local data persistence (AsyncStorage, SQLite)
- **Analytics Worker**: Collects and batches telemetry data

#### Backend Processes (Supabase)

- **Authentication Service**: Validates user credentials and manages sessions (Supabase Auth)
- **Realtime Listeners**: Real-time data synchronization (Supabase Realtime)
- **Edge Functions**: Serverless business logic execution
  - Content Moderation
  - XP Calculation
  - Achievement Triggers
  - Analytics Processing

### 2.2 Process Interaction Diagram

```mermaid
sequenceDiagram
  participant User as User
  participant App as Expo App
  participant Auth as Supabase Auth
  participant DB as Supabase DB
  participant EF as Edge Functions

  autonumber
  User ->> App: Open App
  App ->> Auth: Check Session
  Auth -->> App: Session Valid
  App ->> DB: Subscribe to User Data
  DB -->> App: Real-time Updates
  User ->> App: Complete Lesson
  App ->> DB: Write Lesson Completion
  DB ->> EF: Trigger XP Calculation
  EF ->> DB: Update User Progress
  DB -->> App: Push Progress Update
  App -->> User: Display New Level/XP
  User ->> App: Submit Community Post
  App ->> DB: Write to Moderation Queue
  DB ->> EF: Trigger Moderation Check
  EF ->> EF: Validate Content
  EF ->> DB: Update Post Status
  DB -->> App: Status Update
  App -->> User: Show Submission Confirmation
```

### 2.3 Concurrency Model

- **Real-time Synchronization**: Supabase Realtime listeners provide live updates to user progress and community content
- **Optimistic UI Updates**: Local cache updates immediately while backend sync happens asynchronously
- **Conflict Resolution**: Last-write-wins for user progress; moderation queue prevents concurrent edits to community posts
- **Background Workers**: Expo TaskManager schedules periodic sync tasks when offline

---

## 3. Physical View

The physical view depicts the system from a **system engineer's perspective**, showing the deployment architecture and infrastructure.

### 3.1 Infrastructure Specifications

| Component | Technology | Location | Scaling |
|-----------|-----------|----------|---------|
| **Mobile App** | Expo (React Native) | User devices (iOS/Android/Web) | N/A |
| **Authentication** | Supabase Auth | Global | Auto-scaled by Supabase |
| **Database** | Supabase Postgres | Multi-region (US/EU) | Auto-scaled |
| **Compute** | Supabase Edge Functions | us-central1 | Auto-scaled |
| **Storage** | Supabase Storage | Multi-region | Auto-scaled |
| **CDN** | CDN | Global edge locations | Auto-scaled |
| **Analytics** | Expo Analytics | Managed service | Managed service |

### 3.2 Network Communication

- **Protocol**: HTTPS/TLS 1.3 for all communications
- **WebSockets**: For real-time Firestore updates
- **REST API**: Cloud Functions HTTP endpoints
- **Authentication**: JWT tokens with 30-day expiry
- **Rate Limiting**:
  - 10 requests/second per user for writes
  - 100 requests/second per user for reads
  - Cloud Functions: 1000 concurrent executions

### 3.3 Data Storage Strategy

**Hot Data** (Supabase Postgres)

- User profiles and authentication state
- Current user progress and XP
- Recent community posts (last 30 days)
- Active moderation queue

**Cold Data** (Supabase Storage)

- User-uploaded media (images, videos)
- Historical analytics data (>90 days)
- Lesson content assets (images, audio)

**Cache** (Local - Expo App)

- Last 5 completed lessons
- User profile and progress
- Community feed (last 50 posts)
- Offline lesson content

---

## 4. Scenarios (Use Case View)

The scenarios view ties all other views together using **concrete use cases** that demonstrate how the system works end-to-end.

### 4.1 Key Scenarios

#### Scenario 1: New User Onboarding

**Related User Story**: [[US-001-Onboarding]]

**Flow:**

1. User opens app for the first time
2. Splash screen loads (Logical: UI Component)
3. Authentication screen appears (Physical: Firebase Auth)
4. User signs up with Google (Process: Auth Service validates)
5. Tutorial screens guide user (Logical: Onboarding Manager)
6. User completes tutorial (Process: Analytics event fired)
7. Dashboard loads with first lesson (Development: Repository fetches from Firestore)
8. User starts first lesson within 2 seconds (Physical: Cached data + CDN assets)

**Participating Components:**

- Logical: UI Layer, Authentication Service, Onboarding Manager
- Process: Auth validation, Analytics worker, Real-time listener
- Development: UI module, ViewModel, Repository, Firebase SDK
- Physical: Android device, Firebase Auth, Firestore, CDN

---

#### Scenario 2: Real-Time Progress Tracking

**Related User Story**: [[US-002-Progress-Tracking]]

**Flow:**

1. User completes a lesson challenge
2. App submits completion event (Logical: Progress Tracker)
3. Local cache updates optimistically (Development: Room Database)
4. Firestore receives completion data (Physical: HTTPS write to Firestore)
5. Cloud Function triggered automatically (Process: XP Calculation Function)
6. XP and level calculated based on formula (Development: Gamification logic)
7. Firestore updated with new progress (Physical: Distributed write)
8. Real-time listener pushes update to app (Process: WebSocket notification)
9. UI reflects new XP/level within 2 seconds (Logical: Progress Dashboard)

**Participating Components:**

- Logical: Lesson Manager, Progress Tracker, Gamification Engine
- Process: Cloud Function, Real-time sync, Background worker
- Development: Service layer, Repository, Cloud Functions module
- Physical: Android device, Firestore multi-region, Cloud Functions instances

---

#### Scenario 3: Community Content Contribution

**Related User Story**: [[US-003-Community-Contribution]]

**Flow:**

1. User taps "Share a tip" after completing lesson
2. Content creation screen opens (Logical: Content Manager)
3. User writes 200-character insight with skill tag
4. User submits post (Development: Validation in UI layer)
5. Post written to moderation queue (Physical: Firestore write)
6. Cloud Function triggered for content moderation (Process: Moderation workflow)
7. Automated checks run (profanity filter, spam detection)
8. Post approved and moved to public feed (Development: Status update)
9. Author receives XP reward (Process: Gamification function)
10. Other users see post in Community Hub (Logical: Discovery Engine)
11. Users can rate or report content (Process: Feedback system)

**Participating Components:**

- Logical: Content Manager, Moderation System, Discovery Engine, Gamification Engine
- Process: Cloud Function (moderation), Real-time feed updates, XP trigger
- Development: Community module, Cloud Functions (moderation), Repository
- Physical: Firestore, Cloud Functions, multi-device sync

---

#### Scenario 4: Offline Learning & Sync

**Flow:**

1. User opens app without internet connection
2. App loads cached lessons from Room database (Physical: Local storage)
3. User completes lesson offline (Logical: Lesson Manager)
4. Progress stored in pending sync queue (Development: Cache Manager)
5. User regains connectivity (Physical: Network state change)
6. Background sync worker activated (Process: WorkManager)
7. Pending progress synced to Firestore (Physical: Batch writes)
8. Cloud Functions process updates (Process: XP calculation)
9. Real-time listeners update app with server state (Process: WebSocket)
10. Offline badge removed, progress validated (Logical: UI update)

**Participating Components:**

- Logical: Lesson Manager, Cache Manager, Progress Tracker
- Process: Background sync worker, Cloud Functions, Conflict resolution
- Development: WorkManager, Repository, Room Database
- Physical: Android local storage, Firestore, Cloud Functions

---

### 4.2 Scenario Cross-Reference Matrix

| Scenario | Logical View | Process View | Development View | Physical View |
|----------|--------------|--------------|------------------|---------------|
| **Onboarding** | UI, Auth Service, Onboarding Manager | Auth validation, Analytics | UI module, Repository, Firebase SDK | Firebase Auth, Firestore, CDN |
| **Progress Tracking** | Progress Tracker, Gamification | Real-time sync, Cloud Functions | Service layer, Room DB | Firestore multi-region, Cloud Functions |
| **Community Contribution** | Content Manager, Moderation | Moderation workflow, XP triggers | Community module, Cloud Functions | Firestore, Cloud Functions, multi-device |
| **Offline Sync** | Cache Manager, Progress Tracker | Background workers, Conflict resolution | WorkManager, Repository | Android local storage, Firestore |

---

## Summary

The **architectural view model** for Skillingo provides a comprehensive understanding of the system from multiple perspectives:

1. **Logical View**: Defines the core modules (Learning, Community, User Management) and their interactions through class diagrams and state machines
2. **Process View**: Describes runtime behavior, concurrency, and real-time synchronization between Expo app and Supabase backend
3. **Physical View**: Maps the deployment to Supabase infrastructure with auto-scaling, multi-region support, and CDN delivery
4. **Scenarios**: Ties everything together with concrete use cases like onboarding, progress tracking, community contributions, and offline sync

This architecture supports Skillingo's goals of providing a **fast, engaging, and scalable** gamified learning platform with strong community features.
