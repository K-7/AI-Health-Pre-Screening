# AI Health Pre-Screening — System Design

## 1. Architecture Overview

The system follows a **Cloud-First Microservices** architecture. A Flutter-based cross-platform app communicates with backend microservices through an API Gateway. Each service is independently deployable and scalable.

```
┌─────────────────────────────────────────────────────────────────┐
│                        Flutter App                              │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐  │
│  │  Patient Mode   │  │  Nurse Mode    │  │ Doctor Dashboard │  │
│  └───────┬────────┘  └───────┬────────┘  └────────┬─────────┘  │
└──────────┼───────────────────┼────────────────────┼─────────────┘
           │                   │                    │
           ▼                   ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                   API Gateway (Kong / Nginx)                    │
│            Authentication · Rate Limiting · Routing             │
└──────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
 ┌──────────┐ ┌──────────┐ ┌────────┐ ┌────────┐ ┌────────────┐
 │   Auth   │ │Screening │ │Clinical│ │Notifi- │ │   ABDM     │
 │ Service  │ │ Service  │ │Decision│ │cation  │ │  Bridge    │
 │          │ │  (LLM)   │ │Service │ │Service │ │  Service   │
 └────┬─────┘ └────┬─────┘ └───┬────┘ └───┬────┘ └─────┬──────┘
      │            │           │           │            │
      ▼            ▼           ▼           ▼            ▼
 ┌─────────────────────────────────────────────────────────────┐
 │                     Data Layer                               │
 │  PostgreSQL (primary)  ·  Redis (cache/sessions)  ·  S3     │
 └─────────────────────────────────────────────────────────────┘
```

## 2. Microservices

### 2.1 Auth Service

**Responsibility**: User identity, authentication, and authorization.

| Aspect | Detail |
|--------|--------|
| **Authentication** | Phone + OTP (via SMS gateway), ABHA ID verification |
| **Authorization** | Role-based access control (Patient, Nurse, Doctor, Admin) |
| **Sessions** | JWT tokens stored in Redis, short-lived access + long-lived refresh tokens |
| **Tech** | Node.js / Express or Python FastAPI |

**Key APIs**:
- `POST /auth/otp/request` — send OTP to phone number
- `POST /auth/otp/verify` — verify OTP, return JWT
- `POST /auth/abha/link` — link ABHA ID to user account
- `GET /auth/user/profile` — get user profile and role
- `PUT /auth/user/role` — assign/update role (admin only)

### 2.2 Screening Service

**Responsibility**: Voice-based symptom collection and vitals capture via LLM-powered conversation.

| Aspect | Detail |
|--------|--------|
| **Voice Input** | Speech-to-Text (Google Cloud Speech / Azure Speech) |
| **Conversation Engine** | LLM (Claude / GPT / open-source medical model) with structured prompts |
| **Symptom Extraction** | LLM extracts structured symptom data, maps to ICD-10/SNOMED-CT codes |
| **Vitals Validation** | Rule-based validation against clinically plausible ranges |
| **Tech** | Python FastAPI |

**Key APIs**:
- `POST /screening/session/start` — start a new screening session (patient or nurse mode)
- `POST /screening/session/{id}/voice` — submit voice audio chunk, receive transcription + AI response
- `POST /screening/session/{id}/text` — text fallback input
- `POST /screening/session/{id}/vitals` — submit vitals data
- `GET /screening/session/{id}/summary` — get structured screening summary
- `POST /screening/session/{id}/confirm` — patient/nurse confirms the summary

**Conversation Flow**:
```
Start Session
    │
    ▼
Greeting & Mode Detection (patient self-service / nurse-assisted)
    │
    ▼
Chief Complaint ──► "What brings you in today?"
    │
    ▼
Symptom Deep-Dive ──► Duration, severity, onset, associated symptoms
    │
    ▼
Medical History ──► Existing conditions, allergies, current medications
    │
    ▼
Vitals Prompt ──► Guide vitals entry (or auto-receive from nurse mode)
    │
    ▼
Summary & Confirmation ──► Display structured summary, confirm with user
    │
    ▼
Submit to Clinical Decision Service
```

