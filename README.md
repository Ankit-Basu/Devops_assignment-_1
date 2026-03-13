# SDLC-Assignment-Ankit

## 📱 Project: Smart-Attend — Student Attendance App

Smart-Attend is a mobile application designed for universities to automate student attendance using **Geo-fencing** and **Biometric (Face ID) Verification**. This repository contains the SDLC analysis and Sprint planning documents created as part of the **SDLC & DevOps Fundamentals** course.

> **📅 Submission Deadline:** 14-03-2026

---

## 📂 Repository Structure

```
SDLC-Assignment-Ankit/
├── .gitignore                              # Git ignore rules
├── README.md                               # Project overview & CI/CD explanation
└── docs/
    ├── SDLC_Analysis.md                    # Task 1 & 2 — Waterfall Analysis + Agile Pivot
    └── Sprint_Backlogs/
        ├── Sprint1_Backlog.csv             # Task 3 — Sprint 1 Backlog (MVP)
        └── Sprint2_Backlog.csv             # Sprint 2 Backlog (Biometric Update)
```

---

## 📋 Assignment Overview

| Task | Description | File |
|------|-------------|------|
| **Task 1** | Waterfall Failure Analysis — Why the traditional model fails when a new Biometric requirement is introduced mid-project | `docs/SDLC_Analysis.md` |
| **Task 2** | Agile Pivot — Restructuring the project using the Scrum Framework with two 2-week Sprints | `docs/SDLC_Analysis.md` |
| **Task 3** | Sprint Backlogs — Detailed backlogs with user stories, priorities, and effort estimates | `docs/Sprint_Backlogs/` |

---

## 🔄 Why CI/CD for Smart-Attend?

### What is CI/CD?

**CI/CD** stands for **Continuous Integration / Continuous Deployment** — a DevOps practice that automates the process of building, testing, and deploying software. It ensures that every code change is automatically validated and delivered to end-users with minimal manual intervention.

- **Continuous Integration (CI):** Developers frequently merge their code changes into a shared branch. Each merge triggers an automated pipeline that builds the application and runs tests to catch bugs early.
- **Continuous Deployment (CD):** Once CI passes, the new version of the app is automatically deployed to a staging or production environment, making it available to users without manual release steps.

### Why CI/CD is Essential for Smart-Attend

In the Scrum framework, the Smart-Attend app is developed in **short 2-week Sprints**, with each Sprint producing a potentially shippable product increment. CI/CD is the backbone that makes this rapid iteration possible:

#### 1. 🚀 Rapid Sprint Delivery
After each Sprint (e.g., Sprint 1 delivers the MVP with Geo-fencing, Sprint 2 adds Face ID), the updated app needs to reach students and faculty **immediately**. CI/CD automates this:
- A developer pushes code → CI pipeline runs automated tests → CD pipeline deploys the update to the app store or university server → Students receive the update automatically.
- Without CI/CD, the team would need to manually build, test, and deploy after every Sprint — a slow, error-prone process.

#### 2. 🧪 Automated Testing Catches Bugs Early
CI/CD pipelines run automated tests on every code commit, ensuring:
- The **Geo-fencing module** doesn't break when the **Face ID module** is added in Sprint 2.
- Login flows, attendance marking, and notification systems continue to work after every change.
- Integration tests verify that all modules (GPS, Camera, Backend APIs) work together seamlessly.

This directly solves the **"Delayed Testing"** problem identified in the Waterfall failure analysis.

#### 3. 🔁 Continuous Feedback Loop
CI/CD aligns perfectly with Scrum's iterative nature:
- After Sprint 1, the MVP is deployed automatically, and the Dean and faculty can test it in real-time.
- Their feedback (e.g., "Add Face ID") is incorporated into Sprint 2, and the updated app is deployed again via the CI/CD pipeline.
- This creates a **tight feedback loop** — build → test → deploy → get feedback → improve → repeat.

#### 4. 🛡️ Reduced Risk of "Big Bang" Releases
Instead of waiting 6 months (as in Waterfall) to release the entire app at once:
- CI/CD enables **incremental releases** — Sprint 1 delivers a working app with Geo-fencing; Sprint 2 adds Face ID on top of it.
- Students get value early and continuously, rather than waiting for a final monolithic release.
- If a critical bug is found (e.g., Face ID fails on certain devices), a hotfix can be pushed through the CI/CD pipeline within hours, not weeks.

#### 5. 📱 Seamless Updates for Students
With CI/CD configured:
- **Mobile App:** Updates are pushed to app stores (Google Play / Apple App Store) automatically after passing all tests. Students receive update notifications on their devices. For university-managed deployments, MDM (Mobile Device Management) can push updates silently.
- **Backend Services:** API servers and databases are updated via the CD pipeline with zero-downtime deployments, ensuring the app never goes offline during updates.

### Example CI/CD Pipeline for Smart-Attend

```
Developer pushes code to GitHub
         │
         ▼
┌─────────────────────────┐
│   CI: Build & Test      │
│  • Compile the app      │
│  • Run unit tests       │
│  • Run integration tests│
│  • Code quality checks  │
└────────┬────────────────┘
         │ All tests pass ✅
         ▼
┌─────────────────────────┐
│   CD: Deploy            │
│  • Build APK/IPA        │
│  • Deploy to staging    │
│  • Smoke tests          │
│  • Deploy to production │
└────────┬────────────────┘
         │
         ▼
  📱 Students receive the
     updated app automatically
```

### Tools Commonly Used

| Category | Tools |
|----------|-------|
| **Version Control** | GitHub |
| **CI/CD Platform** | GitHub Actions, Jenkins, GitLab CI |
| **Testing** | JUnit, Espresso (Android), XCTest (iOS) |
| **Deployment** | Fastlane (Mobile), Docker + Kubernetes (Backend) |
| **Monitoring** | Firebase Crashlytics, Sentry |

---

## ✅ Submission Checklist

- [x] GitHub Repository named `SDLC-Assignment-Ankit`
- [x] Waterfall Failure Analysis (Task 1) — `docs/SDLC_Analysis.md`
- [x] Agile Pivot with Scrum Framework (Task 2) — `docs/SDLC_Analysis.md`
- [x] Sprint 1 Backlog (Task 3) — `docs/Sprint_Backlogs/Sprint1_Backlog.csv`
- [x] Sprint 2 Backlog (Bonus) — `docs/Sprint_Backlogs/Sprint2_Backlog.csv`
- [x] README with CI/CD explanation — this file
- [x] Deadline: 14-03-2026

---

## 🏁 Conclusion

CI/CD transforms the way Sprint updates are delivered in the Smart-Attend project. Instead of manual, error-prone deployments, CI/CD ensures that every Sprint increment is **automatically built, tested, and deployed** to students — enabling the rapid, iterative development cycle that Scrum demands. Combined with Agile practices, CI/CD ensures that the Smart-Attend app evolves continuously, adapting to new requirements (like Face ID) without disrupting the development flow.

---

## 👤 Author

**Name:** Ankit  
**Course:** SDLC & DevOps Fundamentals  
**Submission Date:** 14 March 2026
