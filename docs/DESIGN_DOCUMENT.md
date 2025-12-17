# Sprint Estimator V4 - Design Document

## Document Information
- **Version:** 4.4
- **Last Updated:** December 2025
- **Status:** Production Ready

---

## 1. Executive Summary

Sprint Estimator V4 is a comprehensive web-based project estimation and productivity tracking tool designed for software development teams. The system enables teams to estimate story points, track productivity metrics, and generate statistical control charts for process improvement.

### Key Capabilities
- Sprint/Feature estimation using story points methodology
- Real-time productivity tracking and metrics calculation
- Statistical Process Control (SPC) charts with UCL/LCL
- Defect Removal Efficiency (DRE) tracking
- Bulk import from Excel/CSV for easy data migration
- Phase-wise effort distribution and tracking

---

## 2. System Overview

### 2.1 Purpose
The Sprint Estimator addresses critical challenges in software project management:
- Accurate sprint planning and estimation
- Real-time productivity measurement
- Historical data analysis for process improvement
- Standardized metrics across teams
- Data-driven decision making

### 2.2 Target Users
- **Scrum Masters:** Sprint planning, velocity tracking
- **Project Managers:** Resource planning, effort estimation
- **Development Teams:** Story point estimation, workload distribution
- **QA Managers:** Defect tracking and removal efficiency
- **Leadership:** Project health monitoring, productivity trends

---

## 3. Technical Design

### 3.1 Technology Stack

#### Frontend
- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first responsive design
- **Vanilla JavaScript** - No framework dependencies
- **Chart.js** - Interactive statistical control charts

#### Backend
- **PHP 8.2+** - Server-side logic
- **MySQL 8.0+** - Relational database
- **RESTful API** - JSON-based communication

#### Infrastructure
- **Apache/Nginx** - Web server
- **Linux** - Operating system
- **UTF-8** - Character encoding

### 3.2 Database Design

#### Entity Relationship Model

```
┌─────────────────┐
│    PROJECTS     │
├─────────────────┤
│ id (PK)         │
│ name            │
│ description     │
│ created_at      │
│ updated_at      │
└────────┬────────┘
         │
         │ 1:N
         │
┌────────▼────────────────────┐
│        FEATURES             │
├─────────────────────────────┤
│ id (PK)                     │
│ project_id (FK)             │
│ name                        │
│ org_productivity            │
│ man_days_hours              │
│ total_story_points          │
│ total_man_days              │
│ estimated_start_date        │
│ target_end_date             │
│ actual_req_man_days         │
│ actual_design_man_days      │
│ actual_dev_man_days         │
│ actual_testing_man_days     │
│ actual_pm_man_days          │
│ actual_total_man_days       │
│ sit_defects                 │
│ uat_defects                 │
│ defect_removal_efficiency   │
│ created_at                  │
│ updated_at                  │
└──────┬──────────────────────┘
       │
       │ 1:N
       │
┌──────▼──────────────────┐
│    USER_STORIES         │
├─────────────────────────┤
│ id (PK)                 │
│ feature_id (FK)         │
│ title                   │
│ hours                   │
│ man_days                │
│ story_points            │
│ estimated_start_date    │
│ target_end_date         │
│ created_at              │
└──┬──────────────────────┘
   │
   │ 1:1
   │
┌──▼──────────────────────┐
│  PRODUCTIVITY_DATA      │
├─────────────────────────┤
│ id (PK)                 │
│ feature_id (FK)         │
│ story_id (FK)           │
│ hours_taken             │
│ efforts_man_days        │
│ actual_start_date       │
│ actual_end_date         │
│ is_completed            │
│ productivity            │
│ created_at              │
│ updated_at              │
└─────────────────────────┘
```

#### Key Constraints
- **CASCADE DELETE:** Removing a project deletes all features, stories, and productivity data
- **UNIQUE:** (feature_id, story_id) in productivity_data prevents duplicate entries
- **NOT NULL:** Critical fields like name, hours, story_points

---

## 4. Core Algorithms

