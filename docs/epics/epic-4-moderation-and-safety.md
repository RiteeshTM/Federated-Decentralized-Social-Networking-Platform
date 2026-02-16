# EPIC 4: Moderation and Safety

## Goal
Provide basic moderation and safety capabilities while maintaining transparency, privacy, and instance-level governance. This epic combines content reporting and user protection mechanisms like blocking.

---

## Features

### US4.1: User Blocking
**User Story:**
As a user, I want to block people so that I can avoid harassment.

**Design:**
- **Block relationships:** Unidirectional links between users stored in a dedicated collection.
- **Visibility logic:** Blocked users' posts and profiles are hidden from the blocker, and vice versa.

**Implementation Status:**
- **Block API (Worked):** `POST /api/safety/block/:id` (Implemented)
- **Unblock API (Worked):** `DELETE /api/safety/block/:id` (Implemented)
- **Blocked List API (Worked):** `GET /api/safety/blocked` (Implemented)
- **Content Hiding (Worked):** Automatically filters feeds and profiles.

**Testing:**
- **Interaction blocked (Worked):** Verified that blocked users cannot send messages or see posts in the feed.

---

### US4.2: Content Reporting
**User Story:**
As a user, I want to report content so that harmful behavior is addressed.

**Design:**
- **Report system:** Users can flag posts for review by admins.
- **Status workflow:** Reports transition from 'pending' to 'resolved' or 'dismissed'.

**Implementation Status:**
- **Report submission API (Worked):** `POST /api/posts/:id/report` (Implemented)
- **Admin report management (Implemented):** `GET /api/admin/reports` and `POST /api/admin/reports/:id/resolve`

**Testing:**
- **Report recorded (Worked/Fixed):** Resolved 500 Internal Server Errors during report submission and added accessible dialog transitions.

---

### Additional Moderation Features
- **Manual moderation actions** (Implemented: Admin dashboard transitions)
- **Admin-controlled content removal** (Implemented)

---

## Design Decisions
- **Moderation is instance-local:** No global moderation authority.
- **User-Led Safety:** Blocking is a personal control tool.
- **Transparency:** Prioritized over automated black-box moderation.

---

## Phase 1 Scope
- User Blocking (Full implementation)
- Content Reporting (API and Admin flow)
- Admin post deletion

---

## Future Scope
- AI-assisted moderation
- Trust scoring
- Federated blocklists (shared between trusted instances)