### 2.3 Clinical Decision Service

**Responsibility**: Risk assessment, lab recommendations, and care plan generation.

| Aspect | Detail |
|--------|--------|
| **Risk Engine** | LLM analyzes symptoms + vitals → risk tier (Low/Medium/High/Emergency) with reasoning |
| **Lab Recommender** | LLM suggests labs based on differential diagnosis with clinical justification |
| **Care Plan Generator** | LLM synthesizes all data → medications, dosage, follow-up, lifestyle advice |
| **Safety Layer** | All outputs tagged as "AI-suggested", require doctor approval |
| **Tech** | Python FastAPI |

**Key APIs**:
- `POST /clinical/assess` — submit screening data, receive risk assessment
- `GET /clinical/assessment/{id}` — get risk assessment details
- `POST /clinical/labs/recommend` — generate lab recommendations
- `POST /clinical/labs/{id}/results` — submit lab results
- `POST /clinical/careplan/generate` — generate care plan from all available data
- `GET /clinical/careplan/{id}` — get care plan details

**Risk Categorization Logic**:
```
Input: symptoms[] + vitals{} + medical_history{}
    │
    ▼
LLM Analysis with Clinical Prompt
    │
    ├── Emergency: Life-threatening indicators
    │   (chest pain + abnormal vitals, severe breathing difficulty,
    │    stroke symptoms, very high/low BP, very high fever + altered consciousness)
    │   → Immediate doctor alert, bypass queue
    │
    ├── High: Significant clinical concern
    │   (multiple abnormal vitals, high fever with severe symptoms,
    │    concerning symptom combinations)
    │   → Priority queue placement
    │
    ├── Medium: Moderate concern, needs evaluation
    │   (single abnormal vital, persistent symptoms, chronic condition flare-up)
    │   → Standard queue placement
    │
    └── Low: Minor concern
        (mild symptoms, all vitals normal, common ailments)
        → Standard queue placement
```

### 2.4 Doctor Review Service

**Responsibility**: Review queue management for doctor approvals.

| Aspect | Detail |
|--------|--------|
| **Queue Management** | Priority-sorted queue (Emergency > High > Medium > Low) |
| **Review Actions** | Approve / Modify / Reject for lab prescriptions and care plans |
| **Tracking** | Turnaround time monitoring, SLA alerts for pending items |
| **Tech** | Python FastAPI or Node.js |

**Key APIs**:
- `GET /review/queue` — get pending review items (filtered by doctor, priority, type)
- `GET /review/item/{id}` — get full review item with patient context
- `POST /review/item/{id}/approve` — approve as-is
- `POST /review/item/{id}/modify` — approve with modifications
- `POST /review/item/{id}/reject` — reject with reason
- `GET /review/patient/{id}/history` — get full patient history for context
- `GET /review/stats` — review turnaround stats and pending counts

### 2.5 Notification Service

**Responsibility**: Medication reminders, doctor alerts, and patient notifications.

| Aspect | Detail |
|--------|--------|
| **Push Notifications** | Firebase Cloud Messaging (FCM) for Flutter app |
| **SMS** | SMS gateway (e.g., Twilio, MSG91 for India) |
| **Medication Reminders** | Scheduled jobs based on care plan medication schedule |
| **Escalation** | Alert nurse/doctor on repeated missed medications |
| **Tech** | Node.js with Bull/BullMQ for job scheduling |

**Key APIs**:
- `POST /notifications/reminder/schedule` — schedule medication reminders from care plan
- `POST /notifications/reminder/{id}/confirm` — patient confirms medication intake
- `POST /notifications/alert/doctor` — send emergency alert to doctor
- `GET /notifications/patient/{id}` — get notification history for patient

### 2.6 ABDM Bridge Service

**Responsibility**: Integration with ABDM ecosystem (Ayushman Bharat Digital Mission).

