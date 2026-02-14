# AI Health Pre-Screening (Rural Focus) — System Design

## 1. Architecture Overview

The system follows a **modular, microservices-based architecture** with a voice-first mobile client. It is designed for low-bandwidth environments with offline-first capabilities.

```
┌─────────────────────────────────────────────────────────┐
│                    Mobile Client (Android)               │
│  ┌───────────┐  ┌──────────┐  ┌────────────────────┐   │
│  │ Voice UI  │  │ Offline  │  │ Bluetooth Device   │   │
│  │ Engine    │  │ Cache    │  │ Integration        │   │
│  └─────┬─────┘  └────┬─────┘  └─────────┬──────────┘   │
└────────┼──────────────┼──────────────────┼──────────────┘
         │              │                  │
         ▼              ▼                  ▼
┌─────────────────────────────────────────────────────────┐
│                      API Gateway                         │
│              (Rate Limiting, Auth, Routing)               │
└──────────┬──────────┬──────────┬──────────┬─────────────┘
           │          │          │          │
     ┌─────▼───┐ ┌───▼────┐ ┌──▼───┐ ┌───▼──────┐
     │ Voice   │ │ Triage │ │ PHC  │ │ Reminder │
     │ Service │ │ Engine │ │ Svc  │ │ Service  │
     └─────┬───┘ └───┬────┘ └──┬───┘ └───┬──────┘
           │          │         │          │
           ▼          ▼         ▼          ▼
┌─────────────────────────────────────────────────────────┐
│                   Data Layer                              │
│   PostgreSQL  │  Redis Cache  │  Object Storage          │
└─────────────────────────────────────────────────────────┘
```

## 2. Component Design

### 2.1 Mobile Client

**Technology**: Android (Kotlin) with Jetpack Compose

| Component               | Responsibility                                    |
| ------------------------ | ------------------------------------------------- |
| Voice UI Engine          | Manages mic input, playback, and conversation flow |
| Offline Cache            | SQLite-based local store for offline triage        |
| BLE Device Manager       | Connects to Bluetooth medical peripherals          |
| Sync Manager             | Queues data for upload when connectivity returns   |

**Key Design Decisions**:
- Voice-first: UI is minimal — large buttons for start/stop, visual feedback for listening state.
- Offline triage uses a pre-downloaded decision-tree model (~5 MB).
- Audio is compressed (Opus codec) before transmission to minimize bandwidth.

### 2.2 Voice Service

**Responsibility**: Speech-to-Text (STT) and Text-to-Speech (TTS) in local languages.

```
Audio Input ──► STT Engine ──► Text (local language)
                                     │
                                     ▼
                              Translation Layer
                              (local → English, if needed)
                                     │
                                     ▼
                              Triage Engine
                                     │
                                     ▼
                              Translation Layer
                              (English → local)
                                     │
                                     ▼
Response Text ◄── TTS Engine ◄──────┘
```

**Technology Options**:
| Function     | Primary                         | Fallback             |
| ------------ | ------------------------------- | -------------------- |
| STT          | Google Cloud Speech-to-Text     | Whisper (self-hosted) |
| TTS          | Google Cloud TTS / AI4Bharat    | eSpeak + Piper       |
| Translation  | IndicTrans2 (AI4Bharat)         | Google Translate API  |

**Language Support Strategy**:
- Use **AI4Bharat** models (IndicTrans2, IndicWav2Vec) for Indian language support.
- Maintain language packs that can be downloaded on-device for offline STT/TTS.

### 2.3 Triage Engine

**Responsibility**: Conduct symptom interview, assess risk, and generate recommendations.

**Architecture**: Rule-based decision trees augmented with an LLM for natural conversation.

