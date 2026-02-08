# 📋 Azure-Databricks Unified Data Hub — Project Documentation

> **Powering Real-time Clinical Insights for Emergency Care**  
> **Period:** 2025.12.12 – 2025.12.24 | **Organization:** Microsoft Academy

---
## 👥 Team

| 이름 | 이메일 |
|---|---|
| 김태진 | xgy013@gmail.com |
| 이사빈 | kapitalismho@gmail.com |
| 김도현 | woomee0@gmail.com |

---

## 🏗️ Repository Structure

```
Document/
├── 1.Planning_Requirements/          # Phase 1: 기획 및 요구사항
│   ├── 요구사항정의서(SRS).md          #   기능/비기능 요구사항 정의 (FR-01~08)
│   └── 서비스기획서(SB).md             #   유저 시나리오, 화면 구성, 데이터 흐름
│
├── 2.System_Design/                   # Phase 2: 시스템 설계
│   ├── 아키텍처구성도(Architecture).md  #   7-Layer 시스템 아키텍처, Medallion Architecture
│   └── 시퀀스다이어그램(Sequence).md    #   바이탈 수집 → AI 추론 → 진료 가이드 시퀀스
│
├── 3.Interface/                       # Phase 3: 인터페이스 규격
│   └── 연동규격서(IntegrationSpec).md   #   IF-01~07 API 상세 규격, 데이터 타입 매핑
│
├── 4. Reference_Material/             # 참고 자료
│   ├── AI_Model_Overview.md           #   GMAI-VL, BioMedCLIP, LlaVa-Med 기술 사양
│   ├── Infra.md                       #   Azure 인프라 구성 및 비용 분석
│   └── SyncData.md                    #   참고 데이터셋 및 의료 표준 가이드
│
├── DocumentStandardization.md         # 문서화 표준 가이드 (명명 규칙, 3원칙)
└── ProjectProposal.md                 # 프로젝트 제안서 (전체 개요)
```

---

## 🔗 Related Repositories

