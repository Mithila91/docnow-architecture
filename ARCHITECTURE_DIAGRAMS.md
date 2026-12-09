# DocNow — Architecture Diagrams & Data Flow

> All diagrams use ASCII art for portability. Best viewed in a monospace font.
> Updated: web app (Next.js) for both desktop and mobile browser. PWA + Capacitor for App Store.

---

## INDEX

1. [System Overview — All Components](#1-system-overview)
2. [Auth Flow — Patient Login](#2-auth-flow--patient)
3. [Auth Flow — Doctor Login](#3-auth-flow--doctor)
4. [Patient Booking Flow — Resident](#4-patient-booking-flow--resident)
5. [Tourist Booking Flow](#5-tourist-booking-flow)
6. [Doctor Consultation Flow](#6-doctor-consultation-flow)
7. [Video Call Setup Flow](#7-video-call-setup-flow)
8. [Payment Flow (Telr / Stripe)](#8-payment-flow)
9. [File Upload Flow (Images / Documents)](#9-file-upload-flow)
10. [Notification Flow](#10-notification-flow)
11. [Data Storage Map](#11-data-storage-map)
12. [Infrastructure & Containers](#12-infrastructure--containers)
13. [UAE Compliance Flow](#13-uae-compliance-flow)

---

## 1. System Overview

```
  USERS
  ─────────────────────────────────────────────────────────────────────
  [ Resident Patient ]  [ Tourist Patient ]  [ Doctor ]   [ Admin ]
  UAE resident /        Visiting the UAE     Desktop /    Desktop
  expat                 Passport holder      Mobile       Only
  Desktop / Mobile      Desktop / Mobile     Browser      Browser
  Browser / PWA /       Browser / PWA
  Capacitor App
       │                    │                    │             │
       └────────────────────┴────────────────────┴─────────────┘
                            │
                            │  HTTPS / WSS
                            ▼
  ─────────────────────────────────────────────────────────────────────
  EDGE LAYER
  ┌───────────────────────────────────────────────────────────────────┐
  │                      CLOUDFLARE                                   │
  │   WAF (firewall)  ·  DDoS protection  ·  TLS termination          │
  │   Turnstile CAPTCHA  ·  R2 (static files)  ·  CDN                 │
  └───────────────────────────────────────────────────────────────────┘
                            │
                            ▼
  ─────────────────────────────────────────────────────────────────────
  APPLICATION LAYER
  ┌───────────────────────────────────────────────────────────────────┐
  │                   NEXT.JS WEB APPLICATION                         │
  │   docnow.ae  ·  App Router (SSR + SSG)  ·  TypeScript             │
  │   PWA (installable)  ·  Capacitor wrapper → App Store (Phase 2)   │
  │                                                                   │
  │   /               → Marketing (SSG)                               │
  │   /book/*         → Booking flow — resident & tourist paths       │
  │   /waiting-room   → Queue status (realtime)                       │
  │   /my-visits      → Patient history                               │
  │   /doctor/*       → Doctor dashboard + call room                  │
  │   /admin/*        → Admin panel                                   │
  │   /api/*          → BFF API routes (server-side only)             │
  └───────────────────────────────────────────────────────────────────┘
                            │
              ┌─────────────┼──────────────┐
              │             │              │
              ▼             ▼              ▼
  ─────────────────────────────────────────────────────────────────────
  SERVICE LAYER  (Node.js microservices, internal network only)
  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐
  │   AUTH      │  │ CONSULTATION │  │   PAYMENT    │  │  DOCTOR    │
  │  SERVICE    │  │   SERVICE    │  │   SERVICE    │  │  SERVICE   │
  │             │  │              │  │              │  │            │
  │ JWT tokens  │  │ Booking      │  │ Telr (AED)   │  │ Profiles   │
  │ Sessions    │  │ Queue        │  │ Stripe (intl)│  │ Licensing  │
  │ MFA / OTP   │  │ Claiming     │  │ Refunds      │  │ Slots      │
  │ UAE Pass    │  │ Completion   │  │ BNPL         │  │ Approval   │
  └─────────────┘  └──────────────┘  └──────────────┘  └────────────┘

  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐
  │   MEDICAL   │  │  NOTIF-      │  │    MEDIA     │  │   ADMIN    │
  │  RECORDS    │  │  ICATION     │  │   SERVICE    │  │  SERVICE   │
  │   SERVICE   │  │   SERVICE    │  │              │  │            │
  │             │  │              │  │ Upload sign  │  │ Roles      │
  │ Journals    │  │ Email        │  │ Virus scan   │  │ Audit logs │
  │ Prescr.     │  │ SMS          │  │ Image resize │  │ Analytics  │
  │ Summaries   │  │ Push notifs  │  │ PDF gen      │  │ PDPL req.  │
  └─────────────┘  └──────────────┘  └──────────────┘  └────────────┘

  ┌──────────────────────────────────────────────────────────────────┐
  │   REALTIME SERVICE                                               │
  │   WebSocket server  ·  subscribes to Redis Pub/Sub               │
  │   pushes live events to connected browsers / apps                │
  │   (queue position · doctor claimed · call status · admin alerts) │
  └──────────────────────────────────────────────────────────────────┘
              │             │              │
              └─────────────┴──────────────┘
                            │
  ─────────────────────────────────────────────────────────────────────
  DATA LAYER
  ┌────────────────┐  ┌──────────┐  ┌───────────────┐  ┌────────────┐
  │  POSTGRESQL    │  │  REDIS   │  │   AWS S3      │  │  ELASTIC-  │
  │  (AWS RDS)     │  │  CACHE   │  │   STORAGE     │  │  SEARCH    │
  │                │  │          │  │               │  │            │
  │ All relational │  │ Sessions │  │ Patient images│  │ Doctor     │
  │ data (users,   │  │ Queue    │  │ Prescriptions │  │ search     │
  │ consults,      │  │ Rate     │  │ Invoices      │  │ Audit log  │
  │ journals...)   │  │ limits   │  │ Recordings    │  │ queries    │
  │                │  │ Jobs     │  │ Documents     │  │            │
  │ Region:        │  │          │  │               │  │            │
  │ AWS me-south-1 │  │          │  │ Region:       │  │            │
  │ (Bahrain/UAE)  │  │          │  │ me-south-1    │  │            │
  └────────────────┘  └──────────┘  └───────────────┘  └────────────┘

  ─────────────────────────────────────────────────────────────────────
  THIRD-PARTY SERVICES
  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐
  │ Daily.co │ │  Telr /  │ │  Resend  │ │Unifonic  │ │  UAE Pass  │
  │  (video  │ │  Stripe  │ │ (email)  │ │  (SMS +  │ │  (nat. ID) │
  │  calls)  │ │ (payment)│ │          │ │ Web Push)│ │            │
  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └────────────┘
```

---

## 2. Auth Flow — Patient

```
  ┌─────────────────────────────────────────────────────────────────┐
  │             docnow.ae  (Next.js web app)                        │
  └─────────────────────────────────────────────────────────────────┘
                              │
                              │  User visits /login
                              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │                      LOGIN PAGE                                 │
  │                                                                 │
  │   [ Email field ]   [ Password field ]                          │
  │                                                                 │
  │   [ Login with Email ]   [ Login with UAE Pass ]                │
  │                                                                 │
  │   Cloudflare Turnstile CAPTCHA (invisible on success)           │
  └─────────────────────────────────────────────────────────────────┘
              │                           │
              │ Email/password            │ UAE Pass (national ID)
              ▼                           ▼
  ┌───────────────────────┐   ┌──────────────────────────────────┐
  │   POST /api/auth/login│   │  Redirect → uaepass.ae/oauth     │
  │                       │   │  Scope: openid email phone idn   │
  │   Auth Service:       │   │                                  │
  │   1. Validate creds   │   │  Returns: JWT with Emirates ID   │
  │   2. Check CAPTCHA    │   │  Auto-fills patient registration │
  │   3. Check MFA?       │   └──────────────────────────────────┘
  └───────────────────────┘               │
              │                           │
              │ Credentials OK            │ Token OK
              ▼                           ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │                    Auth Service Response                        │
  │                                                                 │
  │   Issues:                                                       │
  │   ┌─────────────────────────────────────────────────────────┐  │
  │   │  access_token  (JWT, 15 min, httpOnly cookie)           │  │
  │   │  refresh_token (JWT, 7 days, httpOnly cookie, rotated)  │  │
  │   └─────────────────────────────────────────────────────────┘  │
  │                                                                 │
  │   Writes to DB: auth_sessions row (device, ip, user_agent)     │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌──────────────────────────────────────┐
  │   What role does this user have?     │
  │   (check user_roles table in DB)     │
  └──────────────────────────────────────┘
              │
       ┌──────┴───────────────────┐
       │                          │
       ▼                          ▼
  role = "patient"           role = "doctor" / "admin"
       │                          │
       ▼                          ▼
  Redirect →                 (see Doctor Auth Flow below)
  /book  or  /my-visits
  (if already has active booking → /waiting-room)
```

---

## 3. Auth Flow — Doctor

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                      DOCTOR LOGIN                               │
  │   /login?as=doctor                                              │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   POST /api/auth/login  →  Auth Service                         │
  │   Same as patient, but after token issued:                      │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌──────────────────────────────────────┐
  │  Is MFA set up?                      │
  │  (required for doctors)              │
  └──────────────────────────────────────┘
       │ YES                   │ NO (first time)
       ▼                       ▼
  ┌──────────────┐    ┌────────────────────────────────┐
  │ Show TOTP    │    │ Redirect → /doctor/setup-mfa   │
  │ prompt       │    │ Show QR code for Authenticator │
  │              │    │ Verify 6-digit code            │
  │ Verify code  │    └────────────────────────────────┘
  │ via Auth Svc │
  └──────────────┘
              │ MFA OK
              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │   Doctor profile check                                           │
  └──────────────────────────────────────────────────────────────────┘
              │
       ┌──────┴──────────────────────────────┐
       │                                     │
       ▼                                     ▼
  is_verified = TRUE                   is_verified = FALSE
  (DHA/MOH license confirmed)          (pending approval)
       │                                     │
       ▼                                     ▼
  Redirect →                          Redirect →
  /doctor/dashboard                   /doctor/pending
  (full access)                       (read-only, no queue)


  ─────────────────────────────────────────────────────────────────
  DOCTOR REGISTRATION (first time)

  [ /doctor/register ]
        │
        │  Submits: name, email, password,
        │           license number, specialisation
        ▼
  ┌──────────────────────────────────────────┐
  │   Doctor Service                         │
  │                                          │
  │   1. Create auth account                 │
  │   2. Create doctor_profiles row          │
  │      (is_verified = FALSE)               │
  │   3. Auto-call DHA Registry API          │
  │      to verify license number            │
  └──────────────────────────────────────────┘
        │                     │
        │ DHA confirms         │ DHA cannot confirm
        ▼                     ▼
  Auto-verified          Queued for manual
  (is_verified=TRUE)     admin review
        │                     │
        ▼                     ▼
  Email: "You are       Email: "Application
  approved, start       received, under review"
  accepting patients"
```

---

## 4. Patient Booking Flow — Resident

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                    docnow.ae  (home page)                       │
  │                                                                 │
  │   "See a doctor now — in minutes"                               │
  │   [ Start Consultation  AED 249 ]                               │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Click
              ▼
  ┌──────────────────────────────────────┐
  │  Is user logged in?                  │
  │  (check httpOnly cookie / session)   │
  └──────────────────────────────────────┘
       │ YES                   │ NO
       ▼                       ▼
  Continue booking        Redirect → /login
                          After login → back here

              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 1: MEDICAL REASON  (/book/reason)                        │
  │                                                                 │
  │   What is your main concern today?                              │
  │   ○ General consultation                                        │
  │   ○ Mental health                                               │
  │   ○ Skin condition  →  [ Upload photo (optional) ]              │
  │   ○ Other                                                       │
  │                                                                 │
  │   [ Describe symptoms ] (free text, max 500 chars)              │
  │                                                                 │
  │   ☑ I consent to telehealth consultation                        │
  │   ☑ I confirm this is not an emergency  (UAE 998)               │
  │   ☑ I accept the Privacy Policy                                 │
  │                                                                 │
  │   Data stored IN MEMORY only until payment confirmed            │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 2: PATIENT DETAILS  (/book/details)                      │
  │                                                                 │
  │   First name / Last name                                        │
  │   Date of birth                                                 │
  │   Phone number  (UAE +971 or international)                     │
  │   ID type:  ○ Emirates ID   ○ Passport                         │
  │   ID number                                                     │
  │   Known allergies (optional)                                    │
  │                                                                 │
  │   [ Returning patient? Pre-fill from your profile ]             │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 3: PAYMENT  (/book/payment)                              │
  │                                                                 │
  │   Summary:                                                      │
  │   General consultation              AED 249                     │
  │   ─────────────────────────────────────────                     │
  │   Total                             AED 249                     │
  │   (Healthcare services VAT-exempt under UAE law)                │
  │                                                                 │
  │   Pay with:                                                     │
  │   [ Credit/Debit Card  (Telr) ]                                 │
  │   [ Apple Pay / Google Pay ]                                    │
  │   [ Tabby — 4 instalments of AED 62 ]                          │
  │   [ Insurance ]  → enter policy number → verify eligibility     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  POST /api/payments/checkout
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Payment Service                                               │
  │                                                                 │
  │   1. Create consultation row  (status: "payment_pending")       │
  │   2. Create payment row       (status: "pending")               │
  │   3. Create Telr / Stripe checkout session                      │
  │   4. Return { checkoutUrl }                                     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Redirect to Telr/Stripe hosted page
              ▼
  ┌──────────────────────────────────────────────────────────────┐
  │   TELR / STRIPE CHECKOUT  (hosted, PCI-compliant)             │
  │   Patient enters card details                                 │
  └──────────────────────────────────────────────────────────────┘
              │
              │  Payment outcome
       ┌──────┴──────────┐
       │                 │
       ▼                 ▼
  PAYMENT OK        PAYMENT FAILED
       │                 │
       ▼                 ▼
  Webhook fires     Redirect →
  (see flow 8)      /book/payment
                    "Payment declined,
                     please try again"
       │
       ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 4: WAITING ROOM  (/waiting-room)                         │
  │                                                                 │
  │   "You are #3 in the queue"                                     │
  │   "Estimated wait: ~8 minutes"                                  │
  │   "A doctor will join you shortly"                              │
  │                                                                 │
  │   ← Realtime updates via WebSocket (realtime-service)           │
  │                                                                 │
  │   [ Cancel and get a refund ]                                   │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Doctor claims consultation
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   NOTIFICATION: "Dr. Ahmed is ready for you"                    │
  │   Browser alert + SMS + push notification                       │
  │                                                                 │
  │   [ Join Video Call ]                                           │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  VIDEO CALL  (see Flow 7)
```

---

## 5. Tourist Booking Flow

```
  CONTEXT: Tourist = visitor to the UAE with a passport (not Emirates ID).
  No UAE Pass. No local insurance. May have an international phone number.
  Likely paying by international credit card. Needs documents emailed
  since they may leave the UAE soon after the consultation.

  ─────────────────────────────────────────────────────────────────────
  HOW A TOURIST FINDS DOCNOW
  ─────────────────────────────────────────────────────────────────────

  Google: "see a doctor dubai tourist"
  Hotel concierge recommendation
  Dubai Tourism / Visit Dubai partnership link
  Dubai Airport information screen / QR code
        │
        ▼
  docnow.ae  (English by default, language toggle available)

  ─────────────────────────────────────────────────────────────────────
  REGISTRATION  (first visit)
  ─────────────────────────────────────────────────────────────────────

  ┌─────────────────────────────────────────────────────────────────┐
  │   REGISTER  (/register)                                         │
  │                                                                 │
  │   [ First name ]  [ Last name ]                                 │
  │   [ Email address ]                                             │
  │   [ Password ]                                                  │
  │                                                                 │
  │   No UAE Pass option shown  ← tourists don't have UAE Pass      │
  │   No Emirates ID field      ← shown only after ID type selected │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  POST /api/auth/register
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Auth Service                                                  │
  │   Creates account  →  sends email verification link             │
  │   role = "patient",  patient_type = "tourist"                   │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  Email verified  →  Redirect to /book

  ─────────────────────────────────────────────────────────────────
  BOOKING FLOW  (tourist-specific differences highlighted)
  ─────────────────────────────────────────────────────────────────

  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 1: MEDICAL REASON  (/book/reason)                        │
  │   Same as resident flow                                         │
  │   ☑ Consent to telehealth                                       │
  │   ☑ Not an emergency  (UAE 998)                                 │
  │   ☑ Privacy policy                                              │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 2: PATIENT DETAILS  (/book/details)                      │
  │                                                                 │
  │   First name / Last name                                        │
  │   Date of birth                                                 │
  │   Nationality  [ dropdown — country selector ]                  │
  │   Phone number  (international format, any country code)        │
  │                                                                 │
  │   ID type:  ○ Emirates ID   ● Passport  ← tourist selects this  │
  │   Passport number:  [ AB1234567 ]                               │
  │   Passport expiry:  [ MM/YYYY ]  ← checked for validity        │
  │                                                                 │
  │   Known allergies (optional)                                    │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 3: PAYMENT  (/book/payment)                              │
  │                                                                 │
  │   Summary:                                                      │
  │   General consultation              AED 249                     │
  │   ─────────────────────────────────────────                     │
  │   Total                             AED 249                     │
  │                                                                 │
  │   Pay with:                                                     │
  │   [ Credit/Debit Card  (Stripe — international cards) ]         │
  │   [ Apple Pay / Google Pay ]                                    │
  │                                                                 │
  │   ✕ Tabby / Tamara NOT shown  ← BNPL requires UAE residence     │
  │   ✕ Insurance NOT shown       ← tourist has no UAE insurance    │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Payment routed to Stripe (not Telr)
              │  Stripe handles international cards better
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   STEP 4: WAITING ROOM  (/waiting-room)                         │
  │   Same as resident — realtime queue position via WebSocket      │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Doctor claims → video call → consultation completes
              ▼
  ─────────────────────────────────────────────────────────────────
  POST-CONSULTATION  (tourist-specific)
  ─────────────────────────────────────────────────────────────────

  ┌─────────────────────────────────────────────────────────────────┐
  │   Medical Records Service — tourist output package              │
  │                                                                 │
  │   1. Visit summary PDF  (EN)                                    │
  │   2. Prescription PDF   (EN + generic drug names)               │
  │      ┌─────────────────────────────────────────────────────┐   │
  │      │  Prescription includes:                             │   │
  │      │  · Doctor name + DHA license number                 │   │
  │      │  · "Valid at UAE pharmacies"                        │   │
  │      │  · QR code linking to verified prescription         │   │
  │      │  · Generic drug names (not just UAE brand names)    │   │
  │      └─────────────────────────────────────────────────────┘   │
  │   3. Invoice PDF  (for travel insurance claims)                 │
  │   4. All three emailed immediately  ← tourist may leave UAE     │
  │      before they log back in to download                        │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   POST-VISIT EMAIL  (sent within 2 minutes of completion)       │
  │                                                                 │
  │   Subject: "Your DocNow consultation summary"                   │
  │                                                                 │
  │   · Visit summary  (attached PDF)                               │
  │   · Prescription   (attached PDF, if issued)                    │
  │   · Invoice        (attached PDF — for insurance reimbursement) │
  │   · Nearest pharmacy finder link  (Dubai / UAE)                 │
  │   · "Need a follow-up? Book again at docnow.ae"                 │
  │   · Support contact                                             │
  └─────────────────────────────────────────────────────────────────┘

  ─────────────────────────────────────────────────────────────────
  TOURIST vs RESIDENT — KEY DIFFERENCES SUMMARY
  ─────────────────────────────────────────────────────────────────

  ┌────────────────────────┬──────────────────┬────────────────────┐
  │                        │ Resident         │ Tourist            │
  ├────────────────────────┼──────────────────┼────────────────────┤
  │ Login option           │ Email + UAE Pass │ Email only         │
  │ ID document            │ Emirates ID      │ Passport           │
  │ Phone number           │ +971 (UAE)       │ Any country code   │
  │ Payment                │ Telr + Stripe    │ Stripe only        │
  │ BNPL (Tabby/Tamara)    │ Available        │ Not shown          │
  │ Insurance              │ Available        │ Not shown          │
  │ Prescription type      │ DHA e-prescrip.  │ PDF + QR code      │
  │ Post-visit delivery    │ In-app + email   │ Email (priority)   │
  │ Invoice                │ AED invoice      │ AED + intl format  │
  │ Data residency         │ UAE (PDPL)       │ UAE (PDPL)         │
  │ Medical journal        │ Persistent       │ Persistent         │
  └────────────────────────┴──────────────────┴────────────────────┘

  Note: Both resident and tourist records are stored identically in
  PostgreSQL and S3. patient_type flag drives UI differences only.
```

---

## 6. Doctor Consultation Flow


```
  ┌─────────────────────────────────────────────────────────────────┐
  │   DOCTOR DASHBOARD  (/doctor/dashboard)                         │
  │                                                                 │
  │   [ Toggle: Available ● / Unavailable ○ ]                      │
  │                                                                 │
  │   PENDING QUEUE  (realtime, refreshes automatically)            │
  │   ┌───────────────────────────────────────────────────────┐     │
  │   │  #1  Amina K.  — General consultation  — 4 min ago   │     │
  │   │  #2  Hassan M. — Skin condition       — 2 min ago   │     │
  │   └───────────────────────────────────────────────────────┘     │
  │                                                                 │
  │   [ Claim Next Patient ]                                        │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  POST /api/consultations/:id/claim
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Consultation Service                                          │
  │                                                                 │
  │   RPC: claim_patient_consultation(doctor_id, consultation_id)   │
  │   Atomically:                                                   │
  │   1. Lock consultation row                                      │
  │   2. Verify status = "pending" (not already claimed)            │
  │   3. Set doctor_id = this doctor                                │
  │   4. Set status = "claimed"                                     │
  │   5. Write audit log entry                                      │
  └─────────────────────────────────────────────────────────────────┘
              │
       ┌──────┴──────────────────┐
       │                         │
       ▼                         ▼
  Claim OK                  Claim FAILED
       │                    (already claimed
       │                     by another doctor)
       ▼                         │
  Realtime push to patient        ▼
  → Patient waiting room     Dashboard shows
    updates: "Dr. X          "Consultation taken,
    is ready"                try next patient"
       │
       ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   VIDEO CALL ROOM  (/doctor/call/:consultationId)               │
  │                                                                 │
  │   Doctor view:                                                  │
  │   ┌───────────────────────────────────────────────────────┐     │
  │   │   [ Patient video ]        [ Doctor video (small) ]  │     │
  │   │                                                       │     │
  │   │   PATIENT INFO PANEL (right side):                   │     │
  │   │   Name: Amina K.   DOB: 1990-03-15                   │     │
  │   │   Emirates ID: 784-****-****-1                       │     │
  │   │   Allergies: Penicillin                               │     │
  │   │   Reason: General consultation                        │     │
  │   │   "Headache and fever for 3 days"                    │     │
  │   │                                                       │     │
  │   │   NOTES (private to doctor):                          │     │
  │   │   [ type clinical notes here... ]                    │     │
  │   │                                                       │     │
  │   │   CHAT   SHARE FILE   SCREEN SHARE                   │     │
  │   └───────────────────────────────────────────────────────┘     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Consultation ends
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   POST-CONSULTATION  (doctor fills in after call)               │
  │                                                                 │
  │   Diagnosis:          [ free text ]                             │
  │   Treatment:          [ free text ]                             │
  │   Prescription:       [ add medication + dose + frequency ]     │
  │                       ☑ Confirm: no controlled substances       │
  │                                                                 │
  │   Visit summary:      [ visible to patient ]                    │
  │                                                                 │
  │   [ Complete Consultation ]                                     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  POST /api/consultations/:id/complete
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Medical Records Service                                       │
  │                                                                 │
  │   1. Write patient_journal_entries row  (append-only)           │
  │   2. Write prescriptions row                                    │
  │   3. Generate prescription PDF  → S3 bucket                     │
  │   4. Generate visit summary PDF → S3 bucket                     │
  │   5. Set consultation status = "completed"                      │
  │   6. Write audit log                                            │
  │   7. Enqueue: email patient (prescription + summary)            │
  │   8. Enqueue: request patient feedback                          │
  └─────────────────────────────────────────────────────────────────┘
```

---

## 7. Video Call Setup Flow

```
  PATIENT clicks "Join Video Call"
              │
              │  POST /api/consultations/:id/call/join
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Next.js BFF (api route — server side)                         │
  │                                                                 │
  │   1. Verify: JWT cookie is valid                                │
  │   2. Verify: user is patient OR doctor on this consultation     │
  │   3. Verify: consultation status is "in_progress"              │
  │   4. Call internal consultation-service                         │
  └─────────────────────────────────────────────────────────────────┘
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Consultation Service  →  Video Provider Adapter               │
  │                                                                 │
  │   IF doctor:                                                    │
  │     Daily.co API: POST /rooms  →  creates private room          │
  │     Daily.co API: POST /meeting-tokens                          │
  │       { roomName, identity: doctorId, isOwner: true,            │
  │         exp: now + 60min }                                      │
  │                                                                 │
  │   IF patient:                                                   │
  │     Daily.co API: POST /meeting-tokens                          │
  │       { roomName, identity: patientId, isOwner: false,          │
  │         exp: now + 60min }                                      │
  │                                                                 │
  │   Writes: call_sessions row  (participant, joined_at)           │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Returns { roomUrl, token }
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Browser                                                       │
  │                                                                 │
  │   Daily.co JS SDK loads  (iframe or custom UI)                  │
  │   call.join({ url: roomUrl, token: token })                     │
  │                                                                 │
  │   WebRTC handshake:                                             │
  │   Browser A ◄─── STUN/TURN (Daily.co servers) ───► Browser B   │
  │                                                                 │
  │   Video/audio stream flows peer-to-peer (or via relay)          │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Doctor clicks "End Call"
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   POST /api/consultations/:id/call/end                          │
  │                                                                 │
  │   1. Daily.co API: DELETE /rooms/:roomName                      │
  │   2. Set consultation status = "in_progress" → triggers         │
  │      post-consultation form for doctor                          │
  │   3. Write call_sessions.left_at = now                          │
  │   4. Patient sees: "Your consultation has ended"                │
  └─────────────────────────────────────────────────────────────────┘
```

---

## 8. Payment Flow

```
  Patient confirms booking  →  POST /api/payments/checkout
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Payment Service                                               │
  │                                                                 │
  │   1. Generate idempotency key  (stored in Redis, 24h TTL)       │
  │      Prevents double-charge if user clicks twice                │
  │   2. Create consultation (status: "payment_pending")            │
  │   3. Call Telr API: POST /order/create                          │
  │      { amount: 249, currency: "AED",                            │
  │        return_url: "/book/payment/return",                      │
  │        webhook_url: "/api/webhooks/payment/telr" }              │
  │   4. Return { checkoutUrl }                                     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Redirect patient to Telr checkout page
              ▼
  ┌──────────────────────────────────────────────────────────────┐
  │   TELR HOSTED CHECKOUT  (PCI DSS Level 1)                     │
  │   Patient enters card details — DocNow never sees card data   │
  └──────────────────────────────────────────────────────────────┘
              │
       ┌──────┴──────────────────────────────────┐
       │  Customer redirected back               │  Webhook fires
       ▼  to /book/payment/return                ▼  async (more reliable)
  ┌────────────────────────┐       ┌─────────────────────────────────┐
  │  Show "Processing..."  │       │  POST /api/webhooks/payment/telr│
  │  Wait for webhook      │       │                                 │
  └────────────────────────┘       │  1. Validate HMAC signature     │
                                   │     (reject if invalid)         │
                                   │  2. Check idempotency key       │
                                   │     (skip if already processed) │
                                   │  3. Update payments.status      │
                                   │     = "paid"                    │
                                   │  4. Update consultation.status  │
                                   │     = "pending" (enters queue)  │
                                   │  5. Enqueue: notify doctor      │
                                   │  6. Enqueue: send SMS to patient│
                                   │  7. Generate invoice PDF        │
                                   │  8. Store invoice in S3         │
                                   └─────────────────────────────────┘
                                                   │
                                                   ▼
                                       Patient redirected →
                                       /waiting-room
```

---

## 9. File Upload Flow

(Patient uploads symptom image; doctor shares document)

```
  BROWSER
  ┌─────────────────────────────────────────────────────────────────┐
  │   Patient selects image  (max 10MB, JPEG/PNG/PDF/HEIC)          │
  │   File validated client-side (type + size check)                │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  POST /api/upload/sign
              │  { consultationId, fileName, contentType, fileSize }
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Media Service (server side)                                   │
  │                                                                 │
  │   1. Verify JWT: user is participant in this consultation        │
  │   2. Verify file type is in allowlist                           │
  │   3. Verify file size ≤ 10MB                                    │
  │   4. Generate S3 key:                                           │
  │      patient-uploads/{patientId}/{consultationId}/{uuid}.jpg    │
  │   5. Create pre-signed S3 PUT URL  (expires in 10 minutes)      │
  │   6. Create consultation_attachments row (status: "pending")    │
  │   7. Return { uploadUrl, fileId }                               │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  PUT {uploadUrl}  ← direct from browser to S3
              │  (no backend proxy — faster, cheaper)
              ▼
  ┌──────────────────────────────────────────────────────────────┐
  │   AWS S3  (private bucket, me-south-1)                        │
  │   File stored with server-side encryption (AES-256)           │
  └──────────────────────────────────────────────────────────────┘
              │
              │  POST /api/upload/confirm  { fileId }
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Media Service                                                 │
  │                                                                 │
  │   1. Verify file exists in S3  (HEAD request)                   │
  │   2. Enqueue: virus-scan job  (BullMQ → Redis)                  │
  │   3. Update attachment: status = "scanning"                     │
  └─────────────────────────────────────────────────────────────────┘
              │
              │  Virus scanner worker processes job
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   ClamAV virus scan worker                                      │
  │                                                                 │
  │   Downloads file from S3 (temporary)                            │
  │   Runs ClamAV scan                                              │
  └─────────────────────────────────────────────────────────────────┘
              │
       ┌──────┴──────────────────┐
       │                         │
       ▼                         ▼
  CLEAN                     INFECTED
       │                         │
       ▼                         ▼
  Strip EXIF from image     Delete from S3 immediately
  Resize to 2048px max      Update attachment: status = "rejected"
  Store optimised copy      Notify user: "File upload rejected"
  Update: status = "available"   Write security audit log
       │
       ▼
  File visible in
  consultation view
  (accessible via signed
   URL, 1-hour expiry)
```

---

## 10. Notification Flow

```
  ─── TRIGGER EVENTS ──────────────────────────────────────────────

  Event A: Patient joins queue    (consultation status → "pending")
  Event B: Doctor claims patient  (consultation status → "claimed")
  Event C: Consultation complete  (consultation status → "completed")
  Event D: Prescription ready     (prescriptions row created)
  Event E: Appointment tomorrow   (scheduler cron job)

  ─────────────────────────────────────────────────────────────────

  Any service fires event  →  Enqueues notification job in Redis
              │
              ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │   Notification Service  (BullMQ worker)                         │
  │                                                                 │
  │   Reads job from queue:                                         │
  │   { userId, event, channels: ["email","sms","push","realtime"] }│
  └─────────────────────────────────────────────────────────────────┘
              │
       ┌──────┴──────────────────────────────────┐
       │              │              │            │
       ▼              ▼              ▼            ▼
  ┌─────────┐  ┌──────────┐  ┌──────────────┐  ┌──────────────┐
  │  EMAIL  │  │   SMS    │  │  WEB PUSH    │  │  REALTIME    │
  │         │  │          │  │  (PWA)       │  │              │
  │ Resend  │  │ Unifonic │  │ Web Push API │  │ realtime-    │
  │ API     │  │ API      │  │ VAPID keys   │  │ service      │
  │         │  │          │  │              │  │ (WebSocket)  │
  │ EN + AR │  │ EN + AR  │  │ Desktop ✓    │  │              │
  │ templ.  │  │ +971     │  │ Android ✓    │  │ Redis        │
  │         │  │          │  │ iOS* ✓       │  │ Pub/Sub      │
  └─────────┘  └──────────┘  └──────────────┘  └──────────────┘
                              * iOS: requires PWA
                                installed to home screen
                              SMS = fallback for all iOS users
  ─────────────────────────────────────────────────────────────────

  REALTIME DETAIL  (doctor dashboard / patient waiting room)

  Client browser            realtime-service         Redis
       │                      (Node.js ws)           Pub/Sub
       │                           │                    │
       │  WS connect +             │                    │
       │  subscribe:               │                    │
       │  "rt:consultation:{id}"   │                    │
       │ ────────────────────────► │                    │
       │                           │  SUBSCRIBE         │
       │                           │ ─────────────────► │
       │                           │                    │
  consultation-service             │   PUBLISH event    │
  updates DB row          ─────────────────────────────►│
  → publishes to Redis             │                    │
                                   │ ◄── push event ── │
                                   │  { status: "claimed",
                                   │    doctor: {...} }
       │ ◄────────────────────── │
       │  WS message received      │
       │                           │
  UI updates immediately
  (no polling needed)
```

---

## 11. Data Storage Map

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                WHERE EACH TYPE OF DATA LIVES                    │
  └─────────────────────────────────────────────────────────────────┘

  POSTGRESQL (AWS RDS, me-south-1, encrypted at rest)
  ┌───────────────────────────────────────────────────────────────┐
  │                                                               │
  │  profiles              — patient identity, contact details    │
  │  doctor_profiles       — license, specialisation, is_verified │
  │  user_roles            — patient / doctor / admin             │
  │  auth_sessions         — active sessions per device           │
  │  consultations         — booking, status, payment, room_url   │
  │  patient_journal_entries — clinical notes (APPEND ONLY)       │
  │  prescriptions         — structured drug orders               │
  │  consultation_attachments — file metadata (key, scan_status)  │
  │  payments              — payment records, gateway refs        │
  │  appointment_slots     — scheduled slots per doctor           │
  │  patient_insurance     — insurance policy details             │
  │  consent_records       — versioned consent tracking           │
  │  data_subject_requests — PDPL access/deletion requests        │
  │  audit_log             — IMMUTABLE, every read/write logged    │
  │                                                               │
  │  Retention: patient health data minimum 10 years (UAE law)    │
  └───────────────────────────────────────────────────────────────┘

  AWS S3 (me-south-1, private bucket, AES-256 encryption)
  ┌───────────────────────────────────────────────────────────────┐
  │                                                               │
  │  patient-uploads/     — symptom images, documents sent during │
  │                         consultation  (EXIF stripped)         │
  │  prescriptions/       — PDF prescriptions  (doctor-signed)    │
  │  visit-summaries/     — PDF visit summaries                   │
  │  invoices/            — PDF invoices (EN + AR)                │
  │  doctor-documents/    — license certificates, ID docs         │
  │  consultation-recordings/ — opt-in only, encrypted, TTL set   │
  │                                                               │
  │  Access: pre-signed URLs only (1-hour expiry)                 │
  │  No public access on any bucket                               │
  └───────────────────────────────────────────────────────────────┘

  REDIS (Upstash / ElastiCache)
  ┌───────────────────────────────────────────────────────────────┐
  │                                                               │
  │  sessions:*          — session validation cache  (15 min TTL) │
  │  rate_limit:*        — per-IP, per-user rate counters         │
  │  idempotency:*       — payment dedup keys  (24h TTL)          │
  │  queue:email         — BullMQ email send jobs                 │
  │  queue:sms           — BullMQ SMS send jobs                   │
  │  queue:virus-scan    — BullMQ file scan jobs                  │
  │  queue:pdf-gen       — BullMQ PDF generation jobs             │
  │  doctor_avail:*      — doctor availability cache  (30s TTL)   │
  └───────────────────────────────────────────────────────────────┘

  BROWSER (client — intentionally minimal)
  ┌───────────────────────────────────────────────────────────────┐
  │                                                               │
  │  httpOnly cookie     — access_token + refresh_token ONLY      │
  │  In-memory (React)   — booking draft (never persisted)        │
  │  NO localStorage     — no tokens, no PHI ever in localStorage │
  │  NO sessionStorage   — patient data cleared on tab close      │
  └───────────────────────────────────────────────────────────────┘
```

---

## 12. Infrastructure & Containers

```
  ┌─────────────────────────────────────────────────────────────────┐
  │   AWS EKS (Kubernetes)  —  Region: me-south-1 (Bahrain)        │
  │                                                                 │
  │   Namespace: docnow-prod                                        │
  │   ─────────────────────────────────────────────────────────    │
  │                                                                 │
  │   ┌──────────────────────────────────────────────────────┐     │
  │   │   INGRESS (AWS ALB + Cloudflare)                     │     │
  │   │   docnow.ae  →  routes to Next.js                    │     │
  │   │   api.docnow.ae  →  routes to API services           │     │
  │   └──────────────────────────────────────────────────────┘     │
  │                │                        │                       │
  │                ▼                        ▼                       │
  │   ┌────────────────────┐   ┌────────────────────────────────┐  │
  │   │   NEXT.JS          │   │   API GATEWAY (Kong)           │  │
  │   │   Deployment       │   │   rate limit · JWT check       │  │
  │   │   Replicas: 3      │   │   route to correct service     │  │
  │   │   Port: 3000       │   └────────────────────────────────┘  │
  │   └────────────────────┘                │                       │
  │                                         │                       │
  │         ┌───────────────────────────────┤                       │
  │         │               │               │                       │
  │         ▼               ▼               ▼                       │
  │   ┌──────────┐  ┌──────────────┐  ┌──────────────┐            │
  │   │  auth-   │  │consultation- │  │  payment-    │            │
  │   │  service │  │  service     │  │  service     │            │
  │   │  x2 pods │  │  x3 pods     │  │  x2 pods     │            │
  │   └──────────┘  └──────────────┘  └──────────────┘            │
  │   ┌──────────┐  ┌──────────────┐  ┌──────────────┐            │
  │   │  doctor- │  │  medical-    │  │notification- │            │
  │   │  service │  │  records-svc │  │  service     │            │
  │   │  x2 pods │  │  x2 pods     │  │  x2 pods     │            │
  │   └──────────┘  └──────────────┘  └──────────────┘            │
  │   ┌──────────┐  ┌──────────────┐  ┌──────────────┐            │
  │   │  media-  │  │  admin-      │  │  realtime-   │            │
  │   │  service │  │  service     │  │  service     │            │
  │   │  x2 pods │  │  x1 pod      │  │  x2 pods     │            │
  │   └──────────┘  └──────────────┘  └──────────────┘            │
  │                                   WebSocket server             │
  │                                   Redis Pub/Sub subscriber     │
  │                                                                 │
  │   ─── MANAGED SERVICES (outside cluster) ───────────────────   │
  │                                                                 │
  │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
  │   │  AWS RDS     │  │  AWS         │  │  AWS S3      │        │
  │   │  PostgreSQL  │  │  ElastiCache │  │  (buckets)   │        │
  │   │  Multi-AZ    │  │  Redis       │  │              │        │
  │   │  me-south-1  │  │  me-south-1  │  │  me-south-1  │        │
  │   └──────────────┘  └──────────────┘  └──────────────┘        │
  └─────────────────────────────────────────────────────────────────┘

  CI / CD PIPELINE
  ─────────────────────────────────────────────────────────────────

  Developer pushes code
        │
        ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  GitHub Actions  (Pull Request)                                 │
  │                                                                 │
  │  1. TypeScript type check  +  ESLint                            │
  │  2. Unit tests  (Vitest)                                        │
  │  3. Integration tests  (test DB in GitHub Actions runner)       │
  │  4. Security scan  (Snyk · Trivy for Docker images)             │
  │  5. Build Docker image  →  push to AWS ECR                      │
  │  6. Deploy to staging namespace                                 │
  │  7. Smoke tests run against staging                             │
  └─────────────────────────────────────────────────────────────────┘
        │
        │  PR approved + merged to main
        ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  GitHub Actions  (main branch — production deploy)              │
  │                                                                 │
  │  1. All checks pass                                             │
  │  2. Run DB migrations  (Drizzle — K8s Job, runs before pods)    │
  │  3. Blue/Green deploy:                                          │
  │     - Spin up new pods with new image                           │
  │     - Health checks pass  →  shift traffic                      │
  │     - Old pods drain (30s) and terminate                        │
  │  4. Notify Slack: "docnow.ae deployed v1.2.3"                  │
  └─────────────────────────────────────────────────────────────────┘
```

---

## 13. UAE Compliance Flow

```
  PATIENT REGISTRATION — IDENTITY VERIFICATION
  ─────────────────────────────────────────────────────────────────

  Patient self-enters details             UAE Pass OAuth path
         │                                      │
         │  Emirates ID or Passport             │  Returns verified:
         │  (manual entry)                      │  name, DOB,
         │                                      │  Emirates ID number
         ▼                                      ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Profile stored with:                                        │
  │  identification_type, emirates_id / passport_number          │
  │  trust_level: "self_declared" OR "uaepass_verified"          │
  └──────────────────────────────────────────────────────────────┘

  ─────────────────────────────────────────────────────────────────
  DOCTOR LICENSE VERIFICATION
  ─────────────────────────────────────────────────────────────────

  Doctor submits: license_number  +  upload license certificate
        │
        │  Doctor Service calls DHA / MOH Registry API
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  DHA Registry API                                            │
  │  GET /practitioners/{licenseNumber}                          │
  └──────────────────────────────────────────────────────────────┘
        │
  ┌─────┴──────────────────────┐
  │                            │
  ▼                            ▼
  API: license is active   API: not found / expired
  Specialisation confirmed      │
        │                       ▼
        │                  Queue for manual admin review
        │                  Admin can approve / reject
        │                  with rejection reason stored
        ▼
  doctor_profiles.is_verified = TRUE
  doctor_profiles.verified_via = "dha_api" or "admin_manual"
  Notify doctor: "You can now accept patients"

  ─────────────────────────────────────────────────────────────────
  CONSENT COLLECTION  (every consultation)
  ─────────────────────────────────────────────────────────────────

  At start of booking:
        │
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Patient must check all three:                               │
  │                                                              │
  │  ☑ I consent to telehealth consultation                     │
  │    [policy version: 2024-01-v1]                              │
  │                                                              │
  │  ☑ I consent to processing of my health data                │
  │    [UAE PDPL compliant — policy version: 2024-01-v1]         │
  │                                                              │
  │  ☑ This is NOT a medical emergency                           │
  │    (For emergencies: call 998)                               │
  └──────────────────────────────────────────────────────────────┘
        │
        │  Stored in consent_records table:
        │  { user_id, type, policy_version, ip_address, timestamp }
        ▼
  Consultation allowed to proceed

  ─────────────────────────────────────────────────────────────────
  PDPL — DATA SUBJECT RIGHTS  (patient requests their data)
  ─────────────────────────────────────────────────────────────────

  Patient visits  /my-account/data-rights
        │
        │  Submits: "I want to delete my account"
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  data_subject_requests row created                           │
  │  { type: "deletion", status: "pending" }                     │
  └──────────────────────────────────────────────────────────────┘
        │
        │  Admin Service picks up request
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Admin reviews request                                       │
  │                                                              │
  │  Can we delete?                                              │
  │  ─────────────────────────────────────────────────────────  │
  │  Active consultations?  →  NO  →  can proceed                │
  │  Outstanding prescriptions that may be in use?               │
  │  Legal hold from DHA audit? → must retain, explain to user   │
  └──────────────────────────────────────────────────────────────┘
        │
        ▼
  On approval:
  - Anonymise PII  (name, phone, ID → "DELETED_USER")
  - Delete S3 files  (patient uploads, non-clinical)
  - Retain clinical records  (required by UAE medical records law)
  - Delete auth account
  - Set status = "fulfilled"
  - Email patient: confirmation of deletion
  - Target: within 30 days  (UAE PDPL requirement)
```

---

## Summary: Request lifecycle for one patient consultation

```
  Browser                Next.js           API Services         External
  ───────                ───────           ────────────         ────────

  Open docnow.ae ──────► SSG page loads
                         (static, cached
                          on Cloudflare)

  Click "Book now" ────► /book/reason
  Fill in details ─────► /book/details
  Confirm & pay ───────► /api/payments ──► Payment Svc ───────► Telr API
                                           Creates consult
                         Webhook ◄────────────────────────────── Telr
                         /api/webhooks/
                         payment

                         Consultation ──► BullMQ job:
                         status=pending   notify doctor
                                         send SMS patient

  /waiting-room ───────► SSR page        WS connect  ◄──────── realtime-
                         (queue position) realtime-svc           service
                                          subscribes             (Redis
                                                                 Pub/Sub)

  Doctor claims ──────────────────────── Consult Svc
  patient                                RPC: claim()
                                         → publish to Redis

  Realtime push ◄─────────────────────── realtime-svc
  "Dr. Ahmed ready"                      (WS message)

  Click "Join call" ───► /api/call/join ► Consult Svc ───────► Daily.co
                         Returns token                           API

  Video call ──────────────────────────────────────── WebRTC ──► Daily.co
  (60 min max)                                                   TURN/STUN

  Call ends ───────────► /api/call/end ► Consult Svc ───────► Daily.co
                                         Delete room

  Doctor completes ────► /api/consults ► Medical Rec Svc
  post-visit form        /:id/complete   Write journal
                                         Generate PDF ─────────► AWS S3
                                         Queue email

  Patient sees ────────► /my-visits     Medical Rec Svc
  visit + prescription   SSR page       Read journal
                                        Pre-signed URL ◄──────── AWS S3
                                        for PDF download
```
