# AI Health Pre-Screening — Requirements

## 1. Project Overview

A voice-based AI health pre-screening system for Indian government hospitals. The system conducts symptom collection via conversational AI, captures vitals, assesses risk levels, recommends labs/tests, generates care plans, and provides medication reminders — all with mandatory doctor review. The goal is to reduce clinical errors (especially among interns), save doctors' time, and deliver better patient outcomes.

The system integrates with ABDM (Ayushman Bharat Digital Mission) and is designed as a front-facing application for all government hospitals in India.

## 2. User Roles

| Role | Description |
|------|-------------|
| **Patient** | Provides symptoms via voice (self-service mode), receives care plans and medication reminders |
| **Nurse Practitioner** | Conducts guided patient interviews, captures vitals, manages patient queue |
| **Doctor** | Reviews and approves/modifies AI-generated lab prescriptions and care plans via dashboard queue |
| **Admin** | Manages hospital configuration, users, and system settings |

## 3. Functional Requirements

### 3.1 Patient Registration & Authentication

- **FR-01**: The system shall support patient registration via phone number with OTP-based authentication.
- **FR-02**: The system shall support ABHA (Ayushman Bharat Health Account) ID linking during registration.
- **FR-03**: The system shall maintain a health history for each registered patient across visits.
- **FR-04**: The system shall support role-based access: Patient, Nurse Practitioner, Doctor, Admin.

### 3.2 Voice-Based Symptom Collection

- **FR-05**: The system shall accept voice input from patients for symptom reporting using a conversational AI (LLM-powered).
- **FR-06**: The system shall support two interaction modes:
  - **Patient self-service mode**: Patient directly interacts with the voice assistant (e.g., kiosk/tablet in waiting area).
  - **Nurse-assisted mode**: Nurse uses the app while interviewing the patient; the AI guides the conversation.
- **FR-07**: The system shall conduct a structured symptom interview covering: chief complaint, duration, severity, onset pattern, associated symptoms, and relevant medical history.
- **FR-08**: The system shall extract structured symptom data from the voice conversation and encode it using standard medical terminologies (ICD-10 / SNOMED-CT).
- **FR-09**: The system shall provide a fallback text-based interface when voice recognition fails.
- **FR-10**: The system shall display a summary of collected symptoms for patient/nurse confirmation before proceeding.

### 3.3 Vitals Capture

The system shall support capture of the following vitals via nurse-collected measurement or patient self-report:

| Vital | Collection Method |
|-------|-------------------|
| Body Temperature | Nurse-collected or patient self-reported |
| Blood Pressure (Systolic/Diastolic) | Nurse-collected or patient self-reported |
| Heart Rate / Pulse | Nurse-collected or patient self-reported |
| Blood Oxygen (SpO2) | Nurse-collected or patient self-reported |
| Blood Sugar Level | Nurse-collected or patient self-reported (fasting / post-meal) |
| Respiratory Rate | Nurse-collected or patient self-reported |
| Height & Weight | Nurse-collected or patient self-reported (for BMI calculation) |

- **FR-11**: The system shall validate reported vitals against clinically plausible ranges and prompt re-entry for out-of-range values.
- **FR-12**: The system shall support optional integration with Bluetooth-enabled medical devices (thermometer, BP cuff, pulse oximeter, glucometer).
- **FR-13**: The system shall record who captured each vital (nurse vs. self-reported) for audit purposes.

### 3.4 Risk Assessment & Categorization

- **FR-14**: The system shall assess risk levels based on collected symptoms and vitals data.
- **FR-15**: The system shall categorize patients into risk tiers: **Low**, **Medium**, **High**, **Emergency**.
- **FR-16**: The system shall provide clinical reasoning for the assigned risk level.
- **FR-17**: Emergency-tier cases shall trigger an immediate alert to available doctors, bypassing the standard review queue.
- **FR-18**: The system shall generate a pre-screening summary containing: symptoms, vitals, risk tier, and AI reasoning.

### 3.5 Lab / Test Prescription

- **FR-19**: Based on the risk assessment and differential diagnosis, the system shall recommend relevant laboratory tests and diagnostic investigations.
- **FR-20**: Each lab recommendation shall include clinical justification for the ordering doctor's review.
- **FR-21**: Lab prescriptions shall enter a doctor review queue for approval before being issued to the patient.
- **FR-22**: Doctors shall be able to approve, modify, or reject AI-recommended lab prescriptions from the dashboard.
- **FR-23**: The system shall support entry of lab results by nurse practitioners or lab technicians once completed.

### 3.6 Care Plan Generation

- **FR-24**: After lab results are available (or based on symptoms/vitals alone for cases not requiring labs), the system shall generate an AI-powered care plan.
- **FR-25**: The care plan shall include: diagnosis summary, prescribed medications (with dosage and schedule), follow-up schedule, and lifestyle/dietary advice.
- **FR-26**: Generated care plans shall enter the doctor review queue for approval before delivery to the patient.
- **FR-27**: Doctors shall be able to approve, modify, or reject AI-generated care plans from the dashboard.
- **FR-28**: The finalized care plan shall be delivered to the patient in a readable format.

### 3.7 Doctor Review Dashboard

- **FR-29**: The system shall provide a dashboard for doctors showing a queue of items pending review (lab prescriptions and care plans).
- **FR-30**: Queue items shall be sorted by priority: Emergency > High > Medium > Low.
- **FR-31**: Each queue item shall display: patient summary, symptoms, vitals, risk tier, AI recommendation, and AI reasoning.
- **FR-32**: Doctors shall be able to view full patient history from the review screen.
- **FR-33**: The system shall track review turnaround time and flag items that have been pending beyond a configurable threshold.

