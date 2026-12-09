# DocNow — Architecture Documentation

Architecture, data flow diagrams, and technical decisions for the DocNow UAE digital healthcare platform.

## Documents

| File | Description | Audience |
|---|---|---|
| [PLATFORM_DECISION.md](./PLATFORM_DECISION.md) | PWA vs Native vs Capacitor — comparison table, UAE market analysis, recommendation, open questions. **Share this with the team for the platform decision.** | Whole team |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Full system architecture — stack decisions, clean architecture layers, auth, data storage, payments, UAE compliance, containerization, CI/CD, migration plan | Engineering |
| [ARCHITECTURE_DIAGRAMS.md](./ARCHITECTURE_DIAGRAMS.md) | ASCII flow diagrams — system overview, auth flows, booking flow, video call, payment, file upload, notifications, infrastructure, UAE compliance | Engineering |

## Quick reference

- **Frontend:** Next.js (App Router, TypeScript) — web app for desktop + mobile browser
- **Backend:** Node.js microservices (Hono), TypeScript
- **Database:** PostgreSQL on AWS RDS `me-south-1` (Bahrain — UAE data residency)
- **File storage:** AWS S3 `me-south-1` (private buckets, pre-signed URLs)
- **Video:** Daily.co (adapter pattern — swappable)
- **Payments:** Telr (AED/UAE) + Stripe (international)
- **Auth:** httpOnly cookies, short-lived JWT, UAE Pass OIDC
- **Infra:** Docker + Kubernetes (EKS), Terraform, GitHub Actions CI/CD
- **Compliance:** DHA/MOH license verification, UAE PDPL, UAE VAT-exempt invoicing

## Related

- Mock-up / prototype: `https://github.com/Halle1235/docnowmock`