```
┌──────────────────────────────────────────────┐
│              Triage Engine                     │
│                                               │
│  ┌─────────────────┐  ┌───────────────────┐  │
│  │ Conversation     │  │ Risk Assessment   │  │
│  │ Manager (LLM)    │  │ Engine (Rules)    │  │
│  │                  │  │                   │  │
│  │ - Guides Q&A     │  │ - Fever scoring   │  │
│  │ - Extracts data  │  │ - Diabetes risk   │  │
│  │ - Handles        │  │ - BP risk         │  │
│  │   ambiguity      │  │ - Emergency flags │  │
│  └────────┬─────────┘  └────────┬──────────┘  │
│           │                      │             │
│           ▼                      ▼             │
│  ┌──────────────────────────────────────────┐ │
│  │         Clinical Knowledge Base           │ │
│  │   (Validated symptom-condition mappings)   │ │
│  └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

**Triage Flow**:

1. **Greeting & Language Detection** — Identify user's preferred language.
2. **Vital Collection** — Guide user through vitals one by one.
3. **Symptom Interview** — Ask about chief complaints, duration, severity.
4. **Risk Scoring** — Apply clinical rules to collected data.
5. **Recommendation** — Provide risk level, advice, and PHC suggestion.

**Risk Scoring Rules (Examples)**:

| Condition | Parameter          | Low          | Medium         | High / Emergency     |
| --------- | ------------------ | ------------ | -------------- | -------------------- |
| Fever     | Temperature        | 99–100°F     | 100–103°F      | >103°F or >3 days    |
| Diabetes  | Fasting Blood Sugar | <100 mg/dL   | 100–125 mg/dL  | ≥126 mg/dL          |
| BP        | Systolic / Diastolic | <120 / <80  | 120–139 / 80–89 | ≥140 / ≥90          |

### 2.4 PHC Locator Service

**Responsibility**: Find and recommend nearest health facilities.

**Data Sources**:
- National Health Mission facility registry
- Manual curation for uncovered areas
- Community-sourced updates

**Logic**:
```
User Location (GPS / manual input)
        │
        ▼
  Geospatial Query (PostGIS)
  ── Find PHCs within 25 km radius
        │
        ▼
  Rank by: distance, services available, operational status
        │
        ▼
  Return top 3 PHCs with:
    - Name, address, phone
    - Distance & estimated travel time
    - Available services
    - Operating hours
```

### 2.5 Medication Reminder Service

**Responsibility**: Schedule and deliver medication reminders.

**Reminder Delivery Channels** (priority order):
1. Push notification (if app is installed)
2. Voice call (via telephony API — Exotel / Twilio)
3. SMS (via SMS gateway)

**Escalation Logic**:
```
Reminder Sent
    │
    ├── Acknowledged → Log adherence ✓
    │
    └── No response (30 min)
            │
            ├── Retry (up to 2 times)
            │
            └── After 3 misses → Notify ASHA worker / caregiver
```

**Technology**: Job scheduler (Bull / Agenda.js) backed by Redis for reliable delivery.

## 3. Data Model

### 3.1 Core Entities

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│    User       │     │  ScreeningSession │     │   Vital          │
├──────────────┤     ├──────────────────┤     ├─────────────────┤
│ id            │──┐  │ id                │──┐  │ id               │
│ phone_number  │  │  │ user_id           │  │  │ session_id       │
│ name          │  │  │ timestamp         │  │  │ type (enum)      │
│ age           │  │  │ language          │  │  │ value            │
│ gender        │  │  │ risk_summary      │  │  │ unit             │
│ village       │  └──│ recommended_phc_id│  └──│ recorded_at      │
│ district      │     │ status            │     │ source (manual/  │
│ language_pref │     └──────────────────┘     │   device)         │
└──────────────┘                               └─────────────────┘

┌──────────────────┐     ┌──────────────────┐
│   Medication      │     │      PHC          │
├──────────────────┤     ├──────────────────┤
│ id                │     │ id                │
│ user_id           │     │ name              │
│ name              │     │ address           │
│ dosage            │     │ latitude          │
│ schedule_time     │     │ longitude         │
│ frequency         │     │ phone             │
│ start_date        │     │ services[]        │
│ end_date          │     │ operating_hours   │
└──────────────────┘     └──────────────────┘
```

### 3.2 Database Choice

| Store       | Purpose                                      |
| ----------- | -------------------------------------------- |
| PostgreSQL  | User data, sessions, medications, PHC registry |
| PostGIS     | Geospatial queries for PHC lookup             |
| Redis       | Session cache, reminder job queue             |
| SQLite      | On-device offline storage                     |

## 4. API Design

### 4.1 Key Endpoints

