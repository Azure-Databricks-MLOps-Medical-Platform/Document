# 1.2 서비스 기획서 (Service Blueprint)

> **Project:** Azure-Databricks Unified Data Hub: Powering Real-time Clinical Insights for Emergency Care  
> **Version:** 1.0  
> **Last Updated:** 2025.12.24  

---

## 1. 서비스 개요

### 1.1 서비스 비전

> **"골든타임 내 최적의 의사결정을 돕는 AI 기반 응급 의료 지원 시스템"**

응급 환자의 실시간 생체 데이터를 구급차에서부터 응급실까지 끊김 없이 전달하고, AI가 즉시 실행 가능한 진료 가이드를 생성하여 의료진의 인지 부하를 경감합니다.

### 1.2 핵심 가치 (Value Proposition)

| 가치 | 설명 | KPI |
|---|---|---|
| ⏱️ **골든타임 확보** | 이송 중 수집된 바이탈 → 응급실 사전 도착 | 처치 소요 시간 47% 단축 |
| 🧠 **인지 부하 경감** | AI가 SOAP 노트 + 진료 가이드 자동 생성 | 의료진 판독 시간 절감 |
| 📊 **데이터 기반 의사결정** | MCMC 통계 모델 + 실시간 분석 결합 | 데이터 무결성 확보 |

---

## 2. 사용자 정의 (Persona)

### Persona A: 119 구급대원 (EMS Paramedic)

| 항목 | 내용 |
|---|---|
| **역할** | 현장 응급 처치 및 환자 이송 |
| **핵심 업무** | 바이탈 모니터링, 신원 확인, 기본 처치, 병원 선정 |
| **Pain Point** | 이동 중 불안정한 네트워크, 수기 기록의 누락, 병원 연락 지연 |
| **사용 화면** | Ambulance Vital Monitor (구급차 화면) |

### Persona B: 응급의학과 전문의 (ER Physician)

| 항목 | 내용 |
|---|---|
| **역할** | 응급실 내 환자 진단 및 처치 결정 |
| **핵심 업무** | 이송 환자 사전 정보 파악, AI 분석 결과 확인, 처치 수행 |
| **Pain Point** | 환자 도착 전 정보 부재, 동시 다발 환자 관리, 과도한 인지 부하 |
| **사용 화면** | Emergency Room Dashboard (병원 화면) |

---

## 3. 유저 시나리오 (User Scenario)

### 시나리오: 심혈관 응급 환자 이송

```mermaid
sequenceDiagram
    participant P as 환자
    participant EMS as 구급대원 (Paramedic View)
    participant CLOUD as Azure Cloud
    participant ER as 응급의학과 (Hospital View)

    Note over EMS: Step 0: 환자 발견/탑승
    EMS->>EMS: 모니터링 시작 (START)
    
    Note over EMS: Step 1: 바이탈 스캔
    loop 1.5초 간격
        EMS->>CLOUD: 바이탈 전송 (HR, BP, SpO2, BT, RR)
        CLOUD-->>CLOUD: Azure Blob Storage 적재
    end
    
    Note over EMS: Step 2: 신원 확인
    EMS->>EMS: 신분증/보호자 확인
    
    Note over EMS: Step 3: 병원 연결
    EMS->>ER: 이송 요청
    ER-->>EMS: 수락 응답 (2~3초)
    
    Note over EMS: Step 4: 이송 전달
    EMS->>ER: 환자 이관 (View 전환)
    
    Note over ER: 병원 View 활성화
    ER->>CLOUD: AI 분석 결과 조회
    CLOUD-->>ER: SOAP Note + 진료 가이드 반환
    ER->>ER: 처치 결정 및 수행
```

### 시나리오 단계별 상세

| Step | 화면 | 사용자 액션 | 시스템 반응 |
|:---:|---|---|---|
| 0 | Paramedic View | 시스템 시작 버튼 클릭 | 바이탈 수집 시작, Architecture 다이어그램 활성화 |
| 1 | Paramedic View | (자동) 바이탈 모니터링 | HR/BP/SpO2/BT/RR 실시간 업데이트 + 차트 표시 |
| 2 | Paramedic View | 신원 확인 방법 선택 | 신분증/보호자/기타 인증 상태 표시 |
| 3 | Paramedic View | 병원 선택 및 이송 요청 | 응급실 회신 수신 (2~3초 시뮬레이션) |
| 4 | → Hospital View | 이송 버튼 클릭 | View 전환 (800ms 트랜지션) |
| 5 | Hospital View | AI 분석 탭 열기 | Databricks 조회 → 분석 리포트 표시 |
| 6 | Hospital View | 처치 수행 | A/B 테스트 타이머 기록 |

---

## 4. 화면 구성 (Screen Composition)

### 4.1 구급차 화면 (Ambulance Vital Monitor)