### 4.1 Story Point Calculation

```
Story Points = Man Days × Organization Productivity

Where:
- Man Days = Estimated Hours ÷ Man Days Hours
- Organization Productivity = Team's velocity factor (typically 1.0 - 3.0)
```

**Example:**
```
Story: "Login Page"
Estimated Hours: 16
Man Days Hours: 8
Org Productivity: 2.0

Calculation:
Man Days = 16 ÷ 8 = 2.0
Story Points = 2.0 × 2.0 = 4.0
```

### 4.2 Phase Distribution Formula

Development effort represents 30% of total project effort:

```
Total Project Man Days = Development Man Days ÷ 0.3

Phase Distribution:
- Requirements:   15% of Total
- Design:         15% of Total
- Development:    30% of Total (input)
- Testing:        25% of Total
- PM:             15% of Total
Total:           100%
```

**Example:**
```
Development MD: 10.0

Calculation:
Total Project MD = 10.0 ÷ 0.3 = 33.33

Requirements:  33.33 × 0.15 = 5.00 MD
Design:        33.33 × 0.15 = 5.00 MD
Development:   10.00 MD (actual)
Testing:       33.33 × 0.25 = 8.33 MD
PM:            33.33 × 0.15 = 5.00 MD
```

### 4.3 Productivity Calculation

```
Productivity = Total Story Points ÷ Actual Development Man Days
```

**Example:**
```
Feature Story Points: 20.0
Actual Dev Man Days: 18.0

Productivity = 20.0 ÷ 18.0 = 1.1111
```

### 4.4 Effort Variance Calculation

```
Effort Variance % = ((Actual Total MD - Estimated Total MD) ÷ Estimated Total MD) × 100
```

**Interpretation:**
- **Negative value:** Under budget (completed in less time)
- **Positive value:** Over budget (took more time)
- **0%:** Exactly on estimate

**Example:**
```
Estimated Total MD: 33.33
Actual Total MD: 40.00

Effort Variance = ((40.00 - 33.33) ÷ 33.33) × 100 = 20.01%
(20% over estimate)
```

### 4.5 On-Time Index Calculation

```
On-Time Index % = (Completed Stories ÷ Total Stories) × 100
```

**Example:**
```
Total Stories: 5
Completed Stories: 4

On-Time Index = (4 ÷ 5) × 100 = 80%
```

### 4.6 Defect Removal Efficiency (DRE)

```
DRE % = (SIT Defects ÷ (SIT Defects + UAT Defects)) × 100
```

**Interpretation:**
- **Higher is better:** More defects caught in testing
- **Industry Standard:** 85%+
- **Best in Class:** 95%+

**Example:**
```
SIT Defects (found in testing): 18
UAT Defects (found by users): 2

DRE = (18 ÷ (18 + 2)) × 100 = 90%
(90% of defects caught before user acceptance)
```

### 4.7 Statistical Process Control (SPC)

For each metric (Productivity, Effort Variance, On-Time Index, DRE):

```
Mean (x̄) = Σ(values) ÷ n

Standard Deviation (σ) = √(Σ(xi - x̄)² ÷ n)

Upper Control Limit (UCL) = Mean + (3 × σ)
Lower Control Limit (LCL) = Mean - (3 × σ)
```

**3-Sigma Rule:**
- 99.7% of values should fall within UCL and LCL
- Values outside control limits indicate process variation
- Used for identifying outliers and process improvements

---

## 5. API Design

### 5.1 RESTful Endpoints

#### Projects API (`api/projects.php`)

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | /api/projects.php | List all projects with stats | - | Array of projects |
| POST | /api/projects.php | Create new project | `{name, description}` | Created project |
| PUT | /api/projects.php | Update project | `{id, name, description}` | Success status |
| DELETE | /api/projects.php | Delete project | `{id}` | Success status |

#### Features API (`api/features.php`)

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | /api/features.php?project_id=N | Get features for project | - | Array of features |
| POST | /api/features.php | Create feature with stories | Feature + Stories | Success + ID |
| PUT | /api/features.php | Update feature/phases/defects | Varies by type | Success status |
| DELETE | /api/features.php | Delete feature | `{id}` | Success status |

