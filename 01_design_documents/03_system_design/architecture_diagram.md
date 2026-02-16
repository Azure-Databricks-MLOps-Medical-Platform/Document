# 2.1 아키텍처 구성도 (Architecture Diagram)

> **Project:** Azure-Databricks Unified Data Hub  
> **Version:** 1.0  
> **Last Updated:** 2025.12.24  

---

## 1. 전체 시스템 아키텍처 (System Architecture Overview)

```mermaid
graph TB
    subgraph INPUT["INPUT LAYER"]
        direction TB
        TAB["Ambulance Tablet<br/>(React/TypeScript)"]
        NHIS["National Medical DB<br/>(NHIS/HIRA)"]
    end

    subgraph INGESTION["INGESTION LAYER"]
        direction TB
        TEL["Express Telemetry Server<br/>(:5174)"]
        BFF["Integration API (BFF)<br/>(:8080)"]
    end

    subgraph STORAGE["STORAGE LAYER"]
        direction TB
        BLOB["Azure Blob Storage<br/>(Append Blob, CSV)"]
        ADLS["Azure Data Lake<br/>Storage Gen2"]
    end

    subgraph PROCESS["PROCESSING LAYER (Azure Databricks)"]
        direction TB
        subgraph MEDALLION["Medallion Architecture (Delta Lake)"]
            direction LR
            BRONZE["Bronze Layer<br/>(Raw: JSON/CSV)"]
            SILVER["Silver Layer<br/>(Cleaned/Filtered)"]
            GOLD["Gold Layer<br/>(Aggregated/AI)"]
        end
        MLFLOW["MLflow<br/>(Experiment Tracking<br/>Model Registry)"]
    end

    subgraph AI["AI/ML LAYER"]
        direction TB
        GMAI["GMAI-VL<br/>(Medical VLM)"]
        BIOMED["BioMedCLIP<br/>(Medical Imaging)"]
        OAI["OpenAI API<br/>(Clinical Reasoning)"]
        JUDGE["LLM-as-a-Judge<br/>(Quality Eval)"]
    end

    subgraph OUTPUT["OUTPUT LAYER"]
        direction TB
        ERDB["ER Dashboard<br/>(React/TypeScript)"]
    end

    subgraph SECURITY["SECURITY LAYER"]
        direction LR
        KV["Azure Key Vault"]
        AAD["Azure AD<br/>(Entra ID)"]
    end

    %% Connections
    TAB -->|"POST /telemetry"| TEL
    NHIS -->|"API"| ADLS
    TEL -->|"AppendBlob"| BLOB
    BLOB --> ADLS
    ADLS --> BRONZE
    BRONZE --> SILVER
    SILVER --> GOLD
    GOLD --> MLFLOW
    MLFLOW --> GMAI
    MLFLOW --> BIOMED
    GOLD -->|"ML Model"| OAI
    OAI -->|"AI Result"| GOLD
    GMAI --> JUDGE
    ERDB -->|"POST /api/ai/*"| BFF
    BFF -->|"SQL Query"| GOLD
    BFF -.->|"On-demand SOAP (확장)"| OAI
    KV -.->|"Secrets"| PROCESS
    KV -.->|"Secrets"| INGESTION
    AAD -.->|"Auth"| OUTPUT

    %% Styling
    style INPUT fill:#dbeafe,stroke:#3b82f6,stroke-width:2px
    style INGESTION fill:#fef3c7,stroke:#f59e0b,stroke-width:2px
    style STORAGE fill:#d1fae5,stroke:#10b981,stroke-width:2px
    style PROCESS fill:#fef2f2,stroke:#ef4444,stroke-width:2px
    style MEDALLION fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style AI fill:#f5f3ff,stroke:#8b5cf6,stroke-width:2px
    style OUTPUT fill:#ecfdf5,stroke:#059669,stroke-width:2px
    style SECURITY fill:#fdf2f8,stroke:#ec4899,stroke-width:1px,stroke-dasharray: 3 3
```

---

## 2. 레이어별 상세

### 2.1 Input Layer

| 컴포넌트 | 기술 | 역할 |
|---|---|---|
| Ambulance Tablet | React 18 + TypeScript + Vite + TailwindCSS | 환자 바이탈 수집 UI, 병원 이송 연계 |
| National Medical DB | NHIS, HIRA 표준 데이터 | MCMC 합성 데이터 소스, 메타데이터 참조 |

### 2.2 Ingestion Layer

| 컴포넌트 | 기술 | 역할 | 엔드포인트 |
|---|---|---|---|
| Telemetry Server | Express.js (Node.js) | JSON → CSV 변환, Blob → ADLS Gen2 적재 | `POST /telemetry`, `POST /telemetry-log` |
| Integration API (BFF) | Express.js / Functions (권장) | ER Dashboard 요청을 중계하여 Databricks SQL 조회 및 Azure OpenAI 연동(확장) | `POST /api/ai/analysis`, `POST /api/ai/summary`, `POST /api/soap` |

