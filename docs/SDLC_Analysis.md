# SDLC & DevOps Fundamentals — Assignment Report

## Project: The "Smart-Attend" Mobile App

**Role:** Junior Project Manager  
**Prepared By:** Ankit  
**Date:** March 2026

---

## 1. Project Overview

Smart-Attend is a student attendance mobile application being built for a university startup. The app leverages **Geo-fencing** technology to automatically mark attendance when a student enters the classroom within a defined radius.

**The Pivot:** Midway through the development cycle, the Dean introduces a critical new requirement — **Biometric (Face ID) Verification** must be integrated to prevent "proxy" attendance (where one student marks attendance for another).

---

## 2. Task 1: The "Waterfall" Failure Analysis

The Waterfall model follows a strict sequential flow: **Requirements → Design → Implementation → Testing → Deployment → Maintenance**. Each phase must be fully completed before the next begins. Introducing the Face ID requirement halfway through development under this model would lead to a crisis for the following reasons:

### Reason 1: Rigidity — No Going Back to Requirements

In the Waterfall model, once a phase is completed and signed off, it is **frozen**. The requirements phase defines the entire scope of the project upfront, and the design and development phases are built to satisfy *only* those requirements.

When the Dean introduces the Biometric (Face ID) requirement during the development or testing phase:
- The requirements document is already locked and baselined.
- There is **no formal mechanism** to revisit and revise the requirements specification.
- The software architecture was designed without any provision for a biometric module — it only accounted for Geo-fencing.
- Adding Face ID would require revisiting the requirements phase, which in turn invalidates the system design, forcing a **cascading rework** through every subsequent phase.

> **Impact:** The team is stuck — they cannot modify the product without restarting the entire process from the beginning.

### Reason 2: Cost of Change — Expensive Mid-Course Corrections

One of the well-known drawbacks of Waterfall is that the **cost of change increases exponentially** as the project progresses through its phases. A change that costs ₹1 in the requirements phase may cost ₹100 or more in the testing/deployment phase.

Introducing Face ID integration mid-development means:
- **Re-designing the system architecture** to include a biometric authentication module, a camera interface, and a face-data storage/processing layer.
- **Re-coding significant portions** of the application — the login flow, attendance marking flow, and backend APIs must all be modified.
- **Re-writing test plans and test cases** to cover biometric scenarios, edge cases (poor lighting, multiple faces), and security testing.
- **Budget overruns** — additional hardware/software costs for face recognition SDKs (e.g., Apple's Face ID API, Google's ML Kit), cloud storage for biometric data, and compliance with data privacy regulations.
- **Timeline delays** — the original 6-month schedule is no longer feasible, and stakeholders receive no working product during this extended period.

> **Impact:** The project faces massive budget and timeline overruns, potentially jeopardizing the entire initiative.

### Reason 3: Delayed Testing — Integration Issues Discovered Too Late

In the Waterfall model, testing happens only **after the entire development phase is complete**. This means:
- The Geo-fencing module and any hastily added Face ID module would only be tested together at the **very end** of the 6-month cycle.
- **Integration issues** between Geo-fencing and Face ID (e.g., should Face ID trigger before or after geo-fence detection? What if the geo-fence confirms but Face ID fails?) are discovered only at the final testing stage.
- Critical bugs like **camera permission conflicts, battery drain from simultaneous GPS + camera usage, or race conditions** between the two systems surface when it is too late to make architectural changes.
- There is **no intermediate feedback loop** — neither the Dean, faculty, nor students can review or test any portion of the app until the very end.

> **Impact:** Integration defects discovered at the end of the cycle cause the project to miss its deadline entirely, with no fallback plan.

### Summary Table — Waterfall Failure Points

| Factor | How It Causes Failure |
|---|---|
| **Rigidity** | Cannot revisit locked requirement phases; cascading rework across all phases |
| **Cost of Change** | Exponentially expensive to modify architecture, code, and tests mid-project |
| **Delayed Testing** | Integration bugs between Geo-fencing and Face ID found only at the end |

---

## 3. Task 2: The "Agile" Pivot — The Scrum Framework

To handle the Dean's new requirement gracefully, the team **pivots to the Scrum Framework**. Scrum is an iterative, incremental Agile methodology that embraces change and delivers working software in short cycles called **Sprints**.

### Key Scrum Roles

| Role | Person | Responsibility |
|---|---|---|
| **Product Owner** | The Dean / Faculty Advisor | Defines priorities, accepts/rejects deliverables |
| **Scrum Master** | Junior Project Manager (You) | Facilitates Scrum ceremonies, removes blockers |
| **Development Team** | 4–6 Developers + 1 QA + 1 UI Designer | Self-organizing team that builds the product |

### Product Backlog (Prioritized)

The Product Backlog is the single source of truth for all work, ordered by priority:

