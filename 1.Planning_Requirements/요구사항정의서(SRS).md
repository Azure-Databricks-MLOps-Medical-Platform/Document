# 1.1 요구사항 정의서 (Software Requirements Specification)

> **Project:** Azure-Databricks Unified Data Hub  
> **Version:** 1.0  
> **Last Updated:** 2025.12.24  

---

## 1. 개요 (Overview)

### 1.1.1 목적
본 문서는 Azure-Databricks 기반의 통합 데이터 허브 및 실시간 CDSS(임상의사결정지원시스템)의 기능적·비기능적 요구사항을 정의하여 개발 범위와 기준을 명확화한다.

### 1.1.2 시스템 범위

```mermaid
graph LR
    A["구급차<br/>Ambulance Vital Monitor"] -->|실시간 바이탈| B["Azure Cloud<br/>Data Pipeline"]
    B -->|정형/비정형 처리| C["AI/ML Engine<br/>CDSS Inference"]
    C -->|진료 가이드| D["응급실<br/>ER Dashboard"]
```

| 범위 구분 | 포함 | 제외 |
|---|---|---|
| **In-Scope** | 바이탈 수집, 데이터 파이프라인, AI 추론, 대시보드 시각화 | 실제 의료기기 연동, 법적 인증 |
| **데이터** | 합성(MCMC) + Kaggle 참조 데이터셋 | 실제 환자 PHI 데이터 |
| **인프라** | Azure App Service, Databricks, Key Vault, ADLS Gen2 | On-Premise 서버 |

---

## 2. 기능 요구사항 (Functional Requirements)

### FR-01. 실시간 바이탈 수집 및 전송

| 항목 | 상세 |
|---|---|
| **ID** | FR-01 |
| **우선순위** | 🔴 Must |
| **설명** | 구급차 내 환자의 생체 신호(HR, BP, SpO2, BT, RR)를 1.5초 간격으로 수집하여 Azure Blob Storage에 적재 |
| **Input** | `TelemetryData { heartRate, bpSys, bpDia, spo2, bodyTemp, respRate, status }` |
| **Output** | Azure Blob Storage CSV (Append Blob), 로컬 로그 파일 |
| **관련 컴포넌트** | `ambulance-vital-monitor` > `useTelemetry.ts`, `telemetry-server.cjs` |

### FR-02. 환자 신원 확인 (Identity Verification)

| 항목 | 상세 |
|---|---|
| **ID** | FR-02 |
| **우선순위** | 🔴 Must |
| **설명** | 이송 중 환자의 신원을 확인하는 다중 인증 수단 제공 |
| **인증 방식** | 신분증 촬영, 보호자 연락, 기타 |
| **관련 컴포넌트** | `ambulance-vital-monitor` > `useHospitalTransfer.ts`, `PatientInfoPanel.tsx` |

### FR-03. 응급실 이송 연계 (Hospital Transfer)

| 항목 | 상세 |
|---|---|
| **ID** | FR-03 |
| **우선순위** | 🔴 Must |
| **설명** | 인근 응급실 목록 표시, 이송 요청 전송 및 수락 응답 수신 |
| **관련 컴포넌트** | `ambulance-vital-monitor` > `HospitalTransferPanel.tsx`, `hospitals.ts` |

### FR-04. Medallion Architecture 데이터 파이프라인

| 항목 | 상세 |
|---|---|
| **ID** | FR-04 |
| **우선순위** | 🔴 Must |
| **설명** | Bronze(Raw) → Silver(Cleaned) → Gold(Aggregated) 3단계 데이터 정제 파이프라인 |
| **기술 스택** | Azure Databricks (Spark), Azure Data Lake Storage Gen2, Delta Lake |
| **데이터 소스** | NHIS/HIRA 메타데이터 기반 MCMC 합성 데이터, HL7 CDA, DICOM |

### FR-05. AI 임상 추론 (Clinical Inference)