#### Productivity API (`api/productivity.php`)

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | /api/productivity.php?feature_id=N | Get productivity data | - | Array of story data |
| POST | /api/productivity.php | Save productivity tracking | Feature + Stories | Success status |

#### Import API (`api/import.php`)

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| POST | /api/import.php | Bulk import from CSV | FormData with file | Import statistics |

### 5.2 Data Formats

#### Project Object
```json
{
  "id": 1,
  "name": "E-Commerce Platform",
  "description": "Online shopping system",
  "featureCount": 5,
  "totalStoryPoints": 120.5,
  "avgProductivity": 1.2345,
  "avgEffortVariance": 12.50,
  "avgOntimeIndex": 85.00,
  "avgDefectRemovalEfficiency": 90.00,
  "productivityStats": { "mean": 1.2345, "ucl": 1.5, "lcl": 0.9, "features": [...] },
  "effortVarianceStats": { "mean": 12.50, "ucl": 30, "lcl": -5, "features": [...] },
  "ontimeIndexStats": { "mean": 85.00, "ucl": 95, "lcl": 75, "features": [...] },
  "dreStats": { "mean": 90.00, "ucl": 98, "lcl": 82, "features": [...] }
}
```

#### Feature Object
```json
{
  "id": 1,
  "name": "User Authentication",
  "orgProductivity": 2.0,
  "manDaysHours": 8.0,
  "totalStoryPoints": 20.5,
  "totalManDays": 10.25,
  "estimatedStartDate": "2025-01-10",
  "targetEndDate": "2025-02-15",
  "productivity": 1.1234,
  "effortVariance": 15.50,
  "ontimeIndex": 80.00,
  "defectRemovalEfficiency": 90.00,
  "sitDefects": 18,
  "uatDefects": 2,
  "phaseBreakdown": {
    "requirement": 5.12,
    "design": 5.12,
    "development": 10.25,
    "testing": 8.54,
    "pm": 5.12,
    "total": 34.15
  },
  "actualPhaseEfforts": {
    "requirement": 6.0,
    "design": 5.5,
    "development": 12.0,
    "testing": 9.0,
    "pm": 5.5,
    "total": 38.0
  },
  "stories": [...]
}
```

---

## 6. Security Considerations

### 6.1 Input Validation
- All numeric inputs validated for positive values
- Date formats validated (YYYY-MM-DD)
- SQL injection prevention via prepared statements
- File upload restricted to CSV only

### 6.2 Data Integrity
- Database transactions for multi-table operations
- Foreign key constraints enforce referential integrity
- Cascade deletes prevent orphaned records
- Unique constraints prevent duplicate entries

### 6.3 Access Control
- Recommend .htaccess authentication for production
- No user-uploaded scripts executed
- CSV parsing without code execution
- Error messages sanitized (no SQL exposure)

---

## 7. Performance Optimization

### 7.1 Database Optimization
- Indexed foreign keys for fast joins
- Single query for project list with aggregations
- Prepared statements reduce parsing overhead
- Connection pooling via persistent connections

### 7.2 Frontend Optimization
- Single-page application (no page reloads)
- Chart reuse (destroy before recreate)
- Minimal DOM manipulation
- CDN-hosted libraries (Tailwind, Chart.js)

### 7.3 Data Transfer
- JSON compression via gzip
- Minimal payload (only required fields)
- Batch operations (bulk import)
- Pagination ready (head_limit, offset support)

---

## 8. Scalability Design

### 8.1 Current Capacity
- **Projects:** Unlimited
- **Features per Project:** Recommended < 100
- **Stories per Feature:** Recommended < 50
- **Concurrent Users:** 10-50 (typical LAMP stack)

### 8.2 Growth Path
- **Database Sharding:** Partition by project_id
- **Read Replicas:** Separate read/write databases
- **Caching:** Redis/Memcached for statistics
- **API Gateway:** Load balancing for horizontal scaling

