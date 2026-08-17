# reconNext
Reconcillation Engine Migration &amp; Enhancement

## Updated Architecture with React


                         ┌─────────────────────────────┐
                         │      React Frontend         │
                         │                             │
                         │  Login / Dashboard          │
                         │  File Upload                │
                         │  Validation                 │
                         │  Reconciliation             │
                         │  Results                    │
                         │  Exceptions                 │
                         └──────────────┬──────────────┘
                                        │
                                   HTTPS / REST
                                        │
                                        ▼
                         ┌─────────────────────────────┐
                         │       API / Controller      │
                         │                             │
                         │ ReconciliationController    │
                         │ Upload APIs                 │
                         │ Validation APIs             │
                         │ Result APIs                 │
                         └──────────────┬──────────────┘
                                        │
                                        ▼
                         ┌─────────────────────────────┐
                         │     ReconciliationService   │
                         │                             │
                         │ Job Management              │
                         │ Processing Orchestration    │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────┴──────────────┐
                         │                             │
                         ▼                             ▼
              ┌─────────────────────┐       ┌─────────────────────┐
              │   File Processing   │       │ Reconciliation      │
              │                     │       │ Engine              │
              │ CSV Parser          │       │                     │
              │ Excel Parser        │       │ Match Engine        │
              │ Validation          │       │ Matching Rules      │
              │ Normalization       │       │ Exact Match         │
              └──────────┬──────────┘       │ Composite Match     │
                         │                  │ Fuzzy Match         │
                         │                  └──────────┬──────────┘
                         │                             │
                         └──────────────┬──────────────┘
                                        ▼
                         ┌─────────────────────────────┐
                         │        Repository Layer     │
                         │                             │
                         │  ReconciliationJobRepository│
                         │ Validation Repository       │
                         │ Result Repository           │
                         └──────────────┬──────────────┘
                                        │
                                        ▼
                         ┌─────────────────────────────┐
                         │          MongoDB            │
                         │                             │
                         │Jobs                         │
                         │Transactions                 │
                         │Validation Results           │
                         │Reconciliation Results       │
                         │Exceptions                   │
                         └─────────────────────────────┘


Spring Boot Application Structure- 

recon-engine/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/company/recon/
│   │   │       │
│   │   │       ├── ReconApplication.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── ReconciliationController.java
│   │   │       │
│   │   │       ├── service/
│   │   │       │   └── ReconciliationService.java
│   │   │       │
│   │   │       ├── engine/
│   │   │       │   ├── ReconciliationEngine.java
│   │   │       │   ├── MatchEngine.java
│   │   │       │   └── MatchingRule.java
│   │   │       │
│   │   │       ├── parser/
│   │   │       │   ├── CsvFileParser.java
│   │   │       │   └── ExcelFileParser.java
│   │   │       │
│   │   │       ├── model/
│   │   │       │   ├── ReconciliationJob.java
│   │   │       │   ├── TransactionRecord.java
│   │   │       │   └── ReconciliationResult.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   └── ReconciliationJobRepository.java
│   │   │       │
│   │   │       └── exception/
│   │   │           └── GlobalExceptionHandler.java
│   │   │
│   │   └── resources/
│   │       └── application.yml
│   │
│   └── test/
│
├── pom.xml
└── README.md
│
└── frontend/
    │
    ├── src/
    │   ├── components/
    │   │   ├── common/
    │   │   ├── table/
    │   │   ├── modal/
    │   │   └── loader/
    │   │
    │   ├── pages/
    │   │   ├── Login/
    │   │   ├── Dashboard/
    │   │   ├── FileUpload/
    │   │   ├── Validation/
    │   │   ├── Reconciliation/
    │   │   ├── Results/
    │   │   └── Exceptions/
    │   │
    │   ├── services/
    │   │   ├── uploadService.ts
    │   │   ├── validationService.ts
    │   │   └── reconciliationService.ts
    │   │
    │   ├── hooks/
    │   ├── models/
    │   ├── utils/
    │   ├── routes/
    │   └── App.tsx
    │
    ├── package.json
    └── README.md


## React Developer Responsibility Against Roadmap

| Sprint  | Existing Backend                      | React Developer Addition                                     |
| ------- | ------------------------------------- | ------------------------------------------------------------ |
| **S1**  | Project/controller/service foundation | React setup, routing, layout, reusable components, API layer |
| **S2**  | CSV/Excel parsing & validation        | File upload, drag/drop, file validation, upload status       |
| **S3**  | Header/schema validation              | File preview, header mapping, schema validation UI           |
| **S4**  | Data quality & duplicates             | Validation errors, warnings, duplicate records UI            |
| **S5**  | Cross-upload validation               | Validation dashboard, summary, errors, pagination/export     |
| **S6**  | Reconciliation foundation             | Reconciliation setup, source selection, job creation         |
| **S7**  | Composite matching                    | Matching configuration and reconciliation results            |
| **S8**  | Fuzzy matching                        | Match score, candidate comparison, review UI                 |
| **S9**  | UPI/business exceptions               | Exception dashboard, details, status management              |
| **S10** | E2E/performance/production            | Final dashboard, filters, exports, UI optimization, E2E      |



### Key principle

React
  │
  │ REST API
  ▼
Controller
  │
  ▼
Service
  │
  ▼
Reconciliation Engine
  │
  ▼
Repository
  │
  ▼
MongoDB



React should primarily handle:

* Presentation
* User interaction
* Form validation
* API consumption
* State management
* Filtering/sorting/pagination
* Dashboards
* Error/status display



