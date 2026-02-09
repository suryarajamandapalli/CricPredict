# CricWave – Modular Fantasy Contest Platform

## Project Overview

CricWave is a customizable fantasy contest platform where:
- Hosts create contests with their own scoring rules
- Players join contests and build teams
- The system calculates scores using host-defined logic
- AI explains rules, scoring, and access limitations
- No betting or gambling functionality exists

The system is designed as a modular, microservice-ready architecture.

---

# System Architecture

CricWave consists of 6 independent but connected modules:

1. User & Subscription Platform
2. Contest Creation & Rules Engine
3. Team Creation & Participation
4. Scoring & Leaderboard Engine
5. LLM, RAG & Knowledge System
6. Compliance & Deployment Infrastructure

---

# MODULE 1 – User & Subscription Platform

## Purpose
Manages user identity, roles, and access permissions.

## Functional Scope
- User signup/login (Host & Player)
- Subscription purchase (platform fee only)
- Role management (Host vs Player)
- Access control (Host-only contest creation)

## Frontend
- Login / Signup pages
- Subscription management UI
- Host dashboard entry

## Backend
- JWT-based authentication APIs
- Subscription validation middleware
- Role-based access control (RBAC)

## Database
- Users table
- Subscriptions table
- Roles & permissions schema

## AI Responsibilities
- Explain subscription plans
- Explain access denial errors

## RAG Sources
- Terms & Conditions
- Subscription policies
- Platform rules

## Deployment
- Auth microservice
- Secure secret management
- CI/CD pipeline

---

# MODULE 2 – Contest Creation & Custom Rules Engine

## Purpose
Allows Hosts to define custom fantasy contest rules.

## Functional Scope
- Create contest
- Define team size
- Define player roles
- Define scoring logic
- Lock rules after contest start

## Frontend
- Dynamic rule builder UI
- Rule validation preview

## Backend
- Contest CRUD APIs
- JSON rule schema validation
- Rule immutability enforcement

## Database
- Contests collection
- Rule definitions (JSON schema)

## AI Responsibilities
- Convert natural language to structured rules
- Explain rules in plain English

## RAG Sources
- Rule templates
- Past host rules
- Best-practice fantasy rules

## Deployment
- Rules engine microservice
- Versioned rule releases

---

# MODULE 3 – Team Creation & Player Participation

## Purpose
Enables players to join contests and build teams under defined constraints.

## Functional Scope
- Invite links / promo codes
- Join contest flow
- Team builder under rule constraints

## Frontend
- Join contest page
- Dynamic team builder UI
- Constraint validation feedback

## Backend
- Invite validation APIs
- Team submission APIs
- Constraint enforcement engine

## Database
- Teams collection
- Player selections
- Invite codes

## AI Responsibilities
- Explain why a team is invalid
- Suggest improvements (non-predictive)

## RAG Sources
- Contest rules
- Host instructions
- Platform FAQs

## Deployment
- Player-facing service
- Load-tested endpoints

---

# MODULE 4 – Scoring, Match Data & Leaderboard

## Purpose
Applies host-defined scoring rules to real match data.

## Functional Scope
- Match data ingestion
- Apply scoring rules
- Generate leaderboard

## Frontend
- Live leaderboard UI
- Match status updates

## Backend
- Scoring engine
- Points calculation service
- Leaderboard APIs

## Database
- Match stats
- Player performance data
- Points history

## AI Responsibilities
- Explain scoring breakdown
- Post-match ranking explanations

## RAG Sources
- Scoring rules
- Match formulas
- Historical scoring examples

## Deployment
- Scoring microservice
- Event-driven processing

---

# MODULE 5 – LLM, RAG & Knowledge System

## Purpose
AI explanation layer for the entire platform.

## Functional Scope
- Rule explanation
- Subscription explanation
- Error explanation
- Dispute explanation (no resolution)

## Frontend
- AI Chat Assistant UI
- Context-aware help widgets

## Backend
- LLM orchestration layer
- Prompt templates
- Safety guardrails

## Database
- Vector database (pgvector / Pinecone)
- Chat logs (optional)

## AI Responsibilities
- Natural language explanations
- Neutral dispute clarifications
- Rule interpretation

## RAG Sources
- Contest rules
- Terms & Conditions
- Host instructions
- Past contest data

## Guardrails
- No betting advice
- No financial predictions
- No rule overrides
- No outcome manipulation

## Deployment
- LLM microservice
- Vector DB service
- Cost monitoring

---

# MODULE 6 – Compliance, Disclaimers & Deployment

## Purpose
Ensures legal safety and production reliability.

## Functional Scope
- Liability disclaimers
- Payment warnings
- Monitoring and logging

## Frontend
- Mandatory disclaimer acceptance
- Warning modals

## Backend
- Audit logs
- Disclaimer enforcement APIs

## Database
- Acceptance logs
- Compliance records

## AI Responsibilities
- Explain disclaimers in simple language
- Clarify platform limitations

## RAG Sources
- Legal text
- Platform policies
- Compliance FAQs

## Deployment
- Full system deployment
- Monitoring & alerting
- Backup & recovery

---

# Cross-Module Principles

## Architecture Style
- Modular microservices
- Clear API boundaries
- Role-based access control
- JSON-driven rule systems

## AI Design Philosophy
- AI explains, never decides
- RAG-first approach
- Deterministic rule enforcement
- Human-readable explanations of machine logic

## Non-Goals
- No betting system
- No gambling mechanics
- No financial prediction engine
- No real-money wagering

---

# Technology Stack (Suggested)

## Frontend
- React / Next.js
- TailwindCSS
- WebSocket for live updates

## Backend
- Node.js / FastAPI
- PostgreSQL
- Redis (caching)
- JWT authentication

## AI Layer
- GPT / Open-source LLM
- Vector DB (pgvector / Pinecone)
- Prompt template management

## DevOps
- Docker
- CI/CD pipeline
- Monitoring (Prometheus / Grafana)

---

# Project Status

Version: 1.0  
Architecture: Modular  
AI Integration: Enabled  
Compliance Model: Explanation-only, Non-gambling  

---

# End of Document