| Aspect | Detail |
|--------|--------|
| **HIP Registration** | Register as Health Information Provider |
| **ABHA Verification** | Verify and link ABHA IDs via ABDM APIs |
| **Data Push** | Push health records (FHIR R4) to ABDM Health Information Exchange |
| **Consent Management** | Implement ABDM consent framework for data sharing |
| **Data Pull** | Pull patient records from ABDM (with consent) |
| **Tech** | Python FastAPI with FHIR libraries (fhir.resources) |

**Key APIs**:
- `POST /abdm/abha/verify` — verify ABHA ID
- `POST /abdm/records/push` — push health record to ABDM
- `POST /abdm/consent/request` — request patient consent for data access
- `GET /abdm/records/pull/{abha_id}` — pull patient records from ABDM (with consent)

**FHIR Resource Mapping**:

| System Entity | FHIR Resource |
|---------------|---------------|
| Patient | Patient |
| Screening Session | Encounter |
| Symptoms | Condition / Observation |
| Vitals | Observation (vital-signs) |
| Lab Prescriptions | ServiceRequest |
| Lab Results | DiagnosticReport / Observation |
| Care Plan | CarePlan |
| Medications | MedicationRequest |

## 3. Data Model

### 3.1 Core Entities

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│    User       │     │   Screening      │     │  Risk Assessment │
├──────────────┤     │   Session        │     ├──────────────────┤
│ id           │     ├──────────────────┤     │ id               │
│ phone        │     │ id               │     │ session_id (FK)  │
│ abha_id      │◄────│ patient_id (FK)  │────►│ risk_tier        │
│ role         │     │ nurse_id (FK)    │     │ reasoning        │
│ name         │     │ mode             │     │ created_at       │
│ created_at   │     │ status           │     └──────────────────┘
└──────────────┘     │ created_at       │
                     └──────────────────┘
                            │
               ┌────────────┼────────────┐
               ▼            ▼            ▼
    ┌──────────────┐ ┌──────────┐ ┌──────────────┐
    │   Symptom    │ │  Vital   │ │  Conversation│
    ├──────────────┤ ├──────────┤ │  Log         │
    │ id           │ │ id       │ ├──────────────┤
    │ session_id   │ │ session_ │ │ id           │
    │ icd10_code   │ │ id       │ │ session_id   │
    │ snomed_code  │ │ type     │ │ role         │
    │ description  │ │ value    │ │ content      │
    │ severity     │ │ unit     │ │ audio_url    │
    │ duration     │ │ captured │ │ timestamp    │
    └──────────────┘ │ _by     │ └──────────────┘
                     └──────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Lab Prescription │     │   Lab Result     │     │    Care Plan     │
├──────────────────┤     ├──────────────────┤     ├──────────────────┤
│ id               │     │ id               │     │ id               │
│ session_id (FK)  │     │ prescription_    │     │ session_id (FK)  │
│ test_name        │────►│ id (FK)          │     │ diagnosis        │
│ justification    │     │ result_value     │     │ medications[]    │
│ status           │     │ reference_range  │     │ follow_up_date   │
│ reviewed_by (FK) │     │ entered_by (FK)  │     │ lifestyle_advice │
│ review_notes     │     │ entered_at       │     │ status           │
│ reviewed_at      │     └──────────────────┘     │ reviewed_by (FK) │
└──────────────────┘                               │ review_notes     │
                                                   │ reviewed_at      │
