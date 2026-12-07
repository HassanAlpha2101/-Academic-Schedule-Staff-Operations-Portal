
## Academic Timetable & Staff Operations Portal

A real-time web and mobile scheduling platform built to streamline weekly class coordination, room allocation, and instructor reporting 
---

## Overview

Coordinating weekly speaking club cohorts across multiple instructors, rooms, and time slots often leads to double-bookings, missed schedule updates, and scattered post-lesson notes. This application centralizes the entire workflow into a single-page application (SPA) backed by **Firebase Firestore** for instant multi-device synchronization across desktop, Android, and iOS.

---

## Key Features

### 1. Role-Based Access & Authentication
* **Dedicated Login Gate:** Restricts access to authorized Manager and Instructor accounts with optional 30-day persistent device sessions (*"Remember me"*).
* **Academic Manager Role:** Full permissions to schedule, edit, or delete sessions, manage authorized manager and teacher accounts, set/reset staff passwords, and review lesson reports.
* **Instructor Role:** Read-only access to the Master Timetable alongside a personalized **Instructor Portal** displaying weekly teaching hours, busiest days, and assigned cohorts.
* **Self-Service Password Management:** Both managers and instructors can update their own account passwords directly inside the app with live cloud sync.

### 2. Master Timetable & Conflict Detection
* **Interactive 7-Day Matrix (12:00 PM – 9:00 PM):** Visualizes all active sessions with color-coded instructor badges and duration blocks.
* **Automated Overlap Prevention:** Runs an interval-overlap check across same-day sessions before saving—alerting managers immediately if an **instructor** or **room/Zoom link** is already booked.
* **Instant Staff Notifications:** Dispatches targeted schedule alerts to affected instructors whenever classes are newly assigned or modified.

### 3. Instructor Reporting & Audit Trail
* **Post-Class Lesson Reports:** Instructors submit session summaries and attendance notes directly from their assigned class cards, surfacing immediately on the Manager dashboard.
* **Schedule Issue Flags:** Teachers can flag time conflicts or request adjustments with one click.
* **Chronological Audit Log:** Tracks all schedule mutations (`CREATE`, `EDIT`, `DELETE`), password updates, lesson reports, and instructor requests with filterable views.

### 4. Cross-Platform Mobile Support
* **Android:** Compatible with Trusted Web Activity (TWA) / WebView `.apk` packaging.
* **iOS (iPhone & iPad):** Configured with Apple Home Screen Web App metadata (`apple-mobile-web-app-capable`) for full-screen native-style launching via Safari's **Add to Home Screen**.

---

## Tech Stack & Architecture

* **Frontend:** HTML5, Tailwind CSS, Modular ES6+ JavaScript (Single-File SPA in `index.html`)
* **Backend & Real-Time Sync:** Google Firebase Firestore (`v10.12.2` JS SDK with `onSnapshot` WebSocket listeners)
* **Offline Resilience:** Optimistic local-first caching via `localStorage`
* **Deployment:** Static `HTTPS` hosting via GitHub Pages / Netlify

### Firestore Data Schema
The database is organized into five root collections:
* `managers` — Authorized manager emails and credentials
* `teachers` — Instructor profiles, specialties, color tokens, and credentials
* `classes` — Weekly recurring sessions (`course`, `teacherId`, `day`, `startHour`, `duration`, `room`, `notes`)
* `logs` — Chronological audit trail and lesson reports
* `notifications` — Targeted schedule update alerts for instructors

 account (`manager@londonspeakingclub.com` / `london123`) and immediately update your password under **Staff & Passwords**.
