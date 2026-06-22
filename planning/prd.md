# TikTok Web Clone — Product Requirements Document

## 1. Vision
A web-based short-form video platform — a focused TikTok clone. Users sign in, scroll an infinite, personalized "For You" feed of short (10s–60s) user-uploaded videos, engage via likes and comments, upload/record their own videos, and track performance from a creator dashboard. Web-first, not mobile-native.

## 2. Target Users
- **Casual viewers** — younger users with short attention spans who want instant-dopamine doomscrolling of videos tuned to their interests.
- **Creators / influencers** — people who want a frictionless way to upload videos and see engagement statistics.

## 3. Tech Stack & Architecture
- **Frontend:** Vite + React + TypeScript (scaffold already in `@latest/`).
- **Auth:** Firebase Authentication — **Google sign-in only**. Display name + profile picture sourced from the Google account.
- **Database:** Cloud Firestore (metadata, social data, analytics counters).
- **File storage:** Firebase Storage (video files + generated thumbnails).
- **FYP ranking:** Computed **client-side** over a candidate pool fetched from Firestore (avoids Cloud Functions / paid Blaze plan for the MVP). *Default — revisit if scale demands server-s/ide ranking.*

## 4. Core Features (MVP)

### 4.1 Accounts & Auth
- One-click Google sign-in / sign-up.
- Profile auto-populated with Google display name and avatar; user may override the avatar with an uploaded image (optional, nice-to-have).
- Logout.

### 4.2 For You Page (FYP)
- Infinite vertical scroll feed, one video at a time, autoplaying.
- Each video shows: creator handle, caption/title, tags, like button + count, comments entry point + count.
- Videos already seen by the user are de-prioritized/excluded within a session.

### 4.3 Video Playback & Engagement
- Autoplay on scroll-into-view, pause on scroll-away.
- **Like / unlike** (one per user per video).
- **Comments:** flat list (no nested replies), chronological. No comment-likes or threading in MVP.
- **View counting:** a view is counted **once per user per video**, when playback reaches **≥ 2 seconds or 50%** (whichever comes first).
- **Watch %** (max fraction watched per user per video) is recorded for both the FYP algorithm and creator analytics.

### 4.4 Upload & Record
- **Upload:** select a video file from the computer.
- **Record:** capture in-browser via webcam (MediaRecorder API) with preview before posting.
- Length enforced to **10–60s**; out-of-range videos are rejected with a clear message.
- Format/size limits: accept common web formats (mp4/webm), max ~100 MB.
- On post, creator adds: **title**, **caption**, and **tags** (from the curated list).
- A thumbnail is generated/selected for profile grids and search results.

### 4.5 Tags (Curated Fixed List)
- A predefined set of ~15–20 categories (e.g. Comedy, Music, Dance, Sports, Food, Gaming, Education, Animals, Beauty, Travel, DIY, News, Fashion, Fitness, Tech). *Exact list TBD.*
- Each video can have 1–N tags from this list.

### 4.6 Search
- Search/browse videos by **tag** (primary).
- Title keyword match as a secondary convenience.

### 4.7 Public Profiles
- Tapping a creator opens their **public profile page**: avatar, handle, and a grid of their videos (with view/like counts).
- No follow system and no "Following" feed in MVP.

### 4.8 Creator Dashboard
- Lists the signed-in user's own videos with per-video: **views**, **likes**, **comment count**, and **average watch %**.

## 5. FYP Algorithm (MVP)
Personalized ranking from three signals, computed client-side over a candidate pool:

**Per-user tag-affinity profile** (stored on the user doc):
- On **like**: `affinity[tag] += 3` for each of the video's tags.
- On **watch**: `affinity[tag] += watchedFraction` for each tag.

**Candidate pool:** most recent N videos + most popular N videos the user hasn't seen this session.

**Score per candidate video:**
```
score = w1 · tagAffinityMatch   // Σ user.affinity[tag] over the video's tags
      + w2 · popularity          // normalized likes (+ views)
      + w3 · recency             // newer = small boost
```
Default weights `w1=1.0, w2=0.5, w3=0.3`, tunable.

**Cold start** (new user, no affinity): rank by popularity + recency only.

## 6. Data Model (Firestore + Storage)
- **`users/{uid}`** — handle, displayName, avatarUrl, tagAffinity map, createdAt.
- **`videos/{videoId}`** — ownerUid, title, caption, tags[], storageUrl, thumbnailUrl, durationSec, likeCount, viewCount, commentCount, createdAt.
- **`videos/{videoId}/comments/{commentId}`** — authorUid, text, createdAt.
- **`videos/{videoId}/likes/{uid}`** — exists ⇒ liked (enforces one-per-user).
- **`watchEvents/{uid}_{videoId}`** — maxWatchedFraction, viewCounted (bool), updatedAt.
- **Storage:** `videos/{videoId}.{ext}` and `thumbnails/{videoId}.jpg`.

*(Counts denormalized onto the video doc for cheap reads; updated transactionally on write.)*

## 7. User Stories
- As a **new user**, I sign in with Google in one click and get a profile with my name and picture.
- As a **casual viewer**, I doomscroll short videos and get instant dopamine.
- As a **casual viewer**, I see videos that match my interests and few that don't.
- As a **viewer**, I search by topic/tag to find videos I want.
- As a **creator**, I easily upload (or record) a video and add a title, caption, and tags.
- As a **creator**, I see views, likes, comments, and average watch % per video on my dashboard.
- As a **user**, I visit a creator's profile and browse their videos.

## 8. Non-Functional Requirements
- FYP feed first video interactive in < 3s on broadband. *Default target.*
- Videos stream progressively (no full-file download before playback).
- Responsive web layout (desktop + mobile browser), portrait-video oriented.
- Firestore Security Rules: users edit only their own videos/profile; likes/comments require auth.

## 9. Out of Scope (Not Yet)
- Direct messaging between users.
- TikTok Shop / commerce.
- Native mobile apps (web-first).
- Advanced/ML FYP algorithm.
- Follow system & Following feed.
- Comment replies/likes, duets, stitches, filters/effects.

## 10. Assumptions & Open Questions
- Final curated tag list needs sign-off.
- Avatar override, title-keyword search, and exact size/length limits are defaulted above — confirm or adjust.
- Client-side FYP ranking is acceptable for MVP scale.