### 2.3 Storage Layer

| 컴포넌트 | 기술 | 저장 형태 |
|---|---|---|
| Blob Storage | Azure Append Blob | CSV (날짜별 파티셔닝: `year=YYYY/month=MM/day=DD/telemetry.csv`) |
| ADLS Gen2 | Azure Data Lake Storage | 계층적 네임스페이스, Delta Lake 포맷 |

### 2.4 Processing Layer

| 레이어 | 데이터 상태 | 처리 내용 |
|---|---|---|
| **Bronze** | Raw (JSON/CSV/Parquet) | 원본 그대로 적재 |
| **Silver** | Cleaned | HL7 CDA 파싱, DICOM 메타데이터 추출, 익명화, 필터링 |
| **Gold** | Aggregated | 데이터 결합, AI 추론 결과 통합, 최종 분석 데이터셋 |

### 2.5 AI/ML Layer

| 모델 | 역할 | 입력 | 출력 |
|---|---|---|---|
| GMAI-VL | 의료 영상+텍스트 통합 이해 | Gold Layer 데이터 | 멀티모달 추론 결과 |
| BioMedCLIP | 의료 영상 Fine-tuning | CT/MRI DICOM | 영상 해석 |
| OpenAI API | SOAP 노트 생성 | 통합 분석 데이터 | `P2T2.ai_results.openai_soap_notes` |
| LLM-as-a-Judge | 품질 검증 | AI 생성 결과 | 신뢰도 점수 |

### 2.6 Output Layer

| 컴포넌트 | 기술 | 역할 |
|---|---|---|
| ER Dashboard | React 18 + TypeScript | 응급실 통합 대시보드 (Paramedic/Hospital View, 연동 API 경유) |
| AI Result Tables | Unity Catalog Delta Table | SOAP/Judge/보정 요약 결과 조회 (`P2T2.ai_results.*`) |

### 2.7 Security Layer

| 컴포넌트 | 역할 | 적용 대상 |
|---|---|---|
| Key Vault | 비밀/키 관리 | Databricks Secret Scope → Key Vault 연동 |
| Entra ID | 사용자 인증 | 태블릿/대시보드 접근 제어 |

---

## 3. 배포 아키텍처 (Deployment Architecture)

### 3.1 리포지토리 구조

```
TEAM06/
├── ambulance-vital-monitor/     # 구급차 바이탈 모니터 앱
│   ├── src/                     # React 소스 코드
│   │   ├── components/          # 재사용 UI 컴포넌트
│   │   ├── sections/            # 페이지 섹션 (6개)
│   │   ├── hooks/               # Custom Hooks (Telemetry, Transfer)
│   │   ├── data/                # 정적 데이터 (병원 목록)
│   │   ├── utils/               # 유틸리티 (바이탈 상태 판정)
│   │   ├── App.tsx              # 메인 앱 엔트리
│   │   ├── types.ts             # TypeScript 타입 정의
│   │   └── constants.ts         # 설정값 상수
│   ├── server/                  # Express 텔레메트리 서버
│   └── dist/                    # 빌드 산출물
│
├── emergency-room-dashboard/    # 응급실 대시보드
│   └── dmd-dashboard/
│       ├── components/          # 뷰 컴포넌트 (5개)
│       ├── services/            # 외부 서비스 연동
│       │   ├── databricksService.ts  # Databricks SQL API
│       │   └── aiService.ts          # Azure OpenAI / BFF 연동 (운영 확장)
│       ├── index.tsx            # 앱 엔트리 + 시나리오 제어
│       └── types.ts             # 타입 정의
│
└── Document/                    # 프로젝트 문서
    ├── 01_design_documents/
    │   ├── 01_governance_overview/
    │   ├── 02_requirements_planning/
    │   ├── 03_system_design/
    │   ├── 04_interface_design/
    │   └── 05_reference_materials/
    ├── 02_experiment_validation/
    └── 03_portfolio/
```

### 3.2 Azure 실제 사용 리소스

| 서비스 | 용도 | 비용 (프로젝트) |
|---|---|---|
| **Azure App Service** ✅ | 프론트엔드 호스팅 | $0 (Free tier) |
| **Azure Key Vault** ✅ | 비밀 관리 | $0 |
| **Azure Databricks** ✅ | 데이터 처리 + ML | $0 (Community Edition) |
| **Azure Front Door** (옵션) | 글로벌 라우팅/가속 | $0 ~ 소액 (트래픽 기반) |

---

