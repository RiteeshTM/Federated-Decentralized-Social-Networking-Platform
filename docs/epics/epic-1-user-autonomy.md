# EPIC 1: User Autonomy & Decentralized Accounts

## Goal
Enable users to create, manage, and control their accounts within a single
server instance while preserving privacy and security.

---

## User Stories
- **US1.1: User registration** (Implemented)
- **US1.2 / US1.8: Secure login and logout** (Worked/Fixed: Added 2FA & Multi-account switching)
- **US1.4: Profile viewing** (Implemented)
- **US1.3: Profile editing** (Implemented)
- **US1.5: Account deactivation** (Implemented)
- **US1.6: Password management** (Worked: Added Forgot/Reset Password flow)
- **US1.7: Activity tracking** (Implemented)

---

## Design Decisions
- User accounts are local to each instance
- Authentication uses JWT-based stateless tokens
- Passwords are securely hashed before storage

---

## Phase 1 Scope
- Signup API
- Login API
- Profile fetch and update
- Logout

---

## Out of Scope
- Cross-instance account migration
- Global identity resolution