```
┌─ [HEADER] 40px ──────────────────────────────────────────────────────┐
├──────────────────┬───────────────┬────────────────────────────────────┤
│ Architecture     │ Hospital      │ Field Actions Panel               │
│ Diagram          │ Transfer      │  • 기본/심화 처치 토글            │
│ (Data Flow)      │ Panel         │  • 리셋 제어                      │
│                  │  • 응급실 목록 ├────────────────────────────────────┤
│ Vitals Dashboard │  • 이송 상태  │ Log Console                       │
│  • HR, BP, SpO2  ├───────────────┤  • APP / ADLS 로그               │
│  • BT, RR (3열)  │ Patient Info  │  • 남은 공간 자동 채움            │
│  • START/PAUSE   │  • 신원 확인  │                                   │
└──────────────────┴───────────────┴────────────────────────────────────┘
```

**레이아웃:** 16:9 고정 뷰포트, 12-column grid (Left 5col, Center 3col, Right 4col), `h-screen` overflow-hidden

| 섹션 | 컴포넌트 | 역할 |
|---|---|---|
| Header | `HeaderSection.tsx` | 연결 상태, 프로젝트 타이틀 |
| Architecture | `ArchitectureDiagram.tsx` | 데이터 흐름 파이프라인 시각화 |
| Vitals | `VitalsDashboard.tsx` | 실시간 바이탈 카드 + 차트 |
| Transfer | `HospitalTransferPanel.tsx` | 응급실 이송 요청/응답 |
| Patient | `PatientInfoPanel.tsx` | 환자 신원 확인 |
| Actions | `FieldActionsPanel.tsx` | 기본 응급 처치 토글 |
| Logs | `LogConsole.tsx` | 시스템 이벤트 로그 표시 |

### 4.2 응급실 화면 (Emergency Room Dashboard)

```
┌────────────────────────────────────────────────────────┐
│ [VIEW TOGGLE]  EMS ◯ ─── ● HOSP                       │
├──────────────────────────┬─────────────────────────────┤
│  Patient Summary Card    │ Vital Signs Panel           │
│  • ID, Name, Age, Gender │ • BP, HR, SpO2, BT, RR     │
│  • Blood Type, Condition │ • Status Badges             │
├──────────────────────────┼─────────────────────────────┤
│  Chart Widgets           │ AI Analysis Tab             │
│  • BP History            │ • Databricks 쿼리 결과      │
│  • Blood Sugar           │ • SOAP Note (Gemini)        │
│  • Cholesterol           │ • AI Summary (Group B)      │
├──────────────────────────┼─────────────────────────────┤
│  Treatment Options       │ Medical Imaging             │
│  • 처치 목록 (Lock/Unlock)│ • CT / MRI 이미지          │
│  • Radar Chart           │                             │
└──────────────────────────┴─────────────────────────────┘
```

| 섹션 | 컴포넌트 | 역할 |
|---|---|---|
| View Toggle | `index.tsx` | EMS ↔ HOSP 뷰 전환 |
| Paramedic View | `ParamedicView.tsx` | 구급대원 시나리오 (Step 0~4) |
| Hospital View | `HospitalView.tsx` | 응급실 통합 대시보드 |
| Chart | `ChartWidget.tsx` | 혈압/혈당/콜레스테롤 이력 차트 |
| Vitals | `VitalsPanel.tsx` | 실시간 바이탈 카드 |
| Radar | `RadarWidget.tsx` | 대사 증후군 레이더 차트 |

---

## 5. 데이터 흐름 (Data Flow Blueprint)

```mermaid
graph TB
    subgraph CLIENT["Frontend (React/TypeScript)"]
        AMB["Ambulance Vital Monitor<br/>Port: Vite Dev"]
        ERD["ER Dashboard<br/>Port: Vite Dev"]
    end

    subgraph SERVER["Backend"]
        TEL["Express Telemetry Server<br/>Port: 5174"]
    end

    subgraph AZURE["Azure Cloud"]
        BLOB["Azure Blob Storage<br/>(Append Blob, CSV)"]
        DB["Azure Databricks<br/>(Unity Catalog)"]
        ADLS["ADLS Gen2"]
    end

    subgraph AI["AI Services"]
        OAI["OpenAI API"]
        GEM["Gemini API"]
    end

    AMB -->|"POST /telemetry<br/>JSON"| TEL
    AMB -->|"POST /telemetry-log<br/>JSON"| TEL
    TEL -->|"AppendBlob<br/>CSV Row"| BLOB
    BLOB --> ADLS
    ADLS --> DB

    DB -->|"Gold Layer"| OAI
    OAI -->|"analysis_report"| DB

    ERD -->|"SQL Execution API<br/>(CORS Proxy)"| DB
    ERD -->|"generateContent"| GEM

    style AZURE fill:#e0f2fe,stroke:#0284c7
    style AI fill:#fce7f3,stroke:#db2777
```

---

## 6. A/B 테스트 설계

| 항목 | Group A (대조군) | Group B (실험군) |
|---|---|---|
| **UI** | 기본 환자 정보 + 바이탈 | 기본 정보 + AI Summary JSON |
| **AI 기능** | `fetchAiAnalysis()` | `fetchAiAnalysis()` + `fetchAiSummary()` |
| **측정 지표** | 진료 소요 시간 (duration) | 진료 소요 시간 (duration) |
| **기록** | `dmd_ai.ab_test_logs` + localStorage | `dmd_ai.ab_test_logs` + localStorage |

---
