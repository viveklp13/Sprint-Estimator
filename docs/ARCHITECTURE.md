# Sprint Estimator V4 - Architecture Documentation

## Table of Contents
1. [System Architecture Overview](#system-architecture-overview)
2. [Application Architecture](#application-architecture)
3. [Data Architecture](#data-architecture)
4. [Component Architecture](#component-architecture)
5. [Integration Architecture](#integration-architecture)
6. [Security Architecture](#security-architecture)
7. [Deployment Architecture](#deployment-architecture)

---

## System Architecture Overview

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Browser   │  │    Tablet    │  │    Mobile    │          │
│  │  (Desktop)  │  │    (iPad)    │  │   (Phone)    │          │
│  └──────┬──────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                │                  │                   │
│         └────────────────┴──────────────────┘                   │
│                          │                                       │
│                    HTTPS/HTTP                                    │
│                          │                                       │
└──────────────────────────┼───────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────┐
│                    PRESENTATION LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Single Page Application                 │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  HTML5 + Tailwind CSS + Vanilla JavaScript + Chart.js    │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  ┌────────────┐  ┌──────────────┐  ┌─────────────┐      │  │
│  │  │ Dashboard  │  │  Estimator   │  │ Productivity│      │  │
│  │  │   View     │  │    View      │  │   Tracker   │      │  │
│  │  └────────────┘  └──────────────┘  └─────────────┘      │  │
│  │                                                            │  │
│  │  ┌────────────┐  ┌──────────────┐  ┌─────────────┐      │  │
│  │  │ Project    │  │  Import      │  │   Charts    │      │  │
│  │  │  Manager   │  │   Modal      │  │   Modals    │      │  │
│  │  └────────────┘  └──────────────┘  └─────────────┘      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                     REST API Calls                               │
│                          │                                       │
└──────────────────────────┼───────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────┐
│                    APPLICATION LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│              ┌─────────────────────────────┐                    │
│              │     Web Server (Apache)     │                    │
│              │         PHP 8.2+            │                    │
│              └──────────────┬──────────────┘                    │
│                             │                                    │
│  ┌──────────────────────────┼──────────────────────────────┐   │
│  │             REST API Endpoints                           │   │
│  ├──────────────────────────┴──────────────────────────────┤   │
│  │                                                           │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐         │   │
│  │  │ projects.  │  │ features.  │  │productivity│         │   │
│  │  │    php     │  │    php     │  │   .php     │         │   │
│  │  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘         │   │
│  │        │               │               │                 │   │
│  │  ┌─────▼────────────────▼───────────────▼──────┐        │   │
│  │  │            import.php                        │        │   │
│  │  │        (CSV Processing)                      │        │   │
│  │  └──────────────────────────────────────────────┘        │   │
│  │                                                           │   │
│  │  ┌─────────────────────────────────────────────┐         │   │
│  │  │         Business Logic Layer                │         │   │
│  │  ├─────────────────────────────────────────────┤         │   │
│  │  │ • Story Point Calculations                  │         │   │
│  │  │ • Phase Distribution                        │         │   │
│  │  │ • Productivity Calculations                 │         │   │
│  │  │ • Statistical Calculations (SPC)            │         │   │
│  │  │ • DRE Calculations                          │         │   │
│  │  │ • Data Validation                           │         │   │
│  │  └─────────────────────────────────────────────┘         │   │
│  └──────────────────────────┬────────────────────────────────┘   │
│                             │                                    │
└─────────────────────────────┼────────────────────────────────────┘
                              │
┌─────────────────────────────▼────────────────────────────────────┐
│                       DATA LAYER                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               MySQL Database 8.0+                        │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │                                                           │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐  │  │
│  │  │ projects │  │ features │  │  user_   │  │product- │  │  │
│  │  │          │  │          │  │ stories  │  │ ivity_  │  │  │
│  │  │          │  │          │  │          │  │  data   │  │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘  │  │
│  │       │             │             │             │        │  │
│  │       └─────────────┴─────────────┴─────────────┘        │  │
│  │                  Foreign Key Relations                    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Application Architecture

### 1. Three-Tier Architecture

The Sprint Estimator follows a classic three-tier architecture pattern:

#### **Tier 1: Presentation Layer (Client)**
- **Technology:** HTML5, Tailwind CSS, Vanilla JavaScript, Chart.js
- **Responsibility:** User interface, user interaction, data visualization
- **Pattern:** Single Page Application (SPA)

#### **Tier 2: Application Layer (Server)**
- **Technology:** PHP 8.2+, Apache Web Server
- **Responsibility:** Business logic, API endpoints, data processing
- **Pattern:** RESTful API with MVC-like structure

#### **Tier 3: Data Layer (Database)**
- **Technology:** MySQL 8.0+
- **Responsibility:** Data persistence, data integrity, transactions
- **Pattern:** Relational database with normalized schema

---

### 2. Component Interaction Flow

```
User Action (Click)
    │
    ▼
┌─────────────────┐
│  UI Component   │ ─── Event Handler (JavaScript)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AJAX Request   │ ─── fetch() API
└────────┬────────┘
         │
         ▼ (HTTP/JSON)
┌─────────────────┐
│   API Endpoint  │ ─── projects.php / features.php
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Business Logic  │ ─── Calculations / Validation
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Database Query  │ ─── MySQL (prepared statements)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Database Result │
└────────┬────────┘
         │
         ▼ (JSON Response)
┌─────────────────┐
│  UI Update      │ ─── DOM manipulation
└─────────────────┘
         │
         ▼
    User Sees Result
```

---

## Data Architecture

### 1. Database Schema

```
┌─────────────────────────────────────────────────────────────────┐
│                      DATABASE SCHEMA                            │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────┐
│      PROJECTS       │
├─────────────────────┤
│ PK  id             │
│     name            │
│     description     │
│     created_at      │
│     updated_at      │
└──────────┬──────────┘
           │
           │ 1
           │
           │ N
┌──────────▼──────────────────────────┐
│           FEATURES                  │
├─────────────────────────────────────┤
│ PK  id                              │
│ FK  project_id                      │──┐
│     name                            │  │
│     org_productivity                │  │
│     man_days_hours                  │  │
│     total_story_points              │  │
│     total_man_days                  │  │
│     estimated_start_date            │  │
│     target_end_date                 │  │
│     actual_req_man_days             │  │
│     actual_design_man_days          │  │
│     actual_dev_man_days             │  │
│     actual_testing_man_days         │  │
│     actual_pm_man_days              │  │
│     actual_total_man_days           │  │
│     sit_defects                     │  │
│     uat_defects                     │  │
│     defect_removal_efficiency       │  │
│     created_at                      │  │
│     updated_at                      │  │
└──────────┬──────────────────────────┘  │
           │                             │
           │ 1                           │
           │                             │
           │ N                           │
┌──────────▼──────────────────┐          │
│      USER_STORIES           │          │
├─────────────────────────────┤          │
│ PK  id                      │          │
│ FK  feature_id              │──┐       │
│     title                   │  │       │
│     hours                   │  │       │
│     man_days                │  │       │
│     story_points            │  │       │
│     estimated_start_date    │  │       │
│     target_end_date         │  │       │
│     created_at              │  │       │
└──────────┬──────────────────┘  │       │
           │                     │       │
           │ 1:1                 │       │
           │                     │       │
┌──────────▼─────────────────┐   │       │
│   PRODUCTIVITY_DATA        │   │       │
├────────────────────────────┤   │       │
│ PK  id                     │   │       │
│ FK  feature_id             │───┘───────┘
│ FK  story_id               │───┘
│     hours_taken            │
│     efforts_man_days       │
│     actual_start_date      │
│     actual_end_date        │
│     is_completed           │
│     productivity           │
│     created_at             │
│     updated_at             │
└────────────────────────────┘
```

### 2. Data Flow Patterns

#### Create Feature with Stories
```
1. User fills feature form
     ↓
2. User adds multiple stories
     ↓
3. User clicks "Save Feature"
     ↓
4. JavaScript collects all data
     ↓
5. POST /api/features.php
     ↓
6. PHP begins transaction
     ↓
7. INSERT into features table → Get feature_id
     ↓
8. For each story:
     INSERT into user_stories table with feature_id
     ↓
9. Commit transaction
     ↓
10. Return success + feature_id
     ↓
11. Reload features list
     ↓
12. Display updated UI
```

#### Track Productivity
```
1. User selects feature
     ↓
2. GET /api/productivity.php?feature_id=N
     ↓
3. Display form with stories
     ↓
4. User enters hours taken for each story
     ↓
5. Real-time calculation of productivity
     ↓
6. User clicks "Save"
     ↓
7. POST /api/productivity.php
     ↓
8. Begin transaction
     ↓
9. For each story:
     INSERT or UPDATE productivity_data
     ↓
10. UPDATE features table (phase efforts)
     ↓
11. UPDATE features table (defects)
     ↓
12. Commit transaction
     ↓
13. Return success
     ↓
14. Reload project view
```

---

## Component Architecture

### 1. Frontend Components

```
┌────────────────────────────────────────────┐
│         Application State                  │
├────────────────────────────────────────────┤
│ • currentPage: 'dashboard' | 'project'     │
│               | 'estimator' | 'productivity'│
│ • projects: []                             │
│ • currentProject: {}                       │
│ • features: []                             │
│ • currentFeature: {}                       │
│ • estimatorStories: []                     │
│ • charts: {}                               │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│           View Components                  │
├────────────────────────────────────────────┤
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │     renderDashboard()                │ │
│  ├──────────────────────────────────────┤ │
│  │ • Project cards                      │ │
│  │ • Metrics summary                    │ │
│  │ • Import button                      │ │
│  │ • New project button                 │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │     renderProjectView()              │ │
│  ├──────────────────────────────────────┤ │
│  │ • Feature list                       │ │
│  │ • Feature cards                      │ │
│  │ • Phase breakdown                    │ │
│  │ • Productivity tracker button        │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │     renderEstimator()                │ │
│  ├──────────────────────────────────────┤ │
│  │ • Feature form                       │ │
│  │ • Story input grid                   │ │
│  │ • Real-time calculations             │ │
│  │ • Summary panel                      │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │  renderProductivityTracker()         │ │
│  ├──────────────────────────────────────┤ │
│  │ • Feature selection                  │ │
│  │ • Story tracking table               │ │
│  │ • Phase effort inputs                │ │
│  │ • Defect inputs                      │ │
│  │ • Metrics display                    │ │
│  └──────────────────────────────────────┘ │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│         Utility Functions                  │
├────────────────────────────────────────────┤
│ • loadProjects()                           │
│ • loadFeatures(projectId)                 │
│ • openProject(projectId)                  │
│ • saveFeature()                            │
│ • saveProductivityData()                   │
│ • showChart(projectId, type)              │
│ • updateSummary()                          │
│ • updateProductivitySummary()              │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│         Import Components                  │
├────────────────────────────────────────────┤
│ • openImportModal()                        │
│ • closeImportModal()                       │
│ • downloadBasicTemplate()                  │
│ • downloadCompleteTemplate()               │
│ • uploadFile()                             │
│ • downloadCSV()                            │
└────────────────────────────────────────────┘
```

### 2. Backend Components

```
┌────────────────────────────────────────────┐
│         API Endpoints                      │
├────────────────────────────────────────────┤
│                                            │
│  api/projects.php                          │
│  ├─ GET    → List all projects             │
│  ├─ POST   → Create project                │
│  ├─ PUT    → Update project                │
│  └─ DELETE → Delete project                │
│                                            │
│  api/features.php                          │
│  ├─ GET    → List features by project      │
│  ├─ POST   → Create feature + stories      │
│  ├─ PUT    → Update feature/phases/defects │
│  └─ DELETE → Delete feature                │
│                                            │
│  api/productivity.php                      │
│  ├─ GET    → Get productivity data         │
│  └─ POST   → Save productivity data        │
│                                            │
│  api/import.php                            │
│  └─ POST   → Import CSV file               │
│                                            │
│  config.php                                │
│  └─ Database configuration & connection    │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│      Business Logic Components             │
├────────────────────────────────────────────┤
│                                            │
│  Calculation Engine                        │
│  ├─ Story Points = MD × Org Prod           │
│  ├─ Total MD = Dev MD ÷ 0.3                │
│  ├─ Productivity = SP ÷ Actual Dev MD      │
│  ├─ Effort Var % = ((A-E)/E) × 100         │
│  ├─ On-Time % = (Completed/Total) × 100    │
│  └─ DRE % = (SIT/(SIT+UAT)) × 100          │
│                                            │
│  Statistical Processor                     │
│  ├─ Mean calculation                       │
│  ├─ Standard deviation                     │
│  ├─ UCL = Mean + 3σ                        │
│  └─ LCL = Mean - 3σ                        │
│                                            │
│  CSV Parser                                │
│  ├─ File validation                        │
│  ├─ Row parsing                            │
│  ├─ Data grouping                          │
│  ├─ Validation                             │
│  └─ Batch insert/update                    │
└────────────────────────────────────────────┘
```

---

## Integration Architecture

### 1. API Integration Pattern

```
┌─────────────────────────────────────────────────┐
│            RESTful API Architecture             │
└─────────────────────────────────────────────────┘

Request Flow:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

┌──────────┐  HTTP Request   ┌──────────┐
│  Client  │ ───────────────→ │   API    │
│          │                  │ Endpoint │
└──────────┘                  └────┬─────┘
                                   │
                                   ▼
                            ┌─────────────┐
                            │  Validation │
                            └──────┬──────┘
                                   │
                          Valid?   │
                           ┌───────┴────────┐
                           │                │
                          Yes               No
                           │                │
                           ▼                ▼
                    ┌─────────────┐  ┌──────────┐
                    │  Business   │  │  Error   │
                    │   Logic     │  │ Response │
                    └──────┬──────┘  └────┬─────┘
                           │              │
                           ▼              │
                    ┌─────────────┐       │
                    │  Database   │       │
                    │  Operation  │       │
                    └──────┬──────┘       │
                           │              │
                    ┌──────┴──────┐       │
                    │             │       │
                 Success       Failure    │
                    │             │       │
                    ▼             ▼       │
             ┌─────────────┐ ┌──────┐    │
             │   Success   │ │ Error│    │
             │  Response   │ │ 500  │    │
             │   (200)     │ └──┬───┘    │
             └──────┬──────┘    │        │
                    │           │        │
                    └───────────┴────────┘
                            │
                            ▼ JSON Response
                      ┌──────────┐
                      │  Client  │
                      └──────────┘
```

### 2. Data Import Flow

```
┌─────────────────────────────────────────────────┐
│         CSV Import Architecture                 │
└─────────────────────────────────────────────────┘

User Action
    │
    ▼
┌─────────────────┐
│ Select CSV File │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Upload to Server│ ─── FormData with file
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────┐
│       import.php Processing          │
├──────────────────────────────────────┤
│                                      │
│ 1. Validate file type (.csv)        │
│         │                            │
│         ▼                            │
│ 2. Parse CSV rows                   │
│         │                            │
│         ▼                            │
│ 3. Validate each row                │
│    • Required fields                │
│    • Data types                     │
│    • Date formats                   │
│    • Date ranges                    │
│         │                            │
│         ▼                            │
│ 4. Group data                       │
│    • By project                     │
│    • By feature                     │
│    • By story                       │
│         │                            │
│         ▼                            │
│ 5. Begin transaction                │
│         │                            │
│         ▼                            │
│ 6. Insert/Update projects           │
│         │                            │
│         ▼                            │
│ 7. Insert/Update features           │
│         │                            │
│         ▼                            │
│ 8. Insert/Update user stories       │
│         │                            │
│         ▼                            │
│ 9. Insert/Update productivity data  │
│         │                            │
│         ▼                            │
│ 10. Commit transaction              │
│         │                            │
│         ▼                            │
│ 11. Return statistics               │
│         │                            │
└─────────┼────────────────────────────┘
          │
          ▼
┌─────────────────┐
│ Display Results │
│  • Projects     │
│  • Features     │
│  • Stories      │
│  • Productivity │
└─────────────────┘
```

---

## Security Architecture

### 1. Security Layers

```
┌─────────────────────────────────────────────────┐
│            Security Architecture                │
└─────────────────────────────────────────────────┘

Layer 1: Network Security
┌─────────────────────────────────────────┐
│ • HTTPS/TLS encryption                  │
│ • Firewall rules                        │
│ • IP whitelisting (optional)            │
└─────────────────────────────────────────┘
              │
              ▼
Layer 2: Application Security
┌─────────────────────────────────────────┐
│ • .htaccess authentication (recommended)│
│ • Session management                    │
│ • CORS policies                         │
└─────────────────────────────────────────┘
              │
              ▼
Layer 3: API Security
┌─────────────────────────────────────────┐
│ • Input validation                      │
│ • Output sanitization                   │
│ • Error message sanitization            │
│ • File type restrictions                │
└─────────────────────────────────────────┘
              │
              ▼
Layer 4: Database Security
┌─────────────────────────────────────────┐
│ • Prepared statements (SQL injection)   │
│ • Least privilege principle             │
│ • Connection encryption                 │
│ • Parameter binding                     │
└─────────────────────────────────────────┘
              │
              ▼
Layer 5: Data Security
┌─────────────────────────────────────────┐
│ • Transaction isolation                 │
│ • Foreign key constraints               │
│ • Data validation                       │
│ • Backup encryption                     │
└─────────────────────────────────────────┘
```

### 2. Data Validation Architecture

```
Input Validation Flow
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

User Input
    │
    ▼
┌─────────────────────┐
│ Client-side         │
│ Validation          │
├─────────────────────┤
│ • Required fields   │
│ • Data types        │
│ • Format checking   │
│ • Range validation  │
└──────────┬──────────┘
           │
           ▼ (Pass)
┌─────────────────────┐
│ Send to Server      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Server-side         │
│ Validation          │
├─────────────────────┤
│ • Re-validate all   │
│ • SQL injection     │
│ • XSS prevention    │
│ • Business rules    │
└──────────┬──────────┘
           │
           ▼ (Pass)
┌─────────────────────┐
│ Database            │
│ Constraints         │
├─────────────────────┤
│ • NOT NULL          │
│ • FOREIGN KEY       │
│ • UNIQUE            │
│ • CHECK             │
└──────────┬──────────┘
           │
           ▼ (Pass)
┌─────────────────────┐
│ Data Stored         │
└─────────────────────┘
```

---

## Deployment Architecture

### 1. Standard Deployment

```
┌───────────────────────────────────────────────────┐
│          Production Environment                   │
└───────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│              Load Balancer (Optional)           │
│                   Nginx/HAProxy                 │
└─────────────────┬───────────────────────────────┘
                  │
    ┌─────────────┴─────────────┐
    │                           │
┌───▼────────────┐    ┌─────────▼───────┐
│  Web Server 1  │    │  Web Server 2   │
│   (Primary)    │    │   (Backup)      │
├────────────────┤    ├─────────────────┤
│  Apache 2.4    │    │  Apache 2.4     │
│  PHP 8.2       │    │  PHP 8.2        │
│  App Files     │    │  App Files      │
└───┬────────────┘    └─────────┬───────┘
    │                           │
    └─────────────┬─────────────┘
                  │
        ┌─────────▼─────────┐
        │   MySQL Primary   │
        │   (Read/Write)    │
        └─────────┬─────────┘
                  │
        ┌─────────▼─────────┐
        │   MySQL Replica   │
        │   (Read Only)     │
        └───────────────────┘
```

### 2. File Structure

```
/var/www/html/sprint-estimator/
│
├── index.html                    # Main application
├── config.php                    # Database configuration
├── .htaccess                     # Apache configuration
│
├── api/                          # API endpoints
│   ├── projects.php
│   ├── features.php
│   ├── productivity.php
│   └── import.php
│
├── docs/                         # Documentation
│   ├── DESIGN_DOCUMENT.md
│   ├── TOOL_FEATURES.md
│   ├── ARCHITECTURE.md
│   ├── WORKFLOW.md
│   ├── BENEFITS.md
│   ├── MARKETING_BROCHURE.md
│   └── SALES_MATERIAL.md
│
├── database/                     # Database scripts
│   ├── sprint_estimator.sql
│   ├── database-update.sql
│   └── database-defects-update.sql
│
├── templates/                    # Excel templates
│   └── generate_complete_template.html
│
└── README.md                     # Installation guide
```

### 3. Scalability Architecture

```
┌─────────────────────────────────────────────────┐
│       Scalability Progression                   │
└─────────────────────────────────────────────────┘

Stage 1: Single Server (< 100 users)
┌──────────────────────┐
│   All-in-One Server  │
│  ┌────────────────┐  │
│  │ Apache + PHP   │  │
│  └────────────────┘  │
│  ┌────────────────┐  │
│  │     MySQL      │  │
│  └────────────────┘  │
└──────────────────────┘

Stage 2: Separated Database (100-500 users)
┌──────────────────────┐     ┌──────────────────┐
│    Web Server        │────→│  Database Server │
│  ┌────────────────┐  │     │  ┌────────────┐  │
│  │ Apache + PHP   │  │     │  │   MySQL    │  │
│  └────────────────┘  │     │  └────────────┘  │
└──────────────────────┘     └──────────────────┘

Stage 3: Load Balanced (500-2000 users)
                ┌──────────────┐
                │Load Balancer │
                └───────┬──────┘
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
    ┌────────┐     ┌────────┐     ┌────────┐
    │ Web 1  │     │ Web 2  │     │ Web 3  │
    └───┬────┘     └───┬────┘     └───┬────┘
        └──────────────┼──────────────┘
                       ▼
              ┌────────────────┐
              │ Database Cluster│
              └────────────────┘

Stage 4: Distributed (2000+ users)
                ┌──────────────┐
                │  CDN/Cache   │
                └───────┬──────┘
                        │
                ┌───────▼──────┐
                │Load Balancer │
                └───────┬──────┘
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
    ┌────────┐     ┌────────┐     ┌────────┐
    │ Web 1  │     │ Web 2  │     │ Web N  │
    └───┬────┘     └───┬────┘     └───┬────┘
        │              │              │
        └──────────────┼──────────────┘
                       ▼
              ┌────────────────┐
              │  Redis Cache   │
              └───────┬────────┘
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
    ┌────────┐  ┌────────┐  ┌────────┐
    │DB Shard│  │DB Shard│  │DB Shard│
    │   1    │  │   2    │  │   N    │
    └────────┘  └────────┘  └────────┘
```

---

## Performance Architecture

### 1. Optimization Strategies

```
┌─────────────────────────────────────────────────┐
│         Performance Optimization                │
└─────────────────────────────────────────────────┘

Frontend Optimization
├─ Code Splitting
│  └─ Load components on demand
├─ Asset Optimization
│  ├─ CDN for libraries (Tailwind, Chart.js)
│  ├─ Minified JavaScript
│  └─ Compressed CSS
├─ Rendering Optimization
│  ├─ Virtual DOM patterns
│  ├─ Minimal DOM manipulation
│  └─ Event delegation
└─ Caching
   ├─ Browser cache headers
   └─ LocalStorage for state

Backend Optimization
├─ Database Queries
│  ├─ Indexed columns
│  ├─ Prepared statements (cached plans)
│  ├─ JOIN optimization
│  └─ Aggregate queries (vs. multiple queries)
├─ Connection Pooling
│  └─ Persistent connections
├─ Response Optimization
│  ├─ GZIP compression
│  └─ Minimal JSON payloads
└─ Caching (Future)
   ├─ Redis for statistics
   └─ Query result caching

Database Optimization
├─ Schema Design
│  ├─ Normalized tables
│  ├─ Appropriate data types
│  └─ Indexed foreign keys
├─ Query Optimization
│  ├─ EXPLAIN analysis
│  ├─ Index hints
│  └─ Query rewriting
└─ Maintenance
   ├─ Regular ANALYZE
   ├─ Index rebuilding
   └─ Data archival
```

---

## Monitoring Architecture

### 1. System Health Monitoring

```
┌─────────────────────────────────────────────────┐
│           Monitoring Stack                      │
└─────────────────────────────────────────────────┘

Application Logs
├─ Apache Error Log
│  └─ /var/log/apache2/error.log
├─ Apache Access Log
│  └─ /var/log/apache2/access.log
└─ PHP Error Log
   └─ /var/log/php/error.log

Database Monitoring
├─ Slow Query Log
├─ Connection Count
├─ Table Sizes
└─ Index Usage

Performance Metrics
├─ Response Time
├─ Request Rate
├─ Error Rate
└─ Resource Usage
   ├─ CPU
   ├─ Memory
   └─ Disk I/O
```

---

**END OF ARCHITECTURE DOCUMENTATION**