| Repository | Description |
|---|---|
| [Ambulance-Vital-Monitor](https://github.com/Azure-Databricks-MLOps-Medical-Platform/Ambulance-Vital-Monitor) | 구급차 실시간 바이탈 모니터링 앱 (React/TypeScript) |
| [Emergency-Room-Dashboard](https://github.com/Azure-Databricks-MLOps-Medical-Platform) | 응급실 통합 대시보드 (AI 분석, SOAP 노트) |

---

## 🧩 System Overview

```mermaid
graph LR
    A["🚑 Ambulance<br/>Vital Monitor"] -->|실시간 바이탈| B["☁️ Azure Cloud<br/>Blob → ADLS Gen2"]
    B -->|Medallion Pipeline| C["🧠 AI/ML Engine<br/>GMAI-VL · OpenAI"]
    C -->|진료 가이드| D["🏥 ER Dashboard"]
```

---

## 🛠️ Key Technologies

| Category | Technology | Role |
|---|---|---|
| **Cloud & Storage** | Azure Data Lake Storage Gen2 | 계층적 네임스페이스 기반 대용량 의료 데이터 저장소 (Delta Lake) |
| | Azure Blob Storage (Append Blob) | 실시간 바이탈 CSV 적재 (날짜별 파티셔닝) |
| | Azure Key Vault | API 키·토큰 등 비밀 관리 (Databricks Secret Scope 연동) |
| | Azure App Service | 프론트엔드 호스팅 (Free Tier) |
| **Data Processing** | Azure Databricks (Spark) | Medallion Architecture (Bronze→Silver→Gold) 파이프라인 |
| | Delta Lake | ACID 트랜잭션 지원 테이블 포맷, 스키마 진화 |
| | Unity Catalog | 데이터 거버넌스, 테이블 접근 제어 (`dmd_ai.*`) |
| **AI / ML** | GMAI-VL | 550만 이미지-텍스트 페어 학습 의료 VLM (Backbone) |
| | BioMedCLIP / LlaVa-Med | 의료 영상 Fine-tuning 및 VQA 기반 임상 추론 |
| | OpenAI API | Gold Layer 데이터 → 진료 가이드 자동 생성 |
| | Google Gemini API | 실시간 SOAP 노트 생성 (`gemini-3-flash-preview`) |
| | LLM-as-a-Judge | AI 생성 결과의 임상적 신뢰도 객관적 검증 |
| **MLOps** | MLflow | Experiment Tracking, Model Registry, CD 파이프라인 |
| **Frontend** | React 18 + TypeScript | 구급차 모니터 / 응급실 대시보드 SPA |
| | Vite | 번들러 및 개발 서버 (HMR) |
| | TailwindCSS | 유틸리티 기반 반응형 UI 스타일링 |
| | Recharts / Lucide | 바이탈 시계열 차트 및 아이콘 시스템 |
| **Backend** | Express.js (Node.js) | 텔레메트리 서버 (:5174), JSON→CSV 변환 및 Blob 적재 |
| **Data Engineering** | MCMC Algorithm | 국가 의료 메타데이터 기반 합성 데이터 생성 |
| | HL7 CDA / DICOM | 표준 임상 문서 파싱 및 의료 영상 메타데이터 추출 |
| **Collaboration** | GitHub, Teams, Notion | 버전 관리, 커뮤니케이션, 문서화 |

| Category | | | |
|---|:---:|:---:|:---:|
| **Cloud & Storage** | [![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com) | [![Delta Lake](https://img.shields.io/badge/Delta_Lake-3.x-00ADD8?logo=delta&logoColor=white)](https://delta.io) | [![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org) |

| **Data & AI/ML** | [![Databricks](https://img.shields.io/badge/Databricks-Spark-FF3621?logo=databricks&logoColor=white)](https://www.databricks.com) | [![MLflow](https://img.shields.io/badge/MLflow-MLOps-0194E2?logo=mlflow&logoColor=white)](https://mlflow.org) | [![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white)](https://openai.com) | 
| | [![Gemini](https://img.shields.io/badge/Gemini-3_Flash-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev) | [![Python](https://img.shields.io/badge/Python-MCMC-3776AB?logo=python&logoColor=white)](https://www.python.org) | |

| **Frontend & Backend** | [![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)](https://react.dev) | [![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org) | [![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?logo=vite&logoColor=white)](https://vitejs.dev) |
| | [![TailwindCSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com) | | |

---

## 📖 Documentation Phases

| Phase | 목표 | 산출물 |
|---|---|---|
| **Phase 1** | "무엇을 만들 것인가" 정의 | 요구사항 정의서, 서비스 기획서 |
| **Phase 2** | "어떻게 만들 것인가" 설계 | 아키텍처 구성도, 시퀀스 다이어그램 |
| **Phase 3** | "시스템 간 어떻게 연결되는가" 규격화 | 연동 규격서 (7개 인터페이스) |

---

## 🤖 AI Models

| Model | Role |
|---|---|
| **GMAI-VL** | 550만 이미지-텍스트 페어 기반 의료 영상-텍스트 통합 이해 |
| **BioMedCLIP / LlaVa-Med** | 의료 영상 Fine-tuning 및 임상 추론 |
| **OpenAI API** | Gold Layer 데이터 기반 진료 가이드 생성 |
| **LLM-as-a-Judge** | AI 생성 결과의 임상적 신뢰도 검증 |

---

## 📌 Documentation Standards

- **일관성 (Consistency):** 동일 템플릿 및 명명 규칙 준수
- **추적성 (Traceability):** 요구사항 → 설계 → 구현 → 검증 양방향 추적
- **재현성 (Reproducibility):** 문서만으로 시스템 재구축 가능

> 상세 가이드: [DocumentStandardization.md](./DocumentStandardization.md)

---
