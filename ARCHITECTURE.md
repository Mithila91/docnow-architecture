# DocNow — UAE Digital Healthcare Platform: Full System Architecture

> Version 1.0 — Based on existing mock-up analysis  
> Stack: TypeScript · Next.js (frontend) · Node.js (backend) · PostgreSQL · Redis · AWS

---

## Table of Contents

1. [High-Level System Overview](#1-high-level-system-overview)
2. [Clean Architecture Layers](#2-clean-architecture-layers)
3. [Frontend Architecture (Next.js)](#3-frontend-architecture-nextjs)
4. [Backend Architecture (Node.js / API Layer)](#4-backend-architecture-nodejs--api-layer)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Data Storage Strategy](#6-data-storage-strategy)
7. [File & Media Storage (Buckets)](#7-file--media-storage-buckets)
8. [Video Consultation Infrastructure](#8-video-consultation-infrastructure)
9. [Payments (UAE-specific)](#9-payments-uae-specific)
10. [Notifications & Real-time](#10-notifications--real-time)
11. [UAE Regulatory Compliance](#11-uae-regulatory-compliance)
12. [Third-Party Integrations](#12-third-party-integrations)
13. [Containerization & Infrastructure](#13-containerization--infrastructure)
14. [CI/CD Pipeline](#14-cicd-pipeline)
15. [Security Architecture](#15-security-architecture)
16. [Observability & Logging](#16-observability--logging)
17. [Mobile Strategy](#17-mobile-strategy)
18. [Database Schema (Extended)](#18-database-schema-extended)
19. [API Design Conventions](#19-api-design-conventions)
20. [Migration Path from Mock-up](#20-migration-path-from-mock-up)

---

## 1. High-Level System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                  │
│         Next.js Web App  (desktop browser · mobile browser · PWA)   │
│                    (patients, doctors, admins)                        │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  HTTPS / WSS
┌───────────────────────────▼─────────────────────────────────────────┐
│                     EDGE / CDN LAYER                                 │
│  Cloudflare (WAF · DDoS · TLS termination · Turnstile CAPTCHA)      │
│  Cloudflare R2 (static assets) · Cloudflare Images (CDN)            │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────────┐
│                     API GATEWAY LAYER                                │
│  Kong / AWS API Gateway  (rate-limiting, JWT validation, routing)    │
└──┬──────────────┬────────────────┬──────────────────────────────────┘
   │              │                │
┌──▼───────┐ ┌───▼──────┐ ┌──────▼──────────┐
│ Auth     │ │ Core API  │ │ Realtime / WS   │
│ Service  │ │ (Node.js) │ │ Redis Pub/Sub   │
│          │ │           │ │ + WS Service    │
└──┬───────┘ └───┬───────┘ └──────┬──────────┘
   │             │                │
┌──▼─────────────▼────────────────▼──────────────────────────────────┐
│                      SERVICE LAYER (Node.js microservices)          │
│  consultation-svc · scheduling-svc · payment-svc · notification-svc │
│  medical-records-svc · doctor-svc · admin-svc · media-svc           │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                       DATA LAYER                                     │
│  PostgreSQL (primary) · Redis (cache/sessions/queues)               │
│  S3-compatible object store (images, documents, recordings)         │
│  Elasticsearch (medical search, audit logs)                          │
└─────────────────────────────────────────────────────────────────────┘
```

**Core principle:** Every service is stateless. State lives in PostgreSQL, Redis, or object storage. Services communicate via REST internally (or message queue for async work). The frontend never talks directly to the database.

---

## 2. Clean Architecture Layers

Each backend service follows the same layered structure — dependency rule: outer layers depend inward, never the reverse.

```
src/
├── domain/              # Pure business logic — zero framework deps
│   ├── entities/        # Consultation, Patient, Doctor, Prescription ...
│   ├── value-objects/   # EmiratesId, LicenseNumber, Money(AED), ...
│   ├── repositories/    # Interfaces only (IConsultationRepository, ...)
│   └── use-cases/       # BookConsultation, ClaimConsultation, ...
│
├── application/         # Orchestration / DTOs / ports
│   ├── commands/        # CreateConsultationCommand, ...
│   ├── queries/         # GetPatientJournalQuery, ...
│   ├── dtos/            # Request/Response shapes (Zod-validated)
│   └── services/        # Application services (call domain use-cases)
│
├── infrastructure/      # Framework-specific implementations
│   ├── db/              # Drizzle ORM implementations of repositories
│   ├── storage/         # S3/R2 implementation of IMediaRepository
│   ├── queue/           # BullMQ / Redis queue adapters
│   ├── email/           # Resend adapter
│   ├── video/           # Daily.co adapter
│   └── payment/         # Stripe / Telr adapter
│
└── presentation/        # HTTP controllers (Express / Hono)
    ├── routes/
    ├── middleware/
    └── validators/
```

**On the frontend**, the same logic applies:

```
src/
├── domain/              # Shared types, value objects (synced with backend via shared pkg)
├── features/            # Feature folders (booking/, consultation/, profile/, ...)
│   └── booking/
│       ├── components/  # Booking-specific UI
│       ├── hooks/       # useBooking, useBookingDraft
│       ├── api/         # API calls scoped to this feature
│       └── schema.ts    # Zod schemas (re-exported from shared)
├── shared/              # Layout, design system, global hooks
└── lib/                 # Pure utilities (no React deps)
```

---

## 3. Frontend Architecture (Next.js)

### Why migrate from Vite/React → Next.js

| Concern | Current (Vite SPA) | Next.js |
|---|---|---|
| SEO (doctor profiles, marketing) | None | SSG / ISR |
| Auth cookies (httpOnly) | Impossible | Supported via middleware |
| Edge middleware (locale, auth guard) | Workaround | Built-in |
| API routes (BFF pattern) | Separate domain | Co-located |
| Image optimisation | Manual | next/image |
| App Router + RSC | N/A | Native |

### App Router structure

```
app/
├── (marketing)/           # Statically generated public pages
│   ├── page.tsx           # Home / landing
│   ├── privacy/
│   └── terms/
│
├── (auth)/
│   ├── login/
│   ├── register/
│   └── reset-password/
│
├── (patient)/             # Patient-specific routes (middleware-protected)
│   ├── book/
│   │   ├── reason/
│   │   ├── details/
│   │   └── payment/
│   ├── waiting-room/
│   └── my-visits/
│
├── (doctor)/              # Doctor-specific routes
│   ├── dashboard/
│   └── call/[consultationId]/
│
├── (admin)/               # Admin routes
│   └── dashboard/
│
└── api/                   # BFF / Next.js API routes
    ├── auth/[...nextauth]/
    ├── consultations/
    ├── upload/
    └── webhooks/
        ├── payment/
        └── daily/
```

### State management

| Concern | Library | Notes |
|---|---|---|
| Server state | TanStack Query v5 | Cache, refetch, optimistic |
| Auth state | next-auth v5 session | Shared server + client |
| Local form state | React Hook Form + Zod | Never persisted to localStorage |
| Global UI state | Zustand (minimal) | Modals, drawers only |
| Realtime | Redis Pub/Sub → WebSocket service | Queue updates, call status |

---

## 4. Backend Architecture (Node.js / API Layer)

### Service decomposition

Each service is a separate Node.js process (deployed as its own container). They share a monorepo (`packages/`) for domain types, Zod schemas, and utility functions.

```
services/
├── auth-service/          # JWT issuance, refresh, MFA, OAuth
├── consultation-service/  # Booking, claiming, completing consultations
├── scheduling-service/    # Appointment slots, reminders, calendar sync
├── doctor-service/        # Profiles, verification, availability
├── medical-records-svc/   # Journals, prescriptions, visit summaries
├── payment-service/       # Checkout, refunds, invoicing
├── notification-service/  # Email, SMS, Web Push notifications
├── realtime-service/      # WebSocket server — subscribes to Redis Pub/Sub, pushes to browsers
├── media-service/         # Upload signing, CDN delivery, virus scanning
└── admin-service/         # Role management, analytics, audit log queries

packages/
├── shared-types/          # Domain entities, DTOs, enums
├── shared-zod/            # Zod schemas used by both frontend and backend
└── shared-utils/          # Date helpers, AED formatting, etc.
```

### Internal communication

- **Synchronous:** REST over internal Docker network (not exposed externally)  
- **Asynchronous:** BullMQ on Redis for tasks where eventual consistency is acceptable:
  - Sending emails after consultation completes
  - Generating PDF visit summaries
  - Running virus scans on uploaded files
  - Syncing to insurance provider APIs

### API framework

**Hono** (or Fastify) — TypeScript-first, edge-compatible, faster than Express, natural fit for a clean Node.js microservice stack.

---

## 5. Authentication & Authorization

### Identity providers

```
Patient          → Email/password  +  UAE Pass OAuth (national ID)
Doctor           → Email/password  +  DHA/MOH license verification
Admin            → Email/password  +  Hardware MFA (TOTP via Authenticator app)
```

### Token strategy

```
┌──────────────┐    POST /auth/login     ┌───────────────┐
│   Client     │ ──────────────────────► │  Auth Service  │
│              │ ◄────────────────────── │               │
│              │   httpOnly cookie:      │  Issues:       │
│              │   - access_token (15m)  │  - access JWT  │
│              │   - refresh_token (7d)  │  - refresh JWT │
└──────────────┘                         └───────────────┘
```

- **Access token:** Short-lived JWT (15 minutes), stored in httpOnly cookie (not localStorage — prevents XSS theft)
- **Refresh token:** Rotated on every use, stored httpOnly, hashed in DB for revocation
- **Session table:** `auth_sessions` row per device — allows "log out all devices"

### Role-based access control (RBAC)

```typescript
// packages/shared-types/src/roles.ts
export type AppRole = "patient" | "doctor" | "admin" | "super_admin";

export const permissions = {
  "consultation:create":    ["patient"],
  "consultation:claim":     ["doctor"],
  "consultation:complete":  ["doctor"],
  "journal:read":           ["patient", "doctor", "admin"],
  "journal:write":          ["doctor"],
  "prescription:write":     ["doctor"],
  "user:manage_roles":      ["admin", "super_admin"],
  "doctor:approve":         ["admin", "super_admin"],
  "audit_log:read":         ["admin", "super_admin"],
} as const;
```

Row-level security (RLS) is enforced at the **database layer** as a secondary defence — even if the API layer is bypassed, data is protected.

### UAE Pass integration

UAE Pass is the national digital identity of the UAE (similar to BankID in Sweden). Integration requires:

1. Register as a service provider at uaepass.ae
2. Implement OIDC flow: `openid profile email phone national_id`
3. Receive `idn` (Emirates ID number) in the token claims
4. Auto-populate patient registration with verified data
5. Use as a trust signal for high-confidence identity (bypasses Emirates ID self-entry)

### Multi-factor authentication

- **Patients:** Optional TOTP or SMS OTP
- **Doctors:** Required TOTP after license verification
- **Admins:** Required hardware/TOTP + IP allowlist

---

## 6. Data Storage Strategy

### Primary database: PostgreSQL

Hosted on **AWS RDS Multi-AZ** (UAE region: `me-south-1` Bahrain, closest to UAE). Managed by AWS — automated backups, point-in-time recovery, automatic failover.

**UAE-specific note:** UAE Personal Data Protection Law (PDPL, Federal Decree No. 45 of 2021) requires that health data of UAE residents be stored within the UAE or in countries with equivalent protection. Use **AWS me-south-1 (Bahrain)** or evaluate **Azure UAE North (Abu Dhabi)** for full in-country residency.

### Caching layer: Redis (Upstash or AWS ElastiCache)

| Use case | TTL |
|---|---|
| User session validation | 15 min |
| Doctor availability list | 30 sec |
| Queue position | 5 sec |
| Rate limiting counters | 1 min rolling |
| Idempotency keys (payments) | 24 hours |
| Email deduplication keys | 24 hours |

### Search: Elasticsearch / OpenSearch

- Full-text search over doctor profiles, specialisations, locations
- Audit log querying (time-range, actor, table)
- Consultation history search for admins

### Message queue: Redis + BullMQ

All async background jobs run through BullMQ queues:

```
queues/
├── email          # Consultation ready, reminders, prescriptions
├── sms            # OTP, appointment confirmations
├── push           # In-app push notifications
├── pdf-gen        # Visit summary PDF generation
├── virus-scan     # File upload scanning (ClamAV)
├── insurance-sync # Insurance eligibility checks
└── audit          # Write audit log entries asynchronously
```

---

## 7. File & Media Storage (Buckets)

All file storage uses **S3-compatible object storage**. Recommended: **AWS S3** in `me-south-1` for UAE data residency or **Cloudflare R2** (no egress fees, global CDN).

### Bucket structure

```
docnow-private/                        # Private bucket — no public access
├── patient-uploads/
│   └── {patient_id}/
│       └── {consultation_id}/
│           ├── symptom-image-1.jpg    # Images sent during consultation
│           └── document.pdf
│
├── prescriptions/
│   └── {consultation_id}/
│       └── prescription.pdf           # Generated PDFs (signed by doctor)
│
├── visit-summaries/
│   └── {consultation_id}/
│       └── summary.pdf
│
├── doctor-documents/
│   └── {doctor_id}/
│       ├── license-certificate.pdf    # Uploaded during registration
│       └── id-document.jpg
│
└── consultation-recordings/           # Optional — requires explicit consent
    └── {consultation_id}/
        └── recording.mp4

docnow-public/                         # Public bucket (CDN-served)
└── avatars/
    └── {user_id}/
        └── avatar.webp                # Optimised on upload
```

### Upload flow (security-critical)

**Never upload directly to the bucket from the browser with long-lived credentials.**

```
Client → POST /api/upload/sign         (get pre-signed URL, max 5MB, 10min expiry)
       → Backend validates: file type allowlist, user owns the consultation
       → Returns: { uploadUrl, fields, fileKey }
Client → PUT {uploadUrl}               (direct to S3, no backend proxy)
Client → POST /api/upload/confirm      (notify backend, trigger virus scan)
Backend → Enqueue virus-scan job
       → On clean: mark file as "available" in DB
       → On infected: delete from bucket, notify user
```

### File type allowlist

```typescript
const ALLOWED_PATIENT_UPLOAD_TYPES = [
  "image/jpeg", "image/png", "image/webp", "image/heic",
  "application/pdf",
];
const MAX_FILE_SIZE_BYTES = 10 * 1024 * 1024; // 10 MB
```

### Image optimisation

Patient-uploaded images are processed through **Sharp** (Node.js) on the media-service:
- Stripped EXIF (removes GPS location data — privacy)
- Resized to max 2048px
- Converted to JPEG/WebP
- Stored with a content hash key (deduplication)

---

## 8. Video Consultation Infrastructure

### Current: Daily.co → Recommended evolution

Daily.co is a solid choice. Stick with it initially but architect with an adapter pattern so the provider can be swapped.

```typescript
// services/consultation-service/src/infrastructure/video/IVideoProvider.ts
interface IVideoProvider {
  createRoom(consultationId: string): Promise<VideoRoom>;
  createToken(roomName: string, identity: VideoIdentity): Promise<string>;
  endRoom(roomName: string): Promise<void>;
  getRoomStatus(roomName: string): Promise<VideoRoomStatus>;
}

// Two implementations:
class DailyVideoProvider implements IVideoProvider { ... }
class LivekitVideoProvider implements IVideoProvider { ... }   // future option
```

### Session management

```
POST /api/consultations/:id/call/join
  → Validates: consultation status is "in_progress"
  → Validates: caller is the assigned patient OR the assigned doctor
  → Calls video provider adapter: createToken(roomName, { identity, role })
  → Returns: { token, roomUrl }
  → Logs: call_sessions row (participant, joined_at)
```

### Recording (opt-in, requires DHA compliance review)

If recordings are enabled in the future:
- Stored in `docnow-private/consultation-recordings/`
- Encrypted at rest (AES-256)
- Accessible only by: the patient, the doctor, and admin with audit log
- Auto-deleted after retention period (define with legal team, UAE PDPL)
- Explicit in-app consent screen required before call starts

### Video quality & fallback

- Primary: WebRTC peer-to-peer (Daily.co handles this)
- Fallback: TURN relay when direct P2P fails (Daily.co includes TURN)
- Minimum bandwidth: 500 kbps up/down — show warning to users below threshold
- UAE telecom note: Du and Etisalat throttle/block some WebRTC — test on both ISPs; Daily.co's TURN servers help

---

## 9. Payments (UAE-specific)

### Recommended payment gateway: Telr + Stripe

| Gateway | Why |
|---|---|
| **Telr** | UAE-based, supports AED natively, card network acquirer in UAE, used by most UAE health platforms, supports instalment (Tabby/Tamara integration) |
| **Stripe** | International cards, Apple Pay / Google Pay, strong fraud tooling, good TypeScript SDK |

Implement both via an adapter and route by card type/currency.

### Payment flow

```
1. Patient reaches payment step
2. POST /api/payments/checkout
     → Creates consultation in "payment_pending" status
     → Creates PaymentIntent via Telr/Stripe
     → Returns { checkoutUrl OR clientSecret }
3. Patient completes payment in hosted page or in-app card form
4. Webhook: POST /api/webhooks/payment
     → Validates signature (HMAC)
     → Updates consultation.payment_status = "paid"
     → Enqueues notification: patient + doctor notified
     → Consultation enters the booking queue
5. If payment fails → consultation stays "payment_pending", patient can retry
6. If consultation cancelled before doctor joins → automatic refund
```

### Tabby / Tamara (Buy Now, Pay Later — popular in UAE)

```typescript
// Offer BNPL for consultations > AED 100
// Tabby: 4 interest-free instalments
// Tamara: 3 interest-free instalments
// Both require merchant onboarding with UAE Trade License
```

### VAT (Value Added Tax)

UAE VAT is 5%. Healthcare services are **exempt** from VAT under UAE Federal Law No. 8 of 2017, Article 45. However, "general consultation" vs "medical service" classification matters — verify with a UAE tax consultant. The system should still generate VAT-compliant invoices with the exemption reason noted.

### Invoice generation

Every paid consultation generates a PDF invoice:
- In both English and Arabic
- DHA/MOH facility registration number
- Doctor license number
- Patient Emirates ID (or passport)
- VAT registration number + exemption reason
- Stored in `docnow-private/invoices/`
- Emailed to patient

---

## 10. Notifications & Real-time

### Real-time channels

Realtime is handled by a dedicated **realtime-service** (Node.js, `ws` library). Services publish events to Redis Pub/Sub channels; the realtime-service subscribes and forwards to connected browser clients over WebSocket.

```
Channel                  | Redis key pattern              | Use case
─────────────────────────|────────────────────────────────|──────────────────────
Queue position updates   | rt:consultation:{id}           | Patient waiting room
Doctor receives booking  | rt:doctor:{doctorId}:queue     | Doctor dashboard
Call status changes      | rt:consultation:{id}:call      | Both call participants
Admin alerts             | rt:admin:doctor_applications   | New doctor applications
```

Any service pushes an event:
```typescript
// Inside consultation-service, after a claim:
await redis.publish(`rt:consultation:${id}`, JSON.stringify({
  event: "consultation.claimed",
  doctor: { name, avatarUrl },
}));
```

The realtime-service receives it and pushes to any browser holding that WebSocket channel.

### Push notifications

The app is a PWA — Web Push API covers all platforms when the user has installed the app to their home screen.

| Platform | Service | Condition |
|---|---|---|
| Desktop browser | Web Push API | Always works |
| Android browser | Web Push API | Always works |
| iOS Safari | Web Push API | Requires PWA installed to home screen (iOS 16.4+) |

Managed by **notification-service** using the Web Push protocol (VAPID keys). Falls back to SMS (Unifonic) for the critical "doctor is ready" event — SMS works regardless of install state.

### SMS notifications (UAE)

UAE users expect SMS confirmations. Use:
- **Twilio** (global, reliable, AED pricing)
- **Unifonic** (UAE-based, Arabic support, used by UAE government services)

SMS events:
- Booking confirmation (with consultation ID)
- Doctor joined — patient SMS
- Reminder 15 min before scheduled appointment
- Prescription ready
- Password reset OTP

### Email

Continue with **Resend** (already integrated). Add:
- Transactional templates in both EN + AR
- Prescription PDF attachment
- Invoice PDF attachment
- Appointment reminder (1 day + 1 hour before)

---

## 11. UAE Regulatory Compliance

This is the most critical differentiator. Non-compliance blocks market access.

### DHA (Dubai Health Authority) — if operating in Dubai

- **Mandatory:** Register as a telemedicine service provider with DHA
- **Required:** Every practicing doctor must have a valid DHA license (or MOH license with DHA recognition)
- **System integration:** DHA has a Practitioner Registry API — integrate to auto-verify license numbers
- **Prescription rules:** E-prescriptions must route through the UAE Medication Management System (MMS) — DHA requirement

### MOH (Ministry of Health) — federal / other emirates

- MOH Federal License required for platforms operating across all emirates
- Telemedicine guidelines: Cabinet Resolution No. 11 of 2023
- Video consultations must include identity verification of patient
- Consultation must be real-time (no asynchronous text-only diagnosis)

### HAAD / DoH (Abu Dhabi)

- Separate authority for Abu Dhabi
- Similar requirements to DHA but different portal
- Required if you serve Abu Dhabi patients

### PDPL (Personal Data Protection Law)

- Federal Decree Law No. 45 of 2021 (effective 2023)
- Key requirements:
  - Explicit consent before collecting health data (already implemented for consent fields)
  - Right to access, correction, and deletion (build admin tools for this)
  - Data breach notification within 72 hours
  - Data Processing Record (maintain a register of all processing activities)
  - **Health data = sensitive category** — stricter controls
  - Cross-border transfers only to countries with equivalent protection

### Implementation checklist

```typescript
// Schema additions for compliance:

// Consent tracking (expand existing)
interface ConsentRecord {
  user_id: string;
  consent_type: "privacy_policy" | "telehealth" | "data_processing" | "recording";
  version: string;          // "2024-01-01-v1" — bump when policy changes
  granted_at: Date;
  revoked_at?: Date;
  ip_address: string;       // For audit
  user_agent: string;
}

// Data Subject Requests (PDPL Article 10)
interface DataSubjectRequest {
  id: string;
  user_id: string;
  request_type: "access" | "correction" | "deletion" | "portability";
  status: "pending" | "in_review" | "fulfilled" | "rejected";
  submitted_at: Date;
  fulfilled_at?: Date;
  fulfilled_by?: string;    // Admin user ID
  notes?: string;
}

// Data breach log
interface DataBreach {
  id: string;
  discovered_at: Date;
  reported_to_authority_at?: Date;   // Must be within 72h
  affected_users_count: number;
  description: string;
  mitigation_steps: string;
}
```

### Prescription regulations

- Controlled substances (opioids, benzodiazepines) **cannot** be prescribed via telemedicine — enforce at application layer
- Non-controlled prescriptions require DHA MMS integration for e-prescriptions
- Paper prescriptions (PDF with QR code) are accepted in transitional period
- Doctor's license number and stamp must appear on every prescription

---

## 12. Third-Party Integrations

### Integration map

```
┌─────────────────────────────────────────────────────────┐
│                    DocNow Platform                       │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  UAE Pass    │    │ DHA Registry │  Identity &       │
│  │  (national   │    │ (license     │  Licence          │
│  │   ID OIDC)   │    │  verify API) │  Verification     │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Telr /      │    │  Tabby /     │  Payments &       │
│  │  Stripe      │    │  Tamara      │  BNPL             │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Daily.co    │    │  LiveKit     │  Video            │
│  │  (current)   │    │  (future)    │  Consultations    │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Resend      │    │  Unifonic /  │  Comms            │
│  │  (email)     │    │  Twilio SMS  │                   │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  AWS S3      │    │  Cloudflare  │  Storage &        │
│  │  (me-south-1)│    │  R2 / CDN    │  CDN              │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Firebase    │    │ Cloudflare   │  Security &       │
│  │  FCM (push)  │    │ Turnstile    │  Notifications    │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Sentry      │    │  DataDog /   │  Observability    │
│  │  (errors)    │    │  Grafana     │                   │
│  └──────────────┘    └──────────────┘                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  Metabase    │    │  Insurance   │  Analytics &      │
│  │  (BI)        │    │  APIs        │  Business         │
│  └──────────────┘    └──────────────┘                  │
└─────────────────────────────────────────────────────────┘
```

### Insurance integration (future phase)

UAE major insurers:
- Daman (national health insurance — Abu Dhabi)
- ADNIC
- MetLife
- AXA Gulf

Each has an eligibility verification API. Flow:
1. Patient enters insurance details at registration
2. System calls insurer API: `GET /eligibility?member_id=&policy_no=`
3. Response: covered services, copay amount, annual limit remaining
4. Payment step shows: "Insurance covers AED X, your copay is AED Y"
5. Claim submission after consultation: submit DHA/CPT codes

---

## 13. Containerization & Infrastructure

### Docker setup (monorepo)

```
docker-compose.yml              # Local development (all services)
docker-compose.prod.yml         # Production overrides

services/
├── auth-service/
│   └── Dockerfile
├── consultation-service/
│   └── Dockerfile
├── ...

infrastructure/
├── nginx/                      # Local reverse proxy / API gateway
├── postgres/
│   └── init.sql
├── redis/
└── elasticsearch/
```

### Sample Dockerfile (Node.js service)

```dockerfile
FROM node:22-alpine AS base
WORKDIR /app

# Install dependencies only
FROM base AS deps
COPY package*.json ./
RUN npm ci --only=production

# Build stage
FROM base AS build
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production image
FROM base AS runner
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/package.json ./
USER node                        # Never run as root
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Kubernetes (production)

Deploy on **AWS EKS** (Elastic Kubernetes Service) in `me-south-1` (Bahrain). Each microservice is a Deployment with:

```yaml
# Key K8s concerns for healthcare:
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 3000

# Secrets from AWS Secrets Manager (never in env files)
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: docnow-db-credentials
        key: url
```

### Namespaces

```
docnow-prod/
docnow-staging/
docnow-dev/
monitoring/      # Prometheus, Grafana, Loki
```

### Infrastructure as Code

Use **Terraform** to manage:
- AWS EKS cluster
- RDS PostgreSQL (Multi-AZ)
- ElastiCache Redis
- S3 buckets with encryption and versioning
- CloudFront / Cloudflare setup
- Secrets Manager entries
- VPC, subnets, security groups, IAM roles

---

## 14. CI/CD Pipeline

### GitHub Actions workflow

```
On Pull Request:
  → lint + typecheck
  → unit tests
  → integration tests (against test DB)
  → security scan (Snyk / Trivy for Docker images)
  → preview deploy (Vercel preview for Next.js, ephemeral K8s namespace for services)

On merge to main:
  → all PR checks
  → build Docker images → push to ECR
  → deploy to staging (EKS docnow-staging namespace)
  → smoke tests
  → manual approval gate

On approval:
  → deploy to production (blue-green, zero downtime)
  → database migrations (run before new pods spin up)
  → health checks pass → old pods drain
  → Slack notification
```

### Database migrations

**Drizzle ORM** (already in use) handles migrations:
- Migration files committed to git
- Run as a Kubernetes Job before deployment
- Never auto-migrate in production — always explicit
- Backwards-compatible schema changes (additive only during transition)

---

## 15. Security Architecture

### Defence in depth

```
Layer 1: Cloudflare (WAF rules, DDoS, bot protection)
Layer 2: API Gateway (rate limiting, JWT format validation)
Layer 3: Auth middleware (JWT signature + expiry + revocation check)
Layer 4: RBAC middleware (role + permission check)
Layer 5: PostgreSQL RLS (row-level security — last resort)
Layer 6: Audit log (every read/write of sensitive data)
```

### Specific controls

| Threat | Control |
|---|---|
| XSS | httpOnly cookies (no token in localStorage), CSP headers, React auto-escaping |
| CSRF | SameSite=Strict cookie attribute, CSRF token for state-changing requests |
| SQL injection | Drizzle ORM parameterised queries, never string-interpolate SQL |
| File upload attacks | Type allowlist, virus scan, no executable extensions, store outside webroot |
| Brute force | Cloudflare Turnstile, rate limit on auth endpoints, exponential backoff lockout |
| Session hijacking | httpOnly + Secure cookie, short-lived tokens, rotation on use |
| IDOR | All DB queries scope to `auth.uid()` — never accept user-supplied IDs for sensitive lookups |
| Secret leakage | Never in .env committed to git, AWS Secrets Manager, automated secret scanning |
| Dependency vulnerabilities | Snyk in CI, Dependabot PRs, weekly audit |
| Medical data exfil | Audit log on all patient record reads, anomaly detection (unusual query volume) |

### Penetration testing

Before launch and annually thereafter — mandatory in regulated healthcare markets. Engage a UAE-certified cybersecurity firm.

### HTTPS everywhere

- TLS 1.3 minimum
- HSTS with `max-age=31536000; includeSubDomains; preload`
- Certificate auto-renewal via Let's Encrypt / Cloudflare

---

## 16. Observability & Logging

### Three pillars

**Logs → Loki (or CloudWatch Logs)**
```typescript
// Structured JSON logs everywhere
logger.info({
  event: "consultation.claimed",
  consultation_id: id,
  doctor_id: doctorId,
  patient_id: patientId,
  duration_in_queue_ms: queueDuration,
});
```

**Metrics → Prometheus + Grafana**
- Request rate, error rate, latency (RED method) per service
- Queue depth and processing time
- Active video calls
- Payment conversion rate (checkout starts → completions)
- DB connection pool saturation

**Traces → Jaeger or AWS X-Ray**
- Distributed tracing across services (use OpenTelemetry)
- Identify slow DB queries, external API latency

### Alerting

| Alert | Threshold | Response |
|---|---|---|
| Error rate > 1% | 5 min | PagerDuty → on-call engineer |
| P99 latency > 2s | 5 min | PagerDuty |
| Payment failures > 5% | 1 min | PagerDuty + Slack |
| DB connections > 80% | 2 min | Slack |
| Virus scan queue > 100 | 10 min | Slack |
| Auth service down | 1 min | PagerDuty |

### Audit log (compliance)

The existing `audit_log` table is good — extend it:
```sql
ALTER TABLE audit_log ADD COLUMN request_id UUID;        -- Trace correlation
ALTER TABLE audit_log ADD COLUMN ip_address INET;        -- Compliance
ALTER TABLE audit_log ADD COLUMN user_agent TEXT;
ALTER TABLE audit_log ADD COLUMN geolocation JSONB;      -- Country, city
```

Audit logs must be:
- Immutable (append-only, no UPDATE/DELETE)
- Retained for minimum 10 years (UAE medical records law)
- Accessible to regulators on request
- Stored separately from operational data (separate DB schema or separate table in archival storage)

---

## 17. Mobile Strategy

### Approach: Progressive Web App (PWA)

No React Native or Expo. The Next.js web app is the app — on desktop, mobile browser, and installable as a PWA. This covers all patients who access via computer (a primary use case) and mobile users equally, with no App Store submission required.

### PWA configuration (Next.js)

```
// next.config.ts
import withPWA from "next-pwa";

export default withPWA({
  dest: "public",
  register: true,
  skipWaiting: true,
  runtimeCaching: [...],  // cache patient journal for offline read
});
```

```
// public/manifest.json
{
  "name": "DocNow",
  "short_name": "DocNow",
  "description": "See a doctor online — UAE",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0057A8",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

### PWA capabilities used

| Feature | Implementation | Notes |
|---|---|---|
| Install to home screen | Web App Manifest | Show install prompt at end of booking |
| Push notifications | Web Push API + VAPID | Falls back to SMS on iOS if not installed |
| Camera / image upload | `<input type="file" capture="environment">` | Works on iOS Safari + Android Chrome |
| Biometric login | Web Authentication API (WebAuthn) | Face ID / Touch ID in Safari + Chrome |
| Offline read | Service Worker + Cache API | Patient's own journal cached locally |
| Video calls | Daily.co JS SDK (WebRTC) | Runs natively in mobile browsers |
| Background sync | Service Worker Background Sync | Queue failed requests when offline |

### iOS push notification caveat

Web Push on iOS requires the PWA to be **installed to the home screen** (iOS 16.4+, Safari only). Strategy:

1. After successful booking, show: "Add DocNow to your home screen to get notified when your doctor is ready"
2. Display install instructions (iOS: Share → Add to Home Screen)
3. SMS notification (Unifonic) always fires as a fallback — covers un-installed users

### Phase 2 — Capacitor App Store wrapper

PWA is the starting point. In Phase 2, the same Next.js app is wrapped with **Capacitor** and submitted to the Apple App Store and Google Play Store. No rewrite — Capacitor renders the web app in a native WebView and exposes native device APIs via plugins.

```
npx cap add ios      # generates /ios Xcode project
npx cap add android  # generates /android Gradle project
npx cap sync         # copies built web app into native projects
```

This gives us:
- Reliable iOS push notifications via APNs (solves the main PWA/iOS weakness)
- App Store listing — trust signal in the UAE healthcare market
- Biometric auth plugin (`@capacitor/biometrics`)
- Camera plugin (`@capacitor/camera`) for better image capture
- Background notifications for appointment reminders

> See `PLATFORM_DECISION.md` for the full comparison of PWA vs Native vs Capacitor and the open questions the team needs to answer before Phase 2 begins.

---

## 18. Database Schema (Extended)

Extensions to the existing schema for a production system:

```sql
-- Appointment scheduling (new — currently only on-demand queue)
CREATE TABLE appointment_slots (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  doctor_id     UUID NOT NULL REFERENCES doctor_profiles(id),
  starts_at     TIMESTAMPTZ NOT NULL,
  ends_at       TIMESTAMPTZ NOT NULL,
  slot_type     TEXT NOT NULL DEFAULT 'general',   -- 'general', 'followup', 'specialist'
  is_available  BOOLEAN NOT NULL DEFAULT TRUE,
  consultation_id UUID REFERENCES consultations(id),  -- set when booked
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Insurance coverage
CREATE TABLE patient_insurance (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id      UUID NOT NULL REFERENCES profiles(id),
  insurer_name    TEXT NOT NULL,
  policy_number   TEXT NOT NULL,
  member_id       TEXT NOT NULL,
  coverage_type   TEXT NOT NULL,   -- 'basic', 'enhanced', 'premium'
  valid_from      DATE NOT NULL,
  valid_to        DATE,
  verified_at     TIMESTAMPTZ,     -- set when eligibility check passes
  raw_response    JSONB,           -- store insurer API response
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- File attachments (replaces in-memory WebRTC file sharing)
CREATE TABLE consultation_attachments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  consultation_id UUID NOT NULL REFERENCES consultations(id),
  uploaded_by     UUID NOT NULL,
  file_key        TEXT NOT NULL,          -- S3 object key
  file_name       TEXT NOT NULL,          -- original filename
  file_size       INT NOT NULL,
  content_type    TEXT NOT NULL,
  scan_status     TEXT NOT NULL DEFAULT 'pending',  -- pending/clean/infected
  scanned_at      TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Prescriptions (structured — connects to pharmacy)
CREATE TABLE prescriptions (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  consultation_id      UUID NOT NULL REFERENCES consultations(id),
  doctor_id            UUID NOT NULL,
  patient_id           UUID NOT NULL,
  items                JSONB NOT NULL,    -- [{drug, dose, frequency, duration, notes}]
  is_controlled        BOOLEAN NOT NULL DEFAULT FALSE,
  dha_prescription_no  TEXT,             -- assigned by DHA MMS
  pdf_key              TEXT,             -- S3 key of generated PDF
  issued_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  dispensed_at         TIMESTAMPTZ,
  pharmacy_id          UUID
);

-- Doctor specialisations (normalised)
CREATE TABLE specialisations (
  id      SERIAL PRIMARY KEY,
  name_en TEXT NOT NULL,
  name_ar TEXT NOT NULL,
  code    TEXT NOT NULL UNIQUE   -- DHA classification codes
);

-- Payments (replace simple payment_status field)
CREATE TABLE payments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  consultation_id UUID NOT NULL REFERENCES consultations(id),
  patient_id      UUID NOT NULL,
  amount_fils     INT NOT NULL,          -- store in smallest unit (fils = 1/100 AED)
  currency        TEXT NOT NULL DEFAULT 'AED',
  gateway         TEXT NOT NULL,         -- 'telr', 'stripe'
  gateway_ref     TEXT,                  -- gateway's payment/intent ID
  status          TEXT NOT NULL,         -- pending, paid, failed, refunded
  paid_at         TIMESTAMPTZ,
  refunded_at     TIMESTAMPTZ,
  refund_reason   TEXT,
  invoice_key     TEXT,                  -- S3 key of PDF invoice
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Data subject requests (PDPL compliance)
CREATE TABLE data_subject_requests (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL,
  request_type  TEXT NOT NULL,   -- access, correction, deletion, portability
  status        TEXT NOT NULL DEFAULT 'pending',
  submitted_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  fulfilled_at  TIMESTAMPTZ,
  fulfilled_by  UUID,
  notes         TEXT
);

-- Consent records (versioned)
CREATE TABLE consent_records (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL,
  consent_type  TEXT NOT NULL,
  policy_version TEXT NOT NULL,
  granted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  revoked_at    TIMESTAMPTZ,
  ip_address    INET,
  user_agent    TEXT
);
```

---

## 19. API Design Conventions

### URL structure

```
/api/v1/                                    # Versioned
  auth/
    POST   /login
    POST   /register
    POST   /logout
    POST   /refresh
    POST   /reset-password

  patients/:patientId/
    GET    /profile
    PATCH  /profile
    GET    /journal
    GET    /consultations
    GET    /insurance

  consultations/
    POST   /                                # Create (book)
    GET    /:id
    POST   /:id/claim                       # Doctor claims
    POST   /:id/call/join                   # Get video token
    POST   /:id/call/end
    POST   /:id/attachments                 # Upload signing
    POST   /:id/attachments/:fileId/confirm
    POST   /:id/prescription
    POST   /:id/summary

  doctors/
    GET    /available                       # Public list
    GET    /:id/slots                       # Appointment slots
    POST   /:id/slots                       # Admin/doctor creates slots

  payments/
    POST   /checkout                        # Create payment session
    GET    /:id/invoice

  admin/
    GET    /users
    PATCH  /users/:id/role
    GET    /doctors/pending
    POST   /doctors/:id/approve
    POST   /doctors/:id/reject
    GET    /audit-log
```

### Response envelope

```typescript
// Success
{ "data": { ... }, "meta": { "requestId": "..." } }

// Error
{ "error": { "code": "CONSULTATION_NOT_FOUND", "message": "...", "requestId": "..." } }

// Paginated
{ "data": [...], "meta": { "total": 100, "page": 1, "perPage": 20, "requestId": "..." } }
```

### Error codes

Use semantic codes (not just HTTP status) so the frontend can display localised messages:

```typescript
"AUTH_INVALID_CREDENTIALS"
"AUTH_EMAIL_NOT_VERIFIED"
"AUTH_MFA_REQUIRED"
"CONSULTATION_ALREADY_CLAIMED"
"CONSULTATION_PAYMENT_REQUIRED"
"DOCTOR_LICENSE_NOT_VERIFIED"
"UPLOAD_FILE_TYPE_NOT_ALLOWED"
"UPLOAD_FILE_TOO_LARGE"
"PAYMENT_DECLINED"
"RATE_LIMIT_EXCEEDED"
```

---

## 20. Migration Path from Mock-up

### Phase 1 — Foundation (months 1–2)

- [ ] Set up monorepo (Turborepo)
- [ ] Extract shared types to `packages/shared-types`
- [ ] Set up Next.js app (migrate existing React pages)
- [ ] Implement httpOnly cookie auth (custom auth-service, replaces mock-up's Supabase Auth)
- [ ] Set up AWS infrastructure (Terraform): RDS, S3, Redis, ECR
- [ ] Containerise first service (consultation-service)
- [ ] GitHub Actions CI pipeline

### Phase 2 — Core features + App Store (months 3–5)

- [ ] Implement S3 file upload flow (replace WebRTC file sharing)
- [ ] Integrate Telr payments (replace placeholder)
- [ ] Structured prescriptions (PDF generation with WeasyPrint/Puppeteer)
- [ ] SMS notifications (Unifonic)
- [ ] Appointment scheduling (slots, calendar)
- [ ] UAE Pass OIDC integration
- [ ] Capacitor iOS + Android wrapper (same Next.js codebase)
- [ ] Switch iOS push to APNs via Capacitor plugin
- [ ] Submit to Apple App Store + Google Play Store
- [ ] Apple Developer account + DHA/MOH license number ready for App Store listing

### Phase 3 — Compliance & launch readiness (months 5–6)

- [ ] DHA license verification API integration
- [ ] PDPL consent management (versioned consent records)
- [ ] Data Subject Request handling (access/deletion)
- [ ] Audit log hardening (immutable, archival)
- [ ] Penetration test
- [ ] DHA telemedicine platform registration
- [ ] VAT-compliant invoice generation (EN + AR)
- [ ] PWA manifest + service worker (install prompt, offline journal cache)

### Phase 4 — Scale & grow (months 7+)

- [ ] Insurance eligibility integration (Daman, ADNIC)
- [ ] DHA MMS e-prescription integration
- [ ] Specialist directory + ratings
- [ ] Pharmacy referral network
- [ ] Analytics dashboard (Metabase)
- [ ] Multi-emirate expansion (DOH Abu Dhabi registration)

---

## Key decisions summary

| Decision | Choice | Reason |
|---|---|---|
| Frontend | Next.js (App Router) | SSR/SSG, middleware auth, BFF pattern |
| Backend | Node.js + Hono, microservices | TypeScript end-to-end, scalable |
| Database | PostgreSQL on AWS RDS | UAE data residency (me-south-1) |
| Cache | Redis (Upstash/ElastiCache) | Sessions, queues, rate limits |
| File storage | AWS S3 (me-south-1) | Data residency, pre-signed URLs |
| Auth tokens | httpOnly cookies, short-lived JWT | XSS protection |
| Video | Daily.co (adapter pattern) | Already integrated, swap-safe |
| Payments | Telr (primary) + Stripe | UAE acquirer + international |
| Notifications | Resend + Unifonic SMS + Web Push | Coverage across all channels; SMS fallback for iOS |
| Containers | Docker + Kubernetes (EKS) | Production-grade orchestration |
| IaC | Terraform | Reproducible, auditable infra |
| Monorepo | Turborepo | Shared types between Next.js and backend services |
| Mobile | PWA (Next.js + next-pwa) | No React Native — one codebase for desktop + mobile |
| Compliance | DHA/MOH + UAE PDPL | Non-negotiable for market access |
