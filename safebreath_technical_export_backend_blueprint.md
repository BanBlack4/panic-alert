# SafeBreath Technical Export - Data Structure & Screen Map

This document outlines the information architecture, data requirements, and user flows for SafeBreath to assist in database schema design and backend development.

## 1. Core Data Entities

### User Profile
- **User ID:** UUID
- **Personal Info:** Name, Age (int), Gender (enum: Male, Female, Other), Height (int/cm), Weight (int/kg).
- **Medical Conditions:** Array (e.g., Asthma, Anxiety, COPD, Hypertension, Allergies).
- **Baseline Vitals:** Resting Heart Rate (int/BPM).
- **Settings:** Language preference, Notification toggles.

### Devices
- **Device ID:** UUID
- **User ID:** Reference
- **Device Type:** (e.g., Apple Watch, Galaxy Watch, Fitbit)
- **Connection Status:** Boolean
- **Last Sync:** Timestamp

### Health Events
- **Event ID:** UUID
- **User ID:** Reference
- **Timestamp:** ISO 8601
- **Type:** (e.g., Heart Rate Spike, Anxiety Incident, Fall Detected, Preventive Check-in)
- **Metrics:** 
  - BPM (Max/Avg)
  - HRV Trend (Low/Medium/High)
  - Duration (seconds)
  - O2 Saturation (percentage)
- **Status:** (e.g., Resolved, Active, Manual)
- **Triggers:** Automatic vs Manual

### Emergency Contacts
- **Contact ID:** UUID
- **User ID:** Reference
- **Name:** String
- **Relation:** String (e.g., Primary Contact, Pulmonologist)
- **Phone:** String
- **Notification History:** Log of SOS alerts sent.

## 2. Screen & Logic Map

| Screen | Key Functionality | API/Data Needs |
| :--- | :--- | :--- |
| **Dashboard** | Real-time monitoring & quick SOS | GET Latest BPM, GET Device Status |
| **Active Alert** | Crisis UI (Breathe vs SOS) | POST Event Trigger, GET Contacts |
| **Immediate Calm** | Haptic/Visual breathing guide | None (client-side logic) |
| **Event History** | Log of all health incidents | GET Events (paginated/filtered) |
| **Event Detail** | Analysis of a specific spike | GET Event by ID |
| **Health Profile** | User personalization | POST/PATCH User Profile |
| **Support Network** | Contact management | GET/POST/DELETE Contacts |

## 3. API Requirements (Endpoints)
- `GET /user/profile`: Retrieve personal and medical data.
- `PATCH /user/profile`: Update baseline vitals and conditions.
- `GET /health/events`: Retrieve history with filters (date, type).
- `GET /health/events/{id}`: Detailed metrics for a specific event.
- `POST /health/emergency-trigger`: Initiate SOS protocols.
- `GET /devices/status`: Check connection state of wearables.

## 4. Technical Constraints
- **Real-time:** Heart rate data requires low-latency processing (WebSockets or high-frequency polling).
- **Privacy:** Health data must be encrypted at rest (compliant with local regulations like HIPAA/GDPR).
- **Integrations:** Requires SDK integration for Apple HealthKit or Google Health Connect.