┌──────────────────┐                               └──────────────────┘
│ Med Reminder     │
├──────────────────┤
│ id               │
│ careplan_id (FK) │
│ medication_name  │
│ dosage           │
│ schedule_time    │
│ status           │
│ confirmed_at     │
└──────────────────┘
```

### 3.2 Status Enums

| Entity | Statuses |
|--------|----------|
| Screening Session | `in_progress` → `symptoms_collected` → `vitals_collected` → `completed` |
| Lab Prescription | `ai_recommended` → `pending_review` → `approved` / `modified` / `rejected` |
| Lab Result | `pending` → `received` |
| Care Plan | `ai_generated` → `pending_review` → `approved` / `modified` / `rejected` → `delivered` |
| Med Reminder | `scheduled` → `sent` → `confirmed` / `missed` |

### 3.3 Database Choice

| Store | Purpose |
|-------|---------|
| PostgreSQL | Users, sessions, clinical data, care plans, audit logs |
| Redis | Session cache, JWT store, job queues, rate limiting |
| S3 / Blob Storage | Voice recordings, documents, exported reports |

## 4. Flutter App Design

### 4.1 App Structure

```
lib/
├── main.dart
├── app/
│   ├── routes.dart
│   └── theme.dart
├── core/
│   ├── api/                  # API client, interceptors
│   ├── auth/                 # Auth state, token management
│   └── models/               # Shared data models
├── features/
│   ├── auth/                 # Login, OTP verification, ABHA linking
│   ├── screening/
│   │   ├── patient_mode/     # Self-service voice screening
│   │   └── nurse_mode/       # Nurse-assisted screening
│   ├── vitals/               # Vitals entry and validation
│   ├── doctor_dashboard/     # Review queue, approval workflow
│   ├── care_plan/            # Care plan view for patients
│   ├── reminders/            # Medication reminder management
│   └── profile/              # User profile, health history
└── shared/
    ├── widgets/              # Reusable UI components
    └── utils/                # Helpers, formatters
```

### 4.2 Key Screens

| Screen | Role | Description |
|--------|------|-------------|
| Login | All | Phone + OTP login, ABHA linking option |
| Home (Patient) | Patient | Start screening, view care plans, medication reminders |
| Voice Screening | Patient | Voice conversation interface with transcript display |
| Home (Nurse) | Nurse | Patient queue, start nurse-assisted screening |
| Nurse Screening | Nurse | Guided interview + vitals entry form |
| Doctor Dashboard | Doctor | Review queue with priority sorting and filters |
| Review Detail | Doctor | Full patient context + AI recommendation + approve/modify/reject |
| Care Plan View | Patient | Finalized care plan with medications and follow-ups |
| Medication Reminders | Patient | List of scheduled reminders, confirm intake |
| Health History | Patient | Past screenings, care plans, lab results |

### 4.3 Voice Interface

```
┌─────────────────────────────┐
│     AI Health Assistant      │
│                              │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │   Conversation        │  │
│  │   Transcript          │  │
│  │   (scrollable)        │  │
│  │                       │  │
│  │  AI: What brings you  │  │
│  │      in today?        │  │
│  │                       │  │
│  │  You: I've had a      │  │
│  │       headache for    │  │
│  │       3 days...       │  │
│  │                       │  │
│  └───────────────────────┘  │
│                              │
│  ┌───────────────────────┐  │
│  │ Extracted so far:     │  │
│  │ • Headache (3 days)   │  │
│  │ • Moderate severity   │  │
│  └───────────────────────┘  │
│                              │
│      [ Hold to Speak ]       │
│     [Type instead]           │
└─────────────────────────────┘
```

## 5. LLM Integration Design

### 5.1 Prompt Architecture

The LLM is used in three distinct contexts, each with a specialized system prompt:

**Symptom Collection Prompt**:
- Role: empathetic clinical interviewer
- Instructions: ask one question at a time, cover chief complaint → duration → severity → associated symptoms → history
- Output: structured JSON with extracted symptoms alongside conversational response
- Guardrails: never diagnose, never prescribe, always refer to doctor

**Risk Assessment Prompt**:
- Input: structured symptoms + vitals
- Output: risk tier + reasoning + differential diagnosis candidates
- Instructions: follow established clinical triage protocols, err on the side of caution

**Care Plan Generation Prompt**:
- Input: symptoms + vitals + risk assessment + lab results
- Output: structured care plan (diagnosis, medications, follow-up, lifestyle advice)
- Instructions: generate evidence-based recommendations, include dosage guidelines from standard formularies

### 5.2 LLM Safety Guardrails

- All LLM outputs pass through a validation layer before reaching any user
- Medication recommendations are cross-checked against a drug interaction database
- Dosage values are validated against standard ranges
- Emergency keywords in patient speech trigger immediate escalation regardless of LLM output
- Every LLM call is logged (input + output + latency) for audit and improvement

## 6. ABDM Integration Design

### 6.1 Integration Architecture

```
┌─────────────┐         ┌──────────────┐         ┌──────────────┐
│  ABDM Bridge │────────►│  ABDM Gateway │────────►│  ABDM Cloud  │
│  Service     │◄────────│  (NHA)       │◄────────│  (HIE/CM)    │
└──────┬──────┘         └──────────────┘         └──────────────┘
       │
       │  FHIR R4
       │
       ▼
