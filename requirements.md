# AI Health Pre-Screening (Rural Focus) — Requirements

## 1. Project Overview

A voice-based AI health pre-screening system designed for rural populations. The system conducts symptom triage in local languages, collects basic vitals, assesses risk for common conditions, suggests the nearest Primary Health Centre (PHC), and provides medication reminders.

## 2. Functional Requirements

### 2.1 Voice-Based Interaction

- **FR-01**: The system shall accept voice input from users in supported local languages.
- **FR-02**: The system shall respond with synthesized voice output in the same local language.
- **FR-03**: The system shall support at least Hindi, Telugu, Tamil, Kannada, and English (extensible to more languages).
- **FR-04**: The system shall handle noisy audio input typical of rural environments (outdoor, low-quality microphones).
- **FR-05**: The system shall provide a fallback text-based interface when voice recognition fails.

### 2.2 Vital Signs Collection

The voice assistant shall guide the user through collecting the following basic vitals:

| Vital              | Method                                      |
| ------------------- | ------------------------------------------- |
| Body Temperature    | User-reported or connected thermometer       |
| Blood Pressure      | User-reported or connected BP monitor        |
| Heart Rate / Pulse  | User-reported or camera-based PPG estimation |
| Blood Oxygen (SpO2) | User-reported or connected pulse oximeter    |
| Blood Sugar Level   | User-reported (fasting / post-meal)          |
| Respiratory Rate    | User-reported or guided breathing count      |
| Height & Weight     | User-reported (for BMI calculation)          |

- **FR-06**: The system shall prompt the user conversationally to provide each vital reading.
- **FR-07**: The system shall validate reported values against clinically plausible ranges and ask for re-entry if values appear invalid.
- **FR-08**: The system shall support optional integration with Bluetooth-enabled medical devices (thermometer, BP cuff, pulse oximeter, glucometer).

### 2.3 Symptom Triage

- **FR-09**: The system shall conduct a structured symptom interview covering duration, severity, and associated symptoms.
- **FR-10**: The system shall assess risk levels for:
  - **Fever**: temperature thresholds, duration, associated symptoms (chills, body ache, rash).
  - **Diabetes risk**: blood sugar levels, family history, symptoms (frequent urination, thirst, fatigue).
  - **Blood Pressure risk**: BP readings, headache, dizziness, chest pain, history.
- **FR-11**: The system shall classify each condition into risk tiers: **Low**, **Medium**, **High**, **Emergency**.
- **FR-12**: The system shall provide an overall health summary after the screening.

### 2.4 PHC Suggestion

- **FR-13**: The system shall determine the user's location (GPS or manual village/district input).
- **FR-14**: The system shall suggest the nearest Primary Health Centre(s) with name, distance, and contact information.
- **FR-15**: The system shall provide directions or a shareable map link to the suggested PHC.
- **FR-16**: The system shall maintain a database of PHCs with operational hours and available services.

### 2.5 Medication Reminders

- **FR-17**: The system shall allow users to register ongoing medications with dosage and schedule.
- **FR-18**: The system shall send voice-call or SMS reminders at scheduled medication times.
- **FR-19**: The system shall confirm medication intake via voice response or SMS reply.
- **FR-20**: The system shall escalate to a caregiver or ASHA worker if medication is repeatedly missed.

### 2.6 User & Session Management

- **FR-21**: The system shall support user registration via phone number (OTP-based authentication).
- **FR-22**: The system shall maintain a health history for each registered user.
- **FR-23**: The system shall allow ASHA workers / health workers to register and manage multiple patients.

## 3. Non-Functional Requirements

### 3.1 Performance

- **NFR-01**: Voice response latency shall be under 3 seconds on a 3G connection.
- **NFR-02**: The system shall support offline symptom triage with data sync when connectivity is restored.

### 3.2 Accessibility & Usability

- **NFR-03**: The interface shall work on basic Android smartphones (Android 8+).
- **NFR-04**: The system shall be usable by individuals with limited literacy (voice-first design).
- **NFR-05**: Font sizes, color contrast, and UI elements shall follow accessibility guidelines.

### 3.3 Security & Privacy

- **NFR-06**: All health data shall be encrypted in transit (TLS 1.2+) and at rest (AES-256).
- **NFR-07**: The system shall comply with India's Digital Personal Data Protection Act (DPDPA) 2023.
- **NFR-08**: Users shall have the right to view and delete their health data.

### 3.4 Scalability & Reliability

- **NFR-09**: The backend shall handle at least 10,000 concurrent users.
- **NFR-10**: System uptime shall be 99.5% or higher.

### 3.5 Interoperability

- **NFR-11**: The system shall expose FHIR-compatible APIs for integration with government health systems (e.g., ABDM / Ayushman Bharat Digital Mission).

## 4. Constraints

- Target users have limited internet bandwidth (2G/3G).
- Many users may share a single device (family/community phone).
- The system must not replace professional medical diagnosis — it provides pre-screening only.
- All medical logic must be reviewed and approved by licensed medical professionals.

## 5. Assumptions

- Users have access to at least a basic smartphone with a microphone.
- Local ASHA / health workers will assist with initial onboarding.
- PHC data is available from government open-data sources or will be manually curated.

## 6. Glossary

| Term | Definition |
| ---- | ---------- |
| PHC  | Primary Health Centre — first point of contact for rural healthcare in India |
| ASHA | Accredited Social Health Activist — community health worker |
| BP   | Blood Pressure |
| SpO2 | Peripheral oxygen saturation |
| PPG  | Photoplethysmography — optical technique for heart rate estimation |
| ABDM | Ayushman Bharat Digital Mission |
| FHIR | Fast Healthcare Interoperability Resources — health data exchange standard |