### 3.8 Medication Reminders

- **FR-34**: The system shall schedule medication reminders based on the approved care plan.
- **FR-35**: Reminders shall be delivered via push notifications and/or SMS.
- **FR-36**: The system shall allow patients to confirm medication intake via the app.
- **FR-37**: The system shall alert the assigned nurse/doctor if medication is repeatedly missed (configurable threshold).

### 3.9 ABDM Integration

- **FR-38**: The system shall register as a Health Information Provider (HIP) under the ABDM ecosystem.
- **FR-39**: The system shall support ABHA ID verification and linking.
- **FR-40**: The system shall push health records (screening results, care plans, prescriptions) to ABDM via FHIR R4 APIs.
- **FR-41**: The system shall implement ABDM's Health Information consent framework for data sharing.
- **FR-42**: The system shall support pulling existing patient health records from ABDM (with consent) to inform clinical decisions.

## 4. Non-Functional Requirements

### 4.1 Performance

- **NFR-01**: Voice response latency shall be under 3 seconds on a 4G connection.
- **NFR-02**: The doctor dashboard shall load the review queue within 2 seconds.
- **NFR-03**: The system shall support at least 10,000 concurrent users.

### 4.2 Accessibility & Usability

- **NFR-04**: The application shall work on Android 9+ and iOS 13+ devices.
- **NFR-05**: The patient-facing interface shall be usable by individuals with limited literacy (voice-first design, minimal text).
- **NFR-06**: UI elements shall follow WCAG 2.1 AA accessibility guidelines (color contrast, touch target sizes, screen reader support).

### 4.3 Security & Compliance — HIPAA

- **NFR-07**: All Protected Health Information (PHI) shall be encrypted at rest (AES-256) and in transit (TLS 1.2+).
- **NFR-08**: The system shall maintain comprehensive audit logs of all access to patient data.
- **NFR-09**: Access to PHI shall follow the minimum necessary standard — users only see data required for their role.
- **NFR-10**: Business Associate Agreements (BAA) shall be established with all cloud/infrastructure providers handling PHI.
- **NFR-11**: The system shall support automatic session timeout after configurable inactivity period.

### 4.4 Security & Compliance — Indian Standards

- **NFR-12**: The system shall comply with the Digital Personal Data Protection Act (DPDPA) 2023.
- **NFR-13**: All patient data shall be stored in data centers located within India (data localization).
- **NFR-14**: The system shall implement consent management: collect explicit consent before processing personal health data.
- **NFR-15**: Patients shall have the right to view, export, and delete their health data.
- **NFR-16**: The system shall comply with ABDM Health Data Management Policy (HDMP) for health information exchange.

### 4.5 Scalability & Reliability

- **NFR-17**: The backend shall be horizontally scalable (microservices architecture).
- **NFR-18**: System uptime shall be 99.5% or higher.
- **NFR-19**: The system shall implement automated failover and disaster recovery with RPO < 1 hour and RTO < 4 hours.

### 4.6 AI Safety

- **NFR-20**: All AI-generated clinical outputs (risk assessments, lab recommendations, care plans) shall be clearly labeled as "AI-suggested" and require doctor approval.
- **NFR-21**: The system shall never present AI outputs as final medical decisions.
- **NFR-22**: AI models and clinical logic shall be reviewed and approved by licensed medical professionals before deployment.
- **NFR-23**: The system shall log all AI inputs and outputs for auditability and model improvement.

## 5. Constraints

- The system is a pre-screening and decision-support tool — it does not replace professional medical diagnosis.
- All clinical recommendations must be approved by a licensed doctor before reaching the patient.
- Government hospital IT infrastructure may have limited bandwidth; the system must function on standard broadband.
- The system must integrate with existing ABDM infrastructure and comply with NHA (National Health Authority) guidelines.

## 6. Assumptions

- Government hospitals have standard broadband internet connectivity.
- Hospitals will provide tablets/kiosks for patient self-service mode.
- Nurse practitioners and doctors have access to smartphones or tablets.
- ABDM sandbox/production APIs are available for integration.
- A licensed medical professional panel will review all clinical logic and AI model outputs before go-live.

## 7. Future Scope (Phase 2)

- **Local language support**: Voice input and output in Hindi, Tamil, Telugu, Kannada, Bengali, Marathi, and more — leveraging Bhashini (India's national language translation platform) for ASR/TTS.
- **Offline mode**: Basic symptom collection offline with sync when connectivity is restored.
- **IoT device integration**: Direct Bluetooth integration with medical devices for automated vitals capture.
- **Analytics dashboard**: Hospital-wide and district-wide health analytics for public health insights.

## 8. Glossary

| Term | Definition |
|------|------------|
| ABDM | Ayushman Bharat Digital Mission — India's national digital health ecosystem |
| ABHA | Ayushman Bharat Health Account — unique health ID for Indian citizens |
| DPDPA | Digital Personal Data Protection Act, 2023 — India's data protection law |
| FHIR | Fast Healthcare Interoperability Resources — health data exchange standard (R4) |
| HIP | Health Information Provider — entity registered under ABDM to share health records |
| HIPAA | Health Insurance Portability and Accountability Act — US healthcare data privacy standard |
| ICD-10 | International Classification of Diseases, 10th Revision |
| NHA | National Health Authority — governs ABDM |
| PHI | Protected Health Information (HIPAA term) |
| SNOMED-CT | Systematized Nomenclature of Medicine — Clinical Terms |
| SpO2 | Peripheral oxygen saturation |
| BMI | Body Mass Index |