```
POST   /api/v1/auth/otp/send          # Send OTP to phone
POST   /api/v1/auth/otp/verify        # Verify OTP, return JWT

POST   /api/v1/screening/start         # Begin a new screening session
POST   /api/v1/screening/{id}/vitals   # Submit vitals for a session
POST   /api/v1/screening/{id}/symptoms # Submit symptom responses
GET    /api/v1/screening/{id}/result   # Get triage result & recommendation

POST   /api/v1/voice/stt               # Upload audio, get transcription
POST   /api/v1/voice/tts               # Send text, get audio response

GET    /api/v1/phc/nearby?lat=&lon=    # Find nearby PHCs
GET    /api/v1/phc/{id}                # PHC details

POST   /api/v1/medications              # Register a medication
GET    /api/v1/medications              # List user medications
DELETE /api/v1/medications/{id}         # Remove a medication

GET    /api/v1/users/me/history         # Screening history
```

### 4.2 Voice Conversation WebSocket

For real-time voice interaction, a WebSocket connection handles streaming audio:

```
ws://api/v1/voice/conversation

Client → Server: binary audio frames (Opus encoded)
Server → Client: JSON { "transcript": "...", "response_audio": "base64...", "next_prompt": "..." }
```

## 5. Tech Stack Summary

| Layer          | Technology                                  |
| -------------- | ------------------------------------------- |
| Mobile App     | Android (Kotlin), Jetpack Compose           |
| Backend        | Node.js (Express) or Python (FastAPI)       |
| Voice / NLP    | AI4Bharat (IndicTrans2, IndicWav2Vec), Whisper, Google Cloud STT/TTS |
| LLM            | Claude API for conversation management      |
| Database       | PostgreSQL + PostGIS                        |
| Cache / Queue  | Redis + Bull                                |
| Telephony      | Exotel (India) / Twilio                     |
| SMS Gateway    | MSG91 / Twilio                              |
| DevOps         | Docker, Kubernetes, GitHub Actions           |
| Monitoring     | Prometheus + Grafana                        |

## 6. Offline Strategy

```
┌─────────────────────────────────────────┐
│           Online Mode                    │
│  Full STT/TTS, LLM-powered triage,     │
│  real-time PHC lookup                    │
└──────────────────┬──────────────────────┘
                   │ No connectivity?
                   ▼
┌─────────────────────────────────────────┐
│           Offline Mode                   │
│  On-device STT (compact model),         │
│  Decision-tree triage (no LLM),         │
│  Cached PHC data for district           │
│  ──────────────────────────────         │
│  Data queued locally, synced on          │
│  reconnection                            │
└─────────────────────────────────────────┘
```

## 7. Security Design

- **Authentication**: OTP-based login, JWT tokens with short expiry (15 min) + refresh tokens.
- **Authorization**: Role-based — Patient, Health Worker, Admin.
- **Data Encryption**: TLS 1.3 in transit, AES-256 at rest, device-level encryption for local cache.
- **Audit Logging**: All data access and triage decisions are logged with timestamps.
- **Consent**: Explicit voice/tap consent recorded before data collection.
- **Data Retention**: Configurable retention policy; users can request deletion.

## 8. Deployment Architecture

```
┌───────────────────────────────────────────┐
│              Cloud (AWS / GCP)             │
│                                           │
│  ┌─────────┐  ┌─────────┐  ┌──────────┐ │
│  │ API GW  │  │ K8s     │  │ Managed  │ │
│  │ (Kong)  │──│ Cluster │──│ DB (RDS) │ │
│  └─────────┘  └─────────┘  └──────────┘ │
│                    │                      │
│              ┌─────┴──────┐               │
│              │  Services  │               │
│              │ - Voice    │               │
│              │ - Triage   │               │
│              │ - PHC      │               │
│              │ - Reminder │               │
│              └────────────┘               │
└───────────────────────────────────────────┘
```

- Multi-region deployment for latency (ap-south-1 primary).
- Auto-scaling based on concurrent voice sessions.
- CDN for static assets and language model files.

## 9. Future Enhancements

- Integration with wearable devices (smartwatches) for continuous vitals.
- AI-powered skin condition screening via camera.
- Predictive analytics for disease outbreak detection at village level.
- Integration with e-Sanjeevani (government telemedicine platform).
- Multi-modal input: voice + image (e.g., photo of rash, prescription).