┌──────────────┐
│  Internal    │
│  Services    │
└──────────────┘
```

### 6.2 Key ABDM Flows

**Health Record Push (after care plan approval)**:
1. Doctor approves care plan → event triggers ABDM Bridge
2. Bridge converts internal data → FHIR R4 Bundle (Patient, Encounter, Conditions, Observations, CarePlan, MedicationRequests)
3. Bridge pushes bundle to ABDM Health Information Exchange
4. ABDM links records to patient's ABHA ID

**Patient Record Pull (during screening)**:
1. Patient consents to data pull via ABDM consent framework
2. Bridge requests records from ABDM linked to patient's ABHA ID
3. Retrieved records (past conditions, medications, allergies) are fed into Clinical Decision Service for context

### 6.3 Consent Management

- ABDM requires explicit patient consent for every data share
- Consent artifacts are stored with expiry dates
- Patients can revoke consent at any time via the app
- Consent status is checked before every data push/pull operation

## 7. Infrastructure & Deployment

### 7.1 Cloud Infrastructure

| Component | Technology |
|-----------|-----------|
| **Cloud Provider** | AWS (Mumbai region) or Azure (Central India) — Indian data centers for DPDPA compliance |
| **Container Orchestration** | Kubernetes (EKS/AKS) |
| **API Gateway** | Kong or AWS API Gateway |
| **Database** | Amazon RDS PostgreSQL / Azure Database for PostgreSQL |
| **Cache** | Amazon ElastiCache Redis / Azure Cache for Redis |
| **Object Storage** | S3 / Azure Blob Storage (voice recordings, documents) |
| **Message Queue** | RabbitMQ or Amazon SQS (inter-service communication) |
| **LLM Hosting** | API-based (Claude API / Azure OpenAI) or self-hosted open-source model |
| **Speech-to-Text** | Google Cloud Speech-to-Text or Azure Speech Services |
| **SMS Gateway** | MSG91 or Twilio (for OTP and medication reminders) |
| **Push Notifications** | Firebase Cloud Messaging (FCM) |
| **CI/CD** | GitHub Actions → Docker → Kubernetes |
| **Monitoring** | Prometheus + Grafana (metrics), ELK Stack (logs) |

### 7.2 Deployment Topology

```
┌─────────────────────────────────────────────┐
│             Kubernetes Cluster               │
│                                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │  Auth    │ │Screening│ │Clinical │       │
│  │ (2 pods) │ │(3 pods) │ │(2 pods) │       │
│  └─────────┘ └─────────┘ └─────────┘       │
│                                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Doctor  │ │ Notif.  │ │  ABDM   │       │
│  │ Review  │ │(2 pods) │ │ Bridge  │       │
│  │(2 pods) │ └─────────┘ │(2 pods) │       │
│  └─────────┘              └─────────┘       │
│                                              │
│  ┌──────────────────────────────────┐       │
│  │        Ingress Controller         │       │
│  └──────────────────────────────────┘       │
└─────────────────────────────────────────────┘
         │              │              │
         ▼              ▼              ▼
    PostgreSQL       Redis         S3/Blob
    (Primary +     (Cluster)      Storage
     Read Replica)
