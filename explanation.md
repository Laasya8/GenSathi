# GenSathi — Complete Project Architecture, Tech Stack & Workflow Guide

> **Project Name:** GenSathi  
> **Repository:** [GenSathi GitHub](https://github.com/Laasya8/GenSathi)  
> **Live Deployment:** [gensathi-three.vercel.app](https://gensathi-three.vercel.app/)  
> **Category:** Civic Tech / Smart City Governance / Community Engagement  

---

## 1. Executive Summary & Project Overview

**GenSathi** is a modern, full-stack civic engagement and complaint management platform designed to bridge the gap between citizens and municipal authorities. 

### The Problem
Traditional civic reporting systems are slow, non-transparent, and lack citizen engagement. Citizens report potholes, garbage dumps, or broken streetlights into a black hole with no real-time status updates, leading to apathy.

### The Solution
GenSathi transforms civic reporting into a transparent, real-time, and gamified experience:
- **For Citizens:** A 5-step intuitive reporting wizard with auto-location capture, image validation, duplicate issue detection within 150m, live status tracking, community upvoting, and an XP/Leaderboard gamification system.
- **For Authorities / Admins:** A dark-mode Command Center equipped with interactive Leaflet GIS maps, priority filtering, single-click status updates, and mandatory **Proof of Resolution** photo uploads (Before/After comparison).

---

## 2. Tech Stack & Architectural Justification

GenSathi is engineered using a modern, serverless full-stack architecture carefully selected for performance, real-time responsiveness, security, and developer velocity.

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                 FRONTEND LAYER                                  │
│       Next.js 16 (App Router)  │  React 19  │  Tailwind CSS  │  Leaflet GIS       │
└────────────────────────────────────────┬────────────────────────────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                 API / SERVERLESS                                │
│                     Next.js API Route (/api/upload - Node.js)                   │
└───────────────────┬─────────────────────────────────────────┬───────────────────┘
                    │                                         │
                    ▼                                         ▼
┌───────────────────────────────────────┐ ┌───────────────────────────────────────┐
│            DATABASE & AUTH            │ │             MEDIA STORAGE             │
│   Firebase Auth + Google OAuth        │ │   Cloudinary (Image CDN & Optimization│
│   Firestore (NoSQL Real-Time Sync)    │ │   Dynamic 1920x1920 Transformed Media)│
└───────────────────────────────────────┘ └───────────────────────────────────────┘
```

### Why This Specific Tech Stack?

| Technology | Selected Version | Why Only This Technology? (Rationale) |
| :--- | :--- | :--- |
| **Next.js (App Router)** | `^16.1.6` | **Serverless API Routes & SSR/CSR Hybrid:** Next.js provides built-in serverless API routes (`/api/upload`) allowing secret API keys (`CLOUDINARY_API_SECRET`) to stay strictly server-side. File-based routing and React 19 support ensure instant page transitions and server-rendered initial loads. |
| **TypeScript** | `^5.9.3` | **Strict Type Safety:** Prevents runtime errors across complex domain entities like `Complaint`, `User`, `Location`, and `ValidationResult`. Ensures consistent API contracts between client components and Firestore models. |
| **Tailwind CSS** | `^3.4.1` | **Glassmorphic & Dual-Theme Styling:** Enables rapid creation of high-end glassmorphism UIs (`backdrop-blur-xl`, `bg-white/5`), responsive layouts, and dual visual identities (clean light theme for citizens, deep space dark theme for admin command center) without CSS bundle bloat. |
| **Firebase Firestore** | `^12.9.0` | **Real-Time Data Sync (`onSnapshot`):** Standard REST APIs require polling. Firestore provides native WebSocket subscriptions so maps and dashboards automatically re-render the instant an issue is reported or resolved. |
| **Firebase Auth** | `^12.9.0` | **Seamless Multi-Provider Auth:** Out-of-the-box Google OAuth and Email/Password authentication with zero session server management required. |
| **Cloudinary** | `^2.9.0` | **Server-Side Transformations & Global CDN:** Automatically compresses, auto-formats (WebP/AVIF), and resizes uploaded complaint photos to a maximum 1920x1920 resolution before serving, drastically reducing bandwidth and load times. |
| **Leaflet & React-Leaflet** | `^1.9.4` / `^5.0.0` | **Open-Source Interactive GIS Maps:** Unlike Google Maps API which incurs heavy per-tile costs and key restrictions, Leaflet + OpenStreetMap provides free, lightweight, highly customizable map rendering with custom pin icons and circle overlays. |
| **ngeohash** | `^0.6.3` | **Geospatial Indexing:** Converts `(latitude, longitude)` coordinates into 8-character string geohashes stored in Firestore, enabling rapid spatial bounding box queries for nearby duplicate checks. |

---

## 3. End-to-End Routing & Page Map

GenSathi follows the Next.js 16 **App Router** convention (`app/` directory).

```
app/
├── page.tsx                    # Landing Page (Public overview, CTAs, features)
├── login/
│   └── page.tsx                # Authentication Page (Google Sign-In & Email/Password)
├── dashboard/
│   ├── page.tsx                # Citizen Dashboard (User stats, recent activity, live map)
│   └── submit/
│       └── page.tsx            # 5-Step Complaint Submission Wizard
├── complaint/
│   └── [id]/
│       └── page.tsx            # Public Complaint Detail View (Timeline, photo comparison, upvotes)
├── status/
│   └── page.tsx                # Issue Tracking & Search Portal
├── leaderboard/
│   └── page.tsx                # Community Gamification Leaderboard (XP, Levels, Ranks)
├── admin/
│   ├── page.tsx                # Admin Operations Command Center (GIS map, triage metrics)
│   └── complaint/
│       └── [id]/
│           └── page.tsx        # Admin Detail Action Portal (Status updates, proof upload)
└── api/
    └── upload/
        └── route.ts            # Secure Serverless Route for Cloudinary uploads & deletes
```

### Page Descriptions & Functionality

1. **`/` (Landing Page)**: Introduces GenSathi's mission, displays live platform metrics, explains the 3-step citizen process, and links to report issues.
2. **`/login`**: Handles authentication via Firebase Auth. Automatically provisions a Firestore user profile document upon first sign-in.
3. **`/dashboard`**: Primary hub for citizens showing total XP earned, level badges, recent civic reports nearby, and quick action shortcuts.
4. **`/dashboard/submit`**: The core reporting interface. Guides users through a 5-stage wizard:
   - *Step 1: Category Picker* (Potholes, Water Supply, Garbage, Electricity, etc.)
   - *Step 2: Photo Upload & Verification* (Exif analysis, resolution check, file size validation)
   - *Step 3: Location Capture* (GPS auto-detection + reverse geocoding to street address)
   - *Step 4: Details Entry* (Issue title, description)
   - *Step 5: Review & Submit* (Overview check before dispatching)
5. **`/complaint/[id]`**: Deep link to a specific report. Shows interactive map marker, issue provenance, resolution status badge, and community upvote button.
6. **`/status`**: Searchable public registry allowing citizens to filter complaints by status (`submitted`, `under_review`, `in_progress`, `resolved`), category, or search term.
7. **`/leaderboard`**: Gamification view ranking top community contributors by XP points earned through reporting and upvoting verified issues.
8. **`/admin`**: High-density operational dashboard for municipal officers with real-time Leaflet map markers colored by status/priority and quick filter controls.
9. **`/admin/complaint/[id]`**: Admin action center allowing officials to change issue status, assign priority (`Low`, `Medium`, `High`, `Critical`), add official notes, and upload **Proof of Resolution** photos.

---

## 4. End-to-End Workflows & Data Flow

### Workflow A: Citizen Submitting a Civic Issue

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as 🧑‍💼 Citizen
    participant App as 🖥️ Next.js Frontend (/dashboard/submit)
    participant Geo as 📍 Browser Geolocation API
    participant API as ⚡ Next.js API Route (/api/upload)
    participant Cloud as ☁️ Cloudinary Storage
    participant DB as 📁 Firebase Firestore

    Citizen->>App: Selects Category & Selects Photo
    App->>App: Runs Client-Side Validation (FileType, Exif, Size)
    Citizen->>App: Confirms GPS Location
    App->>Geo: Requests getCurrentPosition()
    Geo-->>App: Returns (lat, lng) & reverse geocodes address
    App->>DB: Checks for duplicates (Haversine distance < 150m)
    alt Duplicate Found
        DB-->>App: Returns existing complaint details
        App-->>Citizen: Prompts modal to Upvote existing issue instead
    end
    Citizen->>App: Enters Title/Description & Clicks "Submit Report"
    App->>API: POST /api/upload (FormData with image file)
    API->>Cloud: Uploads image using server credentials (CLOUDINARY_API_SECRET)
    Cloud-->>API: Returns secure image URL & public_id
    API-->>App: Returns { url, path }
    App->>DB: Calls addDoc('complaints', data) with geohash & serverTimestamp()
    App->>DB: Calls updateDoc('users', userId) to award +10 XP
    DB-->>App: Returns new complaint ID
    App-->>Citizen: Displays success toast and redirects to /complaint/[id]
```

---

### Workflow B: Admin Triage & Issue Resolution

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 👨‍💼 Municipal Admin
    participant Portal as 🖥️ Admin Action Portal (/admin/complaint/[id])
    participant API as ⚡ Next.js API Route (/api/upload)
    participant Cloud as ☁️ Cloudinary Storage
    participant DB as 📁 Firebase Firestore
    actor Citizen as 🧑‍💼 Original Reporter

    Admin->>Portal: Opens complaint detail page
    Portal->>DB: Subscribes to real-time complaint doc (onSnapshot)
    Admin->>Portal: Changes Status to "in_progress" & sets Priority to "Critical"
    Portal->>DB: Updates Firestore doc & writes to /activity sub-collection
    Admin->>Portal: Uploads "After Repair" Proof Image & clicks "Resolve Issue"
    Portal->>API: POST /api/upload (Resolution Image)
    API->>Cloud: Stores image in /resolutions folder
    Cloud-->>Portal: Returns resolution URL
    Portal->>DB: Updates status to "resolved", sets resolvedAt timestamp & resolutionImageURL
    Portal->>DB: Executes transaction to award +50 Resolution XP to Citizen
    DB-->>Citizen: Real-time listener updates Citizen Dashboard with +50 XP & "Resolved" status
```

---

## 5. Gamification & XP Engine

GenSathi motivates continuous civic participation through a transparent XP (Experience Points) and leveling system defined in `lib/gamification/xpEngine.ts`:

### XP Rewards Matrix
- **Submit Verified Complaint:** `+10 XP`
- **Give an Upvote:** `+2 XP` (encourages active validation)
- **Receive an Upvote on Your Complaint:** `+5 XP`
- **Complaint Accepted / Under Review:** `+15 XP`
- **Complaint Successfully Resolved by Admin:** `+50 XP`

### Level Progression
Users progress through civic tiers based on accumulated XP:
1. **Level 1 (0 XP):** *Civic Observer*
2. **Level 2 (50 XP):** *Active Resident*
3. **Level 3 (150 XP):** *Neighborhood Sentinel*
4. **Level 4 (300 XP):** *Community Guardian*
5. **Level 5 (500+ XP):** *Civic Champion*

---

## 6. Environment & Configuration Summary

For local development or deployment to Vercel, the following environment variables are required in `.env.local`:

```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id

# Cloudinary Configuration
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

---

## 7. Summary & Conclusion

GenSathi combines modern React 19 / Next.js 16 full-stack engineering with real-time Firebase capabilities, Cloudinary media optimization, Leaflet GIS mapping, and gamification logic. It provides citizens with an effortless way to demand accountability while offering municipal workers a streamlined, data-driven command platform.