---

## 9. Error Handling Strategy

### 9.1 Backend Errors
```php
try {
    // Database operations
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => $e->getMessage()]);
}
```

### 9.2 Frontend Errors
```javascript
try {
    const response = await fetch(url);
    if (!response.ok) throw new Error('API error');
} catch (error) {
    alert('Error: ' + error.message);
}
```

### 9.3 Import Validation
- Row-by-row validation with line numbers
- Rollback on any validation failure
- Detailed error messages for user correction
- Transaction-based import (all-or-nothing)

---

## 10. Testing Strategy

### 10.1 Unit Testing
- Story point calculation accuracy
- Phase distribution formulas
- Statistical calculations (mean, std dev)
- Date range validations

### 10.2 Integration Testing
- API endpoint responses
- Database CRUD operations
- Cascade delete behavior
- Transaction rollback scenarios

### 10.3 User Acceptance Testing
- Complete user workflows
- Excel import with various formats
- Chart rendering accuracy
- Mobile responsiveness

---

## 11. Deployment Architecture

```
┌──────────────────────────────────────┐
│          Load Balancer               │
└──────────────┬───────────────────────┘
               │
       ┌───────┴────────┐
       │                │
┌──────▼──────┐  ┌──────▼──────┐
│  Web Server │  │  Web Server │
│   Apache    │  │   Apache    │
│   PHP 8.2   │  │   PHP 8.2   │
└──────┬──────┘  └──────┬──────┘
       │                │
       └────────┬────────┘
                │
       ┌────────▼────────┐
       │  MySQL Server   │
       │    Primary      │
       └────────┬────────┘
                │
       ┌────────▼────────┐
       │  MySQL Server   │
       │    Replica      │
       │   (Read Only)   │
       └─────────────────┘
```

### Deployment Steps
1. Upload application files to web server
2. Configure database credentials in `config.php`
3. Create database and import schema
4. Set file permissions (755 directories, 644 files)
5. Configure web server (Apache/Nginx)
6. Test connectivity and API endpoints
7. Configure backups (daily database dumps)

---

## 12. Maintenance and Monitoring

### 12.1 Database Maintenance
- Weekly backups
- Monthly index optimization
- Quarterly data archival
- Annual capacity planning

### 12.2 Application Monitoring
- Error log monitoring
- API response time tracking
- Disk space alerts
- Database connection pool monitoring

### 12.3 Version Control
- Git-based version control
- Semantic versioning (MAJOR.MINOR.PATCH)
- Database migration scripts
- Rollback procedures documented

---

## 13. Future Enhancements

### 13.1 Planned Features
- User authentication and role-based access
- Project templates for quick setup
- Gantt chart visualization
- Sprint velocity trends
- Team member assignment
- Email notifications
- Export to PDF/Excel
- REST API documentation (Swagger)

### 13.2 Advanced Analytics
- Predictive sprint completion
- Risk assessment scoring
- Burndown/burnup charts
- Cumulative flow diagrams
- Cycle time analysis
- Lead time metrics

---

## 14. Standards and Compliance

### 14.1 Coding Standards
- PSR-12 for PHP code style
- ESLint for JavaScript
- SQL naming conventions (snake_case)
- RESTful API best practices

### 14.2 Data Standards
- ISO 8601 date format (YYYY-MM-DD)
- UTF-8 character encoding
- JSON for data interchange
- Decimal precision (2-4 places)

---

## 15. Change Log

| Version | Date | Changes |
|---------|------|---------|
| 4.4 | Dec 2025 | Added DRE tracking, complete Excel import |
| 4.3 | Nov 2025 | Enhanced productivity metrics |
| 4.2 | Oct 2025 | Added phase-wise efforts |
| 4.1 | Sep 2025 | Basic Excel import |
| 4.0 | Aug 2025 | Statistical control charts |

---

## Document Approval

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Technical Lead | | | |
| Product Owner | | | |
| QA Lead | | | |

---

**END OF DESIGN DOCUMENT**
