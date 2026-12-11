# SmartOPD_AI
SmartOPD AI is an AI-powered OPD management prototype for Aarogya Multispeciality Hospital. It supports patient assistance, receptionist queue management, and hospital administration through real-time operational insights, KPI tracking, and AI-generated reports using synthetic data.
# SmartOPD AI – Intelligent OPD Management System

**Project:** SmartOPD AI  
**Hospital:** Aarogya Multispeciality Hospital  
**Category:** Healthcare Management | Artificial Intelligence | Hospital Operations

## 1. Project Overview

SmartOPD AI is an AI-assisted Outpatient Department (OPD) management prototype designed to improve patient guidance, streamline hospital reception operations, and support data-driven decision-making by hospital administrators.

The system integrates conventional automation, data analytics, and Generative AI to demonstrate how technology can improve OPD efficiency and patient experience.

## 2. Key Features

The application consists of three major modules:

### A. Patient Assistant
- Provides OPD department information and room locations.
- Displays hospital OPD timings.
- Provides estimated departmental waiting times.
- Guides patients through registration and check-in.
- Detects potential emergency-related keywords and displays emergency alerts.
- Prevents medicine recommendations and medical diagnosis.
- Includes privacy guardrails to discourage sharing personal information.

### B. Receptionist Dashboard
- Displays the OPD patient queue.
- Filters patients by department, visit type, and status.
- Automatically generates patient tokens.
- Supports walk-in and scheduled appointments.
- Generates patient communication drafts for doctor delays and appointment rescheduling.
- Includes human approval before logging communication notices.

### C. Hospital Admin Dashboard
- Calculates seven hospital management KPIs.
- Displays hourly OPD arrival patterns.
- Identifies peak-hour congestion.
- Compares departmental waiting times.
- Provides department-wise performance analysis.
- Supports CSV dataset uploads.
- Generates AI-assisted operational bottleneck summaries.
- Supports what-if operational planning scenarios.

## 3. Hospital Management KPIs

The dashboard calculates the following seven KPIs:

1. Average Patient Waiting Time
2. OPD Turnaround / Cycle Time
3. Appointment No-Show Rate
4. Walk-In vs. Scheduled Appointment Ratio
5. Doctor Consultation Room Utilization Rate
6. Average Consultation Time
7. Peak-Hour Queue Congestion Index

These indicators help hospital administrators identify operational bottlenecks and evaluate OPD performance.

## 4. Technology Stack

- **HTML5:** Application structure.
- **CSS3:** Responsive user interface and styling.
- **JavaScript:** Application logic, automation, and calculations.
- **Google Gemini API:** Optional live Generative AI integration.
- **CSV:** Dataset import and export.
- **SVG:** Dashboard charts and visualizations.

## 5. Dataset

The prototype comes with a preloaded, deterministic synthetic dataset consisting of:

- 500 synthetic OPD visits.
- 225 scheduled appointments.
- 275 walk-in visits.

Users can also upload their own OPD visit and scheduled appointment CSV files through the administrator dashboard.

All default patient and appointment records are synthetic and do not represent actual hospital patients.

## 6. How to Run the Project

No additional software installation or build process is required.

1. Download or clone this repository.
2. Locate the `ai_studio_code.html` file.
3. Open the HTML file using Google Chrome or another modern web browser.
4. The application will automatically load the default synthetic dataset.
5. Navigate between Patient Assistant, Receptionist Dashboard, and Hospital Admin Dashboard.

### Optional: Enable Live Gemini AI

1. Open Google AI Studio.
2. Generate a Gemini API key.
3. Open the SmartOPD AI application.
4. Click the AI Mode button.
5. Enter your API key and select an available model.
6. Save the settings to enable live AI responses.

**Important:** Never upload your API key to GitHub or share it publicly. The prototype stores the key in the current browser tab's session storage. This is an academic demonstration, not a production-grade secure API integration.

Without an API key, the application operates using its built-in Grounded Demo AI Engine.

## 7. Safety and Privacy Measures

The application incorporates several safety mechanisms:

- No medical diagnosis.
- No medicine or prescription recommendations.
- Emergency keyword detection and redirection.
- Prevention of sharing confidential personal information.
- Human approval before receptionist notices are logged.
- Use of synthetic data for demonstration purposes.

## 8. Project Architecture

The system demonstrates three complementary approaches:

| Component | Approach | Purpose |
|---|---|---|
| Patient Assistant | Generative AI + Safety Rules | Patient guidance |
| Receptionist Dashboard | Conventional Automation + Generative AI | Queue and communication management |
| Admin Dashboard | Data Analytics + Generative AI | Performance monitoring and decision support |

## 9. Project Objective

The primary objective is to demonstrate how Artificial Intelligence, automation, and healthcare analytics can be integrated into hospital OPD operations to:

- Improve patient experience.
- Reduce administrative workload.
- Improve visibility of OPD waiting times.
- Monitor hospital operational performance.
- Support data-driven managerial decisions.

## 10. Disclaimer

**SmartOPD AI is an academic prototype developed for educational and demonstration purposes.**

Aarogya Multispeciality Hospital is a fictional hospital used for this project. The application is not connected to any real hospital information system and must not be used for actual patient care, clinical decisions, or emergency management.

---

**Project Type:** Academic Healthcare Technology Prototype  
**Focus:** AI in Healthcare | OPD Operations | Hospital Management | Data Analytics