| 항목 | 상세 |
|---|---|
| **ID** | FR-05 |
| **우선순위** | 🟡 Should |
| **설명** | Gold Layer 데이터를 기반으로 멀티모달 AI 모델이 환자 상태 분석 및 진료 가이드 생성 |
| **AI 모델** | GMAI-VL, BioMedCLIP, OpenAI API |
| **출력** | `analysis_report` (Databricks Unity Catalog `dmd_ai.openai_results` 테이블) |
| **관련 컴포넌트** | `dmd-dashboard` > `databricksService.ts` > `fetchAiAnalysis()` |

### FR-06. SOAP 노트 자동 생성

| 항목 | 상세 |
|---|---|
| **ID** | FR-06 |
| **우선순위** | 🟡 Should |
| **설명** | Gemini API를 활용하여 환자 바이탈 데이터 기반 SOAP(Subjective/Objective/Assessment/Plan) 노트 자동 생성 |
| **관련 컴포넌트** | `dmd-dashboard` > `geminiService.ts` > `generateSOAPNote()` |

### FR-07. 응급실 대시보드

| 항목 | 상세 |
|---|---|
| **ID** | FR-07 |
| **우선순위** | 🔴 Must |
| **설명** | 이송된 환자의 바이탈, AI 분석 결과, 이력 차트를 통합 표시하는 병원측 대시보드 |
| **뷰 모드** | Paramedic View (구급대원), Hospital View (응급실) |
| **관련 컴포넌트** | `dmd-dashboard` > `ParamedicView.tsx`, `HospitalView.tsx` |

### FR-08. A/B 테스트 로깅

| 항목 | 상세 |
|---|---|
| **ID** | FR-08 |
| **우선순위** | 🔵 Could |
| **설명** | 사용자를 A/B 그룹으로 분류, 진료 소요 시간을 Databricks `ab_test_logs` 테이블에 기록 |
| **관련 컴포넌트** | `dmd-dashboard` > `databricksService.ts` > `logAbTestResult()` |



---

## 3. 데이터 요구사항 (Data Requirements)

### 3.1 입력 데이터

| 데이터 유형 | 포맷 | 소스 |
|---|---|---|
| 실시간 바이탈 | JSON → CSV | 구급차 태블릿 (시뮬레이션) |
| 합성 의료 데이터 | Parquet/CSV | MCMC 알고리즘 생성 |
| 의료 영상 | DICOM | Kaggle (RSNA, SIIM) |
| 임상 기록 | HL7 CDA | 표준 문서 파싱 |

### 3.2 출력 데이터

| 데이터 유형 | 포맷 | 목적지 |
|---|---|---|
| 정제된 바이탈 로그 | Delta Lake | Azure Databricks Gold Layer |
| AI 분석 보고서 | Text (SQL) | `dmd_ai.openai_results` 테이블 |
| SOAP 노트 | Text | Gemini 실시간 생성 |
| A/B 테스트 결과 | JSON | `dmd_ai.ab_test_logs` 테이블 / localStorage |

---

## 5. 요구사항 추적 매트릭스 (RTM)

| 요구사항 ID | 설계 | 구현 컴포넌트 | 검증 방법 |
|---|---|---|---|
| FR-01 | 2.1 Arch (Input Layer) | `useTelemetry.ts`, `telemetry-server.cjs` | 서버 로그, Blob 확인 |
| FR-02 | 2.1 Arch (Input Layer) | `useHospitalTransfer.ts` | UI 시나리오 |
| FR-03 | 2.3 Seq (Transfer Flow) | `HospitalTransferPanel.tsx` | UI 시나리오 |
| FR-04 | 2.1 Arch (Process Layer) | Databricks Notebooks | Delta Lake 확인 |
| FR-05 | 2.1 Arch (AI Layer) | `databricksService.ts` | SQL 결과 확인 |
| FR-06 | 2.3 Seq (SOAP Flow) | `geminiService.ts` | SOAP 출력 확인 |
| FR-07 | 2.1 Arch (Output Layer) | `ParamedicView.tsx`, `HospitalView.tsx` | 화면 검증 |
| FR-08 | 2.3 Seq (A/B Flow) | `databricksService.ts` | DB/localStorage 확인 |

---