```

## 8. Security Design

### 8.1 Authentication & Authorization Flow

```
Client → API Gateway → JWT Validation → Service
                           │
                           ▼
                     Token contains:
                     - user_id
                     - role (patient/nurse/doctor/admin)
                     - hospital_id
                     - permissions[]
```

### 8.2 Data Protection

| Layer | Measure |
|-------|---------|
| **Network** | TLS 1.2+ for all communication, VPC isolation for services |
| **Application** | JWT with short expiry (15 min access, 7 day refresh), RBAC on every endpoint |
| **Database** | AES-256 encryption at rest, field-level encryption for sensitive PHI |
| **Storage** | Encrypted S3 buckets for voice recordings, pre-signed URLs with expiry |
| **Audit** | Every data access logged with user, timestamp, action, and resource |
| **Compliance** | Automated PHI detection in logs, data retention policies, consent records |

### 8.3 Voice Data Handling

- Voice recordings are encrypted immediately upon capture
- Stored in encrypted object storage with access-controlled pre-signed URLs
- Retention period configurable per hospital policy (default: 90 days)
- Patient can request deletion of voice recordings at any time
- Voice data is never used for model training without explicit separate consent

## 9. Inter-Service Communication

### 9.1 Synchronous (REST)

Used for: real-time request-response (e.g., screening session interactions, doctor review actions).

### 9.2 Asynchronous (Message Queue)

Used for: event-driven workflows that don't need immediate response.

| Event | Producer | Consumer | Queue |
|-------|----------|----------|-------|
| `screening.completed` | Screening Service | Clinical Decision Service | `clinical-assessment` |
| `risk.assessed` | Clinical Decision Service | Doctor Review Service, Notification Service | `review-queue` |
| `review.approved` | Doctor Review Service | Notification Service, ABDM Bridge | `post-review` |
| `careplan.approved` | Doctor Review Service | Notification Service, ABDM Bridge | `post-review` |
| `lab.results.received` | Clinical Decision Service | Clinical Decision Service (care plan gen) | `lab-processing` |
| `medication.missed` | Notification Service | Notification Service (escalation) | `escalation` |

### 9.3 Voice Conversation WebSocket

For real-time voice interaction, a WebSocket connection handles streaming audio:

```
wss://api/v1/voice/conversation

Client → Server: binary audio frames (Opus encoded)
Server → Client: JSON { "transcript": "...", "response_text": "...", "extracted_symptoms": [...] }
```

## 10. Monitoring & Observability

| Aspect | Tool | Purpose |
|--------|------|---------|
| **Metrics** | Prometheus + Grafana | Service health, latency, error rates, queue depth |
| **Logs** | ELK Stack (Elasticsearch, Logstash, Kibana) | Centralized logging, audit trail search |
| **Tracing** | Jaeger / OpenTelemetry | Distributed request tracing across services |
| **Alerts** | Grafana Alerts / PagerDuty | Emergency case escalation failures, service downtime, queue backlog |
| **AI Monitoring** | Custom dashboard | LLM response quality, hallucination detection, latency tracking |

## 11. Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| **Mobile App** | Flutter (Android + iOS) |
| **Backend** | Python FastAPI (Screening, Clinical, ABDM) · Node.js (Auth, Notifications, Doctor Review) |
| **LLM** | Claude API / Azure OpenAI for conversation, risk assessment, care plan generation |
| **Speech** | Google Cloud Speech-to-Text / Azure Speech Services |
| **Database** | PostgreSQL (primary) |
| **Cache / Queue** | Redis + Bull/BullMQ + RabbitMQ |
| **FHIR** | fhir.resources (Python FHIR R4 library) |
| **SMS** | MSG91 / Twilio |
| **Push** | Firebase Cloud Messaging |
| **DevOps** | Docker · Kubernetes · GitHub Actions |
| **Monitoring** | Prometheus · Grafana · ELK · Jaeger |
