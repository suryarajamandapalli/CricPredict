# CricWave – Modular Fantasy Contest Platform (Developer Spec)

## 1. Overview
CricWave is a non-gambling fantasy contest platform with host-defined rules.

Core principles:
- Hosts define contest rules & scoring
- Players build teams within constraints
- Scoring is deterministic & rule-driven
- AI is used only for explanations (not decisions)
- No betting, wagering, or financial prediction

Architecture is modular and microservice-ready.

---

## 2. High-Level Architecture
Services communicate via APIs / events.

Modules:
1. Auth & Subscription
2. Contest & Rules Engine
3. Team & Participation
4. Scoring & Leaderboard
5. LLM + RAG Explanation Layer
6. Compliance & Ops

---

## 3. Module 1 – Auth & Subscription

### Responsibility
Identity, roles, and access control.

### Core Features
- User signup/login
- Roles: HOST, PLAYER
- Subscription validation
- Host-only permissions

### APIs
- POST /auth/login
- POST /auth/register
- GET /auth/me
- GET /subscription/status

### Backend
- JWT auth
- RBAC middleware

### Database
- users(id, role, email, password_hash)
- subscriptions(user_id, plan, status)

### AI Usage
- Explain access denial
- Explain subscription plans

---

## 4. Module 2 – Contest & Rules Engine

### Responsibility
Host-defined contest configuration.

### Core Features
- Contest CRUD
- JSON-based rule schema
- Rule immutability after start

### Rule Model (Example)
```json
{
  "team_size": 11,
  "roles": { "BAT": 5, "BOWL": 4, "AR": 2 },
  "scoring": {
    "run": 1,
    "wicket": 25,
    "catch": 8
  }
}
