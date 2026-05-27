# InvoiceFlow AI

> Enterprise AI Invoice Processing Automation System

Platform SaaS enterprise untuk otomasi pemrosesan invoice end-to-end berbasis AI. Mengotomasi seluruh siklus accounts payable — dari ingesti invoice multi-channel, ekstraksi data via OCR dan AI, validasi, deteksi duplikat, approval workflow, sinkronisasi ERP, hingga pelacakan pembayaran — dengan arsitektur event-driven microservices yang scalable.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Services](#services)
- [Invoice Processing Pipeline](#invoice-processing-pipeline)
- [Performance Targets](#performance-targets)
- [Success Metrics](#success-metrics)
- [ERP Integrations](#erp-integrations)
- [Security & Compliance](#security--compliance)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Documentation](#documentation)

---

## Overview

InvoiceFlow AI menyelesaikan masalah utama tim keuangan enterprise: pemrosesan invoice manual yang lambat, mahal, dan rawan error. Platform ini mengotomasi seluruh pipeline AP dengan target:

| Metric | Target |
|---|---|
| Straight-Through Processing | ≥ 90% |
| Average Processing Time | ≤ 2 menit |
| AI Extraction Accuracy | ≥ 98% |
| Duplicate Payment Rate | ≤ 0.1% |
| Manual AP Work Reduction | ≥ 50% |
| System Uptime | ≥ 99.9% |

**Target pengguna:** Mid-market enterprises, large enterprises, shared service finance teams, BPO finance operations, multi-entity organizations, dan global AP teams.

---

## Key Features

### Invoice Ingestion Multi-Channel
Terima invoice dari 7 channel: email inbox monitoring, drag-and-drop upload, vendor portal, REST API, mobile upload, SFTP batch, dan ERP-triggered import. Mendukung format PDF, PNG/JPG, TIFF, XML invoice, dan EDI.

### AI-Powered OCR & Extraction
Pipeline OCR dengan preprocessing OpenCV (deskew, denoise, enhance) menggunakan PaddleOCR sebagai primary dan AWS Textract sebagai fallback. Ekstraksi field menggunakan LayoutLM/Donut untuk document understanding dan fine-tuned BERT untuk entity extraction — dengan confidence scoring per field.

### Duplicate Invoice Detection
Tiga metode deteksi komplementer: exact matching via Redis O(1), fuzzy matching via Levenshtein + proximity, dan embedding similarity via sentence-transformers. Klasifikasi tiga level risiko: `exact_duplicate`, `probable_duplicate`, `suspicious_duplicate`.

### Approval Workflow Engine
Temporal-based workflow dengan rule-based routing (amount threshold, department, vendor category, GL code), multi-level approval, SLA escalation otomatis, dan delegation support.

### ERP Integration
Adapter pattern untuk 7 sistem ERP: SAP, Oracle NetSuite, Microsoft Dynamics, QuickBooks, Xero, Workday, dan Odoo. Mendukung vendor sync, PO validation, GL coding, payment sync, dan journal creation.

### Human-in-the-Loop Review
Antrian review terpisah per exception type dengan tampilan side-by-side dokumen asli vs. data ekstraksi. Koreksi AP Clerk otomatis disimpan sebagai training signal untuk vendor learning model.

### Audit Trail & Compliance
Immutable append-only audit log (PostgreSQL RULE mencegah UPDATE/DELETE). Mendukung SOC 2, GDPR, SOX, dan ISO 27001. Retensi log minimal 7 tahun dengan GDPR anonymization.

---

## Architecture

Event-driven microservices architecture dengan hybrid stack: NestJS untuk business logic dan Python FastAPI untuk AI/OCR services.

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                            │
│  React/Next.js Web App │ Vendor Portal │ Mobile │ APIs       │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS / REST / WebSocket
┌──────────────────────────────▼──────────────────────────────┐
│                  API GATEWAY (NestJS)                        │
│  Auth │ Rate Limiting │ Virus Scan │ Format Validation       │
└──────┬──────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                   KAFKA EVENT BUS                            │
│  invoice.received │ invoice.ocr_completed │ invoice.extracted│
│  invoice.validated │ invoice.approved │ invoice.erp_posted   │
└──────┬──────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                 MICROSERVICES LAYER                          │
│  OCR Service (Python)  │  AI Extraction (Python)            │
│  Validation (NestJS)   │  Duplicate Detection (Python)      │
│  Workflow Engine (Temporal) │ ERP Connector (NestJS)        │
│  Notification (NestJS) │  Audit (NestJS) │ Payment (NestJS) │
│  Auth (NestJS)         │  Analytics (NestJS)                │
└──────┬──────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                    DATA LAYER                                │
│  PostgreSQL │ Redis │ Elasticsearch │ Object Storage (S3)   │
└──────┬──────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                  EXTERNAL SYSTEMS                            │
│  SAP │ NetSuite │ MS Dynamics │ QuickBooks │ Xero │ Workday │ Odoo │
└──────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React, Next.js, TypeScript, TailwindCSS |
| **API Gateway / Business Logic** | Node.js, NestJS, TypeScript |
| **AI / OCR Services** | Python, FastAPI, PyTorch, Hugging Face Transformers |
| **OCR** | PaddleOCR, AWS Textract, OpenCV |
| **AI Models** | LayoutLM, Donut, fine-tuned BERT, sentence-transformers |
| **Workflow Orchestration** | Temporal |
| **Event Bus** | Apache Kafka |
| **Primary Database** | PostgreSQL |
| **Cache / Session** | Redis |
| **Search** | Elasticsearch |
| **Object Storage** | AWS S3 / GCP Cloud Storage |
| **Infrastructure** | Docker, Kubernetes, Terraform |
| **Cloud** | AWS / Azure / GCP |
| **Observability** | Prometheus, Grafana, OpenTelemetry, ELK Stack |

---

## Services

| Service | Stack | Responsibility |
|---|---|---|
| `api-gateway` | NestJS | Unified API access, file ingestion, auth middleware |
| `auth-service` | NestJS | JWT RS256, RBAC, SSO SAML/OAuth2, MFA |
| `ocr-service` | Python FastAPI | PaddleOCR + Textract pipeline, preprocessing |
| `ai-extraction-service` | Python FastAPI | LayoutLM + BERT entity extraction, vendor learning |
| `validation-engine` | NestJS | Field validation, math consistency, PO matching |
| `duplicate-detection-service` | Python FastAPI | Exact/fuzzy/embedding duplicate detection |
| `workflow-engine` | Temporal + NestJS | Invoice state machine, approval routing, SLA |
| `erp-connector-service` | NestJS | 7 ERP adapters, retry, circuit breaker |
| `notification-service` | NestJS | Multi-channel delivery, digest aggregation |
| `audit-service` | NestJS | Immutable audit log, GDPR anonymization |
| `payment-service` | NestJS | Payment tracking, aging detection |
| `analytics-service` | NestJS | Dashboard, KPIs, workflow analytics |

---

## Invoice Processing Pipeline

```
Invoice Input (email / upload / API / SFTP / vendor portal)
    ↓
Virus Scan + Format Validation
    ↓
Object Storage + Kafka: invoice.received
    ↓
OCR Processing (PaddleOCR → Textract fallback)
    ↓
AI Entity Extraction (LayoutLM + BERT)
    ↓
Validation Engine (mandatory fields, math, PO matching)
    ↓
Duplicate Detection (exact / fuzzy / embedding)
    ↓
[Exception Queue] ← low confidence / validation error / duplicate
    ↓
Approval Workflow (rule-based routing, SLA escalation)
    ↓
ERP Posting (adapter pattern, exponential backoff)
    ↓
Payment Tracking
    ↓
Notifications + Audit Logging
```

**Invoice States:** `received` → `ocr_processing` → `ai_extraction` → `validation` → `duplicate_review` → `exception_review` → `approval_pending` → `approved` → `erp_posted` → `payment_scheduled` → `payment_processing` → `paid` → `archived`

---

## Performance Targets

| Metric | Target |
|---|---|
| OCR processing | < 15 detik |
| API response latency | < 300 ms |
| Workflow state transition | < 5 detik |
| ERP synchronization | < 30 detik |
| Duplicate detection | < 3 detik |
| Notification delivery | < 60 detik |
| System uptime | ≥ 99.9% / bulan |

---

## Success Metrics

### Operational KPIs
- Invoices processed per day
- Average processing time
- Approval turnaround time
- Exception handling rate

### AI KPIs
- OCR accuracy rate
- Extraction confidence distribution
- False duplicate rate
- Model precision/recall

### Financial KPIs
- AP processing cost reduction
- Duplicate payment savings
- Early-payment discount capture rate

### Reliability KPIs
- System uptime
- Kafka queue latency
- ERP sync success rate (target ≥ 99%)

---

## ERP Integrations

| ERP System | Vendor Sync | PO Validation | GL Coding | Payment Sync | Journal Creation |
|---|:---:|:---:|:---:|:---:|:---:|
| SAP | ✓ | ✓ | ✓ | ✓ | ✓ |
| Oracle NetSuite | ✓ | ✓ | ✓ | ✓ | ✓ |
| Microsoft Dynamics | ✓ | ✓ | ✓ | ✓ | ✓ |
| QuickBooks | ✓ | ✓ | ✓ | ✓ | ✓ |
| Xero | ✓ | ✓ | ✓ | ✓ | ✓ |
| Workday | ✓ | ✓ | ✓ | ✓ | ✓ |
| Odoo | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## Security & Compliance

### Authentication & Authorization
- SSO via SAML 2.0 (Okta, Azure AD, Google Workspace)
- OAuth2/OIDC dengan PKCE
- TOTP-based MFA
- JWT RS256 dengan refresh token rotation
- RBAC dengan 8 roles: AP Clerk, Finance Manager, Procurement Officer, CFO/Controller, Auditor, Vendor, System Admin, AI Operations Admin

### Data Security
- Enkripsi at rest: AES-256
- Enkripsi in transit: TLS 1.2+
- Banking details tokenization (tidak pernah disimpan plaintext)
- Multi-tenant data isolation (tenant ID di setiap query)
- Rate limiting per tenant via Redis

### Compliance
- **SOC 2** — security, availability, confidentiality controls
- **GDPR** — data anonymization, right to erasure, consent management
- **SOX** — immutable audit trail, financial controls
- **ISO 27001** — information security management

### Audit Trail
Immutable append-only audit log mencatat: field edits, approval actions, payment actions, login activity, workflow transitions, ERP sync events. Retensi minimal 7 tahun.

---

## Getting Started

### Prerequisites

- Node.js 20+
- Python 3.11+
- Docker & Docker Compose
- Kubernetes (untuk production)
- Kafka, PostgreSQL, Redis, Elasticsearch

### Development Setup

```bash
# Clone repository
git clone <repository-url>
cd invoiceflow-ai

# Install dependencies (monorepo)
pnpm install

# Install Python dependencies
cd services/ocr-service && pip install -r requirements.txt
cd services/ai-extraction-service && pip install -r requirements.txt
cd services/duplicate-detection-service && pip install -r requirements.txt

# Setup environment variables
cp .env.example .env

# Start infrastructure (Kafka, PostgreSQL, Redis, Elasticsearch)
docker-compose up -d

# Run database migrations
pnpm run db:migrate

# Start all services (development)
pnpm run dev
```

### Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/invoiceflow

# Redis
REDIS_URL=redis://localhost:6379

# Kafka
KAFKA_BROKERS=localhost:9092

# Elasticsearch
ELASTICSEARCH_URL=http://localhost:9200

# Object Storage
AWS_S3_BUCKET=invoiceflow-documents
AWS_REGION=ap-southeast-1

# Auth
JWT_PRIVATE_KEY=<RS256 private key>
JWT_PUBLIC_KEY=<RS256 public key>

# OCR
AWS_TEXTRACT_REGION=ap-southeast-1

# Notifications
SENDGRID_API_KEY=<key>
SLACK_WEBHOOK_URL=<url>
TWILIO_ACCOUNT_SID=<sid>
TWILIO_AUTH_TOKEN=<token>
```

---

## Project Structure

```
invoiceflow-ai/
├── services/
│   ├── api-gateway/          # NestJS — unified API, file ingestion
│   ├── auth-service/         # NestJS — JWT, RBAC, SSO
│   ├── ocr-service/          # Python FastAPI — PaddleOCR + Textract
│   ├── ai-extraction-service/ # Python FastAPI — LayoutLM + BERT
│   ├── validation-engine/    # NestJS — field validation, PO matching
│   ├── duplicate-detection-service/ # Python FastAPI — exact/fuzzy/embedding
│   ├── workflow-engine/      # NestJS + Temporal — approval orchestration
│   ├── erp-connector-service/ # NestJS — 7 ERP adapters
│   ├── notification-service/ # NestJS — multi-channel notifications
│   ├── audit-service/        # NestJS — immutable audit log
│   ├── payment-service/      # NestJS — payment tracking
│   └── analytics-service/    # NestJS — dashboard, KPIs
├── packages/
│   ├── shared-types/         # TypeScript types, Kafka event contracts
│   └── kafka-client/         # Shared Kafka producer/consumer utilities
├── infra/
│   ├── kubernetes/           # K8s manifests, HPA configs
│   ├── terraform/            # Infrastructure as code
│   └── docker-compose.yml    # Local development stack
├── .kiro/
│   └── specs/
│       └── invoiceflow-ai/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
└── PRD.md
```

---

## Documentation

| Dokumen | Deskripsi |
|---|---|
| [PRD.md](./PRD.md) | Product Requirements Document lengkap |
| [requirements.md](./.kiro/specs/invoiceflow-ai/requirements.md) | Functional requirements dengan acceptance criteria |
| [design.md](./.kiro/specs/invoiceflow-ai/design.md) | Technical design, data models, API contracts, correctness properties |
| [tasks.md](./.kiro/specs/invoiceflow-ai/tasks.md) | Implementation task list dengan property-based tests |

---

## User Roles

| Role | Akses Utama |
|---|---|
| AP Clerk | Review invoice, resolve exceptions, koreksi ekstraksi |
| Finance Manager | Approve invoice, monitor workflow, lihat analytics |
| Procurement Officer | Validasi PO matching |
| CFO/Controller | Financial oversight, full analytics |
| Auditor | Audit trail, compliance review, export data |
| Vendor | Submit invoice, tracking pembayaran |
| System Admin | Konfigurasi, integrasi, user management |
| AI Operations Admin | Monitor OCR accuracy, model performance |

---

## Notification Events

| Event | Trigger | Channel |
|---|---|---|
| Approval Request | Invoice masuk workflow | Email, Slack, Teams, in-app |
| Duplicate Alert | Duplikat terdeteksi | Email, in-app |
| OCR Failure | Confidence di bawah threshold | Email, in-app |
| SLA Escalation | Approver tidak merespons | Email, Slack, Teams |
| ERP Sync Failure | Gagal posting ke ERP | Email, webhook |
| Payment Completed | Pembayaran berhasil | Email, in-app |

---

## Future Roadmap

- **AI Enhancements** — self-learning extraction models, predictive fraud detection, autonomous reconciliation
- **Advanced Automation** — touchless invoice processing, AI approval recommendations, spend anomaly detection, cash flow forecasting
- **Vendor Collaboration** — supplier self-service portal, dispute management, vendor onboarding automation
- **Globalization** — multilingual support, regional tax engines, international payment support

---

*InvoiceFlow AI — Transforming accounts payable from a cost center into a strategic advantage.*
