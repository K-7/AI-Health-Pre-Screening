# AI Health Pre-Screening

A voice-based AI health pre-screening system for Indian government hospitals. The system reduces clinical errors and saves doctors' time by automating patient symptom collection, vitals capture, risk assessment, lab recommendations, and care plan generation — all with mandatory doctor review before reaching the patient.

## Problem Statement

In Indian government hospitals, especially those with a high ratio of interns to senior doctors, clinical errors are common due to time pressure and inexperience. This system acts as an AI-powered clinical decision support tool that:

- Conducts structured patient interviews via voice (LLM-powered)
- Captures and validates vitals
- Assesses risk levels and categorizes patients by severity
- Recommends lab tests with clinical justification
- Generates care plans for doctor review
- Sends medication reminders to patients
- Integrates with ABDM (Ayushman Bharat Digital Mission)

## Core Workflow

```
Patient Arrives → Registration (ABHA / Phone OTP)
       │
       ▼
Voice Symptom Collection (Patient self-service or Nurse-assisted)
       │
       ▼
Vitals Capture (Nurse-collected or self-reported)
       │
       ▼
AI Risk Assessment → Low / Medium / High / Emergency
       │
       ▼
AI Lab Recommendations → Doctor Review Queue → Approved Labs
       │
       ▼
Lab Results Entered
       │
       ▼
AI Care Plan Generation → Doctor Review Queue → Approved Care Plan
       │
       ▼
Care Plan Delivered to Patient + Medication Reminders Scheduled
       │
       ▼
Records Synced to ABDM (FHIR R4)
```

## Architecture

Cloud-first microservices architecture with a Flutter cross-platform app.

```
Flutter App (Patient / Nurse / Doctor)
       │
       ▼
API Gateway (Kong / Nginx)
       │
       ├── Auth Service
       ├── Screening Service (LLM-powered)
       ├── Clinical Decision Service
       ├── Doctor Review Service
       ├── Notification Service
       └── ABDM Bridge Service
       │
       ▼
PostgreSQL · Redis · S3
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Flutter (Android + iOS) |
| Backend | Python FastAPI, Node.js |
| AI/LLM | Claude API / Azure OpenAI |
| Speech-to-Text | Google Cloud Speech / Azure Speech |
| Database | PostgreSQL |
| Cache & Queues | Redis, RabbitMQ |
| ABDM Integration | FHIR R4 (fhir.resources) |
| Infrastructure | Docker, Kubernetes, AWS/Azure (India region) |
| Monitoring | Prometheus, Grafana, ELK Stack |

## User Roles

| Role | Access |
|------|--------|
| **Patient** | Voice symptom reporting, view care plans, medication reminders |
| **Nurse Practitioner** | Guided patient interviews, vitals entry, patient queue |
| **Doctor** | Review queue dashboard, approve/modify lab prescriptions and care plans |
| **Admin** | Hospital configuration, user management, analytics |

## Compliance

- **HIPAA** — PHI encryption (AES-256 at rest, TLS 1.2+ in transit), audit logs, minimum necessary access
- **DPDPA 2023** — India's data protection law, data localization, consent management, right to erasure
- **ABDM HDMP** — Health data consent framework, ABHA ID integration, FHIR R4 interoperability

## Documentation

- [requirements.md](requirements.md) — Functional and non-functional requirements (42 FRs, 23 NFRs)
- [design.md](design.md) — System design, microservices, data model, API design, infrastructure

## Phase 2 (Planned)

- Local language support (Hindi, Tamil, Telugu, Kannada, Bengali, Marathi) via Bhashini
- Offline mode with data sync
- Bluetooth medical device integration
- Hospital-wide and district-wide health analytics dashboard

## License

TBD