| # | Feature | Priority | Sprint |
|---|---|---|---|
| 1 | Student Login via University ID | High | Sprint 1 |
| 2 | Basic UI (Dashboard, Attendance View) | High | Sprint 1 |
| 3 | Geo-fencing Logic (10m radius detection) | High | Sprint 1 |
| 4 | Attendance Notification System | Medium | Sprint 1 |
| 5 | Manual Override for Admin | Low | Sprint 1 |
| 6 | **Biometric (Face ID) Verification** | **High** | **Sprint 2** |
| 7 | Reporting Dashboard for Teachers | High | Sprint 2 |
| 8 | Dashboard Refinements (based on Sprint 1 feedback) | Medium | Sprint 2 |
| 9 | Face ID Edge Case Handling (low light, glasses, etc.) | Medium | Sprint 2 |

---

### Sprint 1 — MVP (Minimum Viable Product)

**Duration:** 2 Weeks (Day 1 – Day 14)  
**Goal:** Deliver a functional app with login, basic UI, and core Geo-fencing attendance marking.

#### Sprint 1 Ceremonies

| Ceremony | When | Duration | Purpose |
|---|---|---|---|
| **Sprint Planning** | Day 1 | 2 hours | Select user stories from backlog, estimate effort |
| **Daily Standup** | Every day | 15 min | Quick sync — what I did, what I'll do, blockers |
| **Sprint Review** | Day 14 | 1 hour | Demo the MVP to the Dean and faculty |
| **Sprint Retrospective** | Day 14 | 1 hour | What went well, what to improve, action items |

#### Sprint 1 Deliverables

1. **Login System** — Students log in with their University ID and password.
2. **Basic Dashboard** — Students see their attendance status; teachers see a real-time student list.
3. **Geo-fencing Engine** — The app detects when a student enters within 10 meters of the classroom and marks attendance.
4. **Push Notification** — A confirmation notification is sent when attendance is marked.
5. **Admin Override** — An admin panel allows manual attendance correction.

#### Sprint 1 Review Outcome

At the Sprint Review, the Dean and faculty **test the working MVP**. They provide feedback:
- *"The geo-fencing works great, but we need Face ID to prevent proxy attendance."*
- *"The dashboard could show more detailed reports."*

This feedback is formally captured and added to the Product Backlog for Sprint 2 — **no crisis, just planned iteration**.

---

### Sprint 2 — The Update (Biometric Integration)

**Duration:** 2 Weeks (Day 15 – Day 28)  
**Goal:** Integrate Face ID verification and enhance the reporting dashboard based on Sprint 1 feedback.

#### Sprint 2 Ceremonies

| Ceremony | When | Duration | Purpose |
|---|---|---|---|
| **Sprint Planning** | Day 15 | 2 hours | Plan Face ID integration and dashboard enhancements |
| **Daily Standup** | Every day | 15 min | Track progress on biometric integration |
| **Sprint Review** | Day 28 | 1 hour | Demo complete app with Face ID to stakeholders |
| **Sprint Retrospective** | Day 28 | 1 hour | Final retrospective — project wrap-up learnings |

#### Sprint 2 Deliverables

1. **Face ID Integration** — After geo-fence detection, students must verify identity via facial recognition before attendance is confirmed.
2. **Anti-Spoofing Measures** — Liveness detection to prevent photo-based spoofing.
3. **Enhanced Reporting Dashboard** — Teachers can view attendance trends, export reports, and see class-wise analytics.
4. **Edge Case Handling** — Graceful fallback for poor lighting, accessories (glasses/masks), and device compatibility issues.
5. **UI Refinements** — Based on feedback from Sprint 1 review.

---

### Why Agile/Scrum Succeeds Where Waterfall Fails

| Challenge | Waterfall Response | Scrum Response |
|---|---|---|
| New requirement mid-project | Crisis — cannot go back | Just add to the backlog and prioritize |
| Cost of change | Exponential — rework everything | Minimal — only plan for the next Sprint |
| Testing feedback | Only at the very end | Every 2 weeks at Sprint Review |
| Stakeholder involvement | Only at kickoff and delivery | Continuous — every Sprint Review |
| Working software | After 6 months | After every 2-week Sprint |

---

## 4. Conclusion

The Waterfall model's rigid, sequential structure makes it fundamentally unsuitable for projects where requirements are likely to evolve — as is the case with the Smart-Attend app. By pivoting to **Scrum**, the team can:

- Absorb new requirements (like Face ID) without project disruption.
- Deliver a working MVP within 2 weeks for early feedback.
- Continuously improve through iterative sprints and retrospectives.
- Maintain stakeholder confidence with visible, incremental progress.

This assignment demonstrates that in dynamic, real-world projects, **Agile methodologies are not just preferred — they are essential**.

---

*Submitted as part of SDLC & DevOps Fundamentals coursework.*
