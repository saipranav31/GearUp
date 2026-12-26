
# ⚙️ GearUp — Smart Manufacturing & Maintenance Management

> Intelligent Maintenance. Safer Operations. Connected Manufacturing.

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-62D84E?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Development-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![AI](https://img.shields.io/badge/AI-Now_Assist-7C3AED?style=flat-square)
![Automation](https://img.shields.io/badge/Workflow-Automation-2563EB?style=flat-square)
![UI Builder](https://img.shields.io/badge/Frontend-UI_Builder-0891B2?style=flat-square)
![Team](https://img.shields.io/badge/Team-HackHive-orange?style=flat-square)

**Developed by Team HackHive | BVC College of Engineering**  
**Capgemini × ServiceNow Hackathon Project**

---

## 🚀 Project Overview

**GearUp** is an intelligent manufacturing and maintenance management application developed on the ServiceNow platform to streamline equipment breakdown reporting, maintenance operations, industrial safety and workforce coordination.

The application brings operators, technicians, safety officers, supervisors, maintenance engineers and plant managers into a unified digital ecosystem powered by AI-assisted operations, automated workflows, QR integration and role-based dashboards.

**10 Custom Tables · 6 Operational Roles · 2 AI Capabilities · Unified Maintenance Lifecycle**

---

## 🎬 Application Showcase

### 01 — End-to-End Working Demonstration

Explore GearUp's complete operational lifecycle, including breakdown reporting, work order management, safety verification, AI-assisted operations, QR integration and intelligent workflow automation.

PASTE_END_TO_END_VIDEO_URL_HERE

### 02 — Frontend & User Experience

Explore the application's role-based dashboards, operational interfaces, navigation, data visualization and user experience developed using ServiceNow UI Builder and Service Portal.

PASTE_FRONTEND_VIDEO_URL_HERE

---

## 🎯 Problem & Solution

| Manufacturing Challenge | GearUp Solution |
|---|---|
| Manual equipment breakdown reporting | Centralized digital breakdown reporting |
| Disconnected maintenance activities | Structured work order lifecycle |
| Unsafe maintenance execution | LOTO permit and safety verification |
| Repetitive equipment failures | Repeat failure tracking and preventive maintenance requests |
| Manual operational coordination | Automated task processing and workflow management |
| Limited visibility into plant operations | Role-based dashboards and operational KPIs |
| Time-consuming troubleshooting | AI-assisted breakdown diagnosis |
| Difficult access to operational services | QR-enabled application accessibility |
| Inconsistent shift communication | Structured digital shift handover |

---

## 💡 Key Innovations

| Innovation | Implementation |
|---|---|
| 🤖 AI-Assisted Breakdown Diagnosis | Virtual Agent-based conversational assistance for equipment breakdown diagnosis |
| 🧠 AI-Powered Summarization | Now Assist case summarization for operational context |
| 📱 QR Integration | QR-enabled access to application services |
| 🛡️ Digital LOTO Management | Structured isolation, verification and release processes |
| ⚡ Intelligent Automation | Workflow-driven maintenance coordination and escalation logic |
| 🔁 Repeat Failure Tracking | Identification and tracking of recurring equipment failures |
| 🔧 Preventive Maintenance | Structured preventive maintenance request management |
| 📊 Operational Intelligence | Role-based dashboards, downtime tracking and KPI visualization |
| 🔄 Digital Shift Handover | Centralized recording and communication of shift information |

---

## 🔄 End-to-End Application Workflow

```mermaid
flowchart TD
    A["Operator identifies equipment breakdown"] --> B["Report breakdown"]
    B --> C["Create maintenance work order"]
    C --> D["Supervisor reviews and coordinates"]
    D --> E["Technician receives work order"]

    E --> F{"LOTO required?"}

    F -->|Yes| G["Safety officer reviews LOTO permit"]
    G --> H["Isolation and safety verification"]
    H --> I{"Safety verified?"}
    I -->|No| H
    I -->|Yes| J["Technician performs maintenance"]

    F -->|No| J

    J --> K["Record repair details and parts used"]
    K --> L{"LOTO release required?"}
    L -->|Yes| M["Verify safety release"]
    L -->|No| N["Restore equipment"]
    M --> N

    N --> O["Update work order and downtime"]
    O --> P["Complete maintenance lifecycle"]

    P --> Q{"Repeat failure identified?"}
    Q -->|Yes| R["Preventive maintenance review"]
    Q -->|No| S["Operational monitoring"]
    R --> S

    S --> T["Plant management dashboards"]
    S --> U["Digital shift handover"]

    V["Virtual Agent - Breakdown Diagnosis"] -.-> B
    V -.-> J
    W["Now Assist - Summarization"] -.-> D
    X["QR-enabled access"] -.-> B

    classDef start fill:#0F766E,color:#fff,stroke:#0F766E
    classDef process fill:#EFF6FF,color:#1E3A8A,stroke:#60A5FA
    classDef decision fill:#FEF3C7,color:#92400E,stroke:#F59E0B
    classDef safety fill:#FEE2E2,color:#991B1B,stroke:#EF4444
    classDef ai fill:#F3E8FF,color:#6B21A8,stroke:#A855F7
    classDef complete fill:#DCFCE7,color:#166534,stroke:#22C55E

    class A start
    class B,C,D,E,J,K,N,O,R process
    class F,I,L,Q decision
    class G,H,M safety
    class V,W,X ai
    class P,S,T,U complete
```

---

## 🏗️ Technical Architecture

```mermaid
flowchart TB
    subgraph USERS["Operational Users"]
        U1["Operator"]
        U2["Technician"]
        U3["Safety Officer"]
        U4["Supervisor"]
        U5["Maintenance Engineer"]
        U6["Plant Manager"]
    end

    subgraph FRONTEND["Presentation Layer"]
        F1["UI Builder Dashboards"]
        F2["Service Portal"]
        F3["Custom Widgets and Forms"]
        F4["QR-enabled Access"]
    end

    subgraph BACKEND["Application Logic"]
        B1["Business Rules"]
        B2["JavaScript and Glide API"]
        B3["Validation and State Management"]
        B4["Role-based Access Controls"]
    end

    subgraph AUTOMATION["Workflow and AI Layer"]
        A1["Flow Designer"]
        A2["Maintenance Workflows"]
        A3["Virtual Agent"]
        A4["Now Assist Summarization"]
    end

    subgraph DATABASE["ServiceNow Data Layer"]
        D1["Plant and Production Line"]
        D2["Asset and Spare Part"]
        D3["Work Order and LOTO Permit"]
        D4["PM Request and Safety Observation"]
        D5["Activity Log and Shift Handover"]
    end

    USERS --> FRONTEND
    FRONTEND --> BACKEND
    BACKEND <--> AUTOMATION
    BACKEND <--> DATABASE
    AUTOMATION <--> DATABASE

    classDef users fill:#F1F5F9,color:#334155,stroke:#94A3B8
    classDef front fill:#DBEAFE,color:#1E40AF,stroke:#3B82F6
    classDef back fill:#DCFCE7,color:#166534,stroke:#22C55E
    classDef ai fill:#F3E8FF,color:#6B21A8,stroke:#A855F7
    classDef data fill:#FEF3C7,color:#92400E,stroke:#F59E0B

    class U1,U2,U3,U4,U5,U6 users
    class F1,F2,F3,F4 front
    class B1,B2,B3,B4 back
    class A1,A2,A3,A4 ai
    class D1,D2,D3,D4,D5 data
```

---

## 🛠️ What We Developed

### Database Architecture

Designed 10 custom tables to support manufacturing operations and maintenance management.

| Custom Table | Purpose |
|---|---|
| Plant | Manufacturing plant information |
| Production Line | Production line management |
| Asset | Equipment and machinery records |
| Spare Part | Maintenance spare parts |
| Work Order | Breakdown and maintenance execution |
| LOTO Permit | Industrial safety and isolation management |
| PM Request | Preventive maintenance requests |
| Safety Observation | Workplace safety reporting |
| Activity Log | Operational activity tracking |
| Shift Handover | Shift communication and continuity |

**Platform capabilities:** Task table inheritance, relational data modeling, reference fields and database indexing.

### Backend & Platform Engineering

- Custom scoped application development
- Business Rules and server-side JavaScript
- Work order lifecycle and state management
- Maintenance and safety validation
- Downtime and production loss tracking
- Repeat failure and escalation tracking
- Table-level and field-level access controls
- Role-based application security

### AI & Intelligent Automation

- Virtual Agent-based breakdown diagnosis
- Now Assist case summarization
- Automated maintenance workflow coordination
- Work order processing and safety validation
- Preventive maintenance request management
- Shift handover management

### Frontend & User Experience

- Role-based operational dashboards
- Custom Service Portal interfaces
- UI Builder pages and components
- Interactive KPI cards and charts
- Operational record lists and forms
- Safety officer LOTO management interface
- QR-enabled application accessibility

---

## 👥 Role-Based Application Experience

| Application Role | Operational Responsibilities |
|---|---|
| Operator | Report breakdowns and safety observations |
| Technician | Execute maintenance and update work orders |
| Safety Officer | Manage LOTO permits and safety verification |
| Supervisor | Coordinate work orders and maintenance activities |
| Maintenance Engineer | Review recurring failures and preventive maintenance |
| Plant Manager | Monitor plant operations, maintenance KPIs and downtime |

---

## ⚡ Technology Stack

| Application Layer | Technologies |
|---|---|
| Development Platform | ServiceNow Studio, Scoped Applications |
| Frontend | UI Builder, Service Portal, HTML, CSS, JavaScript |
| Backend | Business Rules, Server-side JavaScript, Glide API |
| Database | ServiceNow Custom Tables, Task Inheritance, Reference Fields, Database Indexes |
| Artificial Intelligence | Now Assist, Virtual Agent |
| Automation | Flow Designer, Workflow Automation |
| Security | Access Control Lists, Role-Based Access Control |
| Analytics | KPI Cards, Charts, Operational Dashboards |
| Accessibility | QR Code Integration |

---

## 📈 Operational Benefits

| Area | Business Value |
|---|---|
| Maintenance | More structured breakdown and repair management |
| Industrial Safety | Improved visibility into isolation and safety verification |
| Productivity | Reduced dependency on manual coordination |
| Asset Reliability | Better visibility into recurring equipment failures |
| Decision-Making | Centralized operational information and KPIs |
| Workforce Coordination | Clear responsibilities across operational roles |
| Shift Continuity | Structured communication between shifts |
| Accessibility | Simplified access through QR integration |

---

## 👨‍💻 Meet Team HackHive

**BVC College of Engineering**

| Team Member | Role | Individual Contribution |
|---|---|---|
| Pedaprolu Sai Pranav | Team Lead & Solution Integration | Solution design, project coordination and application integration |
| K. Bhavani Vignesh | Backend Developer | Database architecture, platform scripting and application security |
| K. Mani Deepika | Work Order & Platform Logic Developer | Work order lifecycle, maintenance logic and Business Rules |
| A. Bala Ayyappa Swami Naidu | Frontend Developer | UI/UX, UI Builder, Service Portal and operational dashboards |
| S. Ganesh | Workflow Developer | Workflow design, maintenance automation and process integration |
| Satwika | AI & Virtual Agent Developer | AI integration, Virtual Agent and breakdown diagnosis |

---

## 🎓 Technical Capabilities Demonstrated

`Enterprise Application Development`
`ServiceNow Platform Engineering`
`Relational Data Modeling`
`JavaScript Development`
`AI Integration`
`Workflow Automation`
`Industrial Safety Management`
`Role-Based Security`
`UI/UX Development`
`Operational Analytics`
`System Integration`
`Agile Team Collaboration`

---

## 📌 Repository Information

GearUp was developed as a ServiceNow scoped application. Its application logic, database configuration, workflows and interfaces operate within the ServiceNow platform.

This repository serves as a professional project showcase, presenting the application's architecture, technical implementation, innovations and working demonstrations.

---

<div align="center">

### ⚙️ GearUp

**Intelligent Maintenance. Safer Operations. Connected Manufacturing.**

Developed by **Team HackHive**

BVC College of Engineering

**Capgemini × ServiceNow**

⭐ Star this repository if you find our work interesting.

</div>
