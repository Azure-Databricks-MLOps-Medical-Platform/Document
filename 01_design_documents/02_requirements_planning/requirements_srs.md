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
| **설명** | Gold Layer 데이터를 기반으로 멀티모달 모델과 Azure OpenAI가 환자 상태를 분석하고 SOAP 노트를 생성 |
| **AI 모델** | GMAI-VL, BioMedCLIP, Azure OpenAI API (`gpt-51-deploy`) |
| **출력** | `soap_note` (Databricks Unity Catalog `P2T2.ai_results.openai_soap_notes`) |
| **관련 컴포넌트** | `Databricks/model/04_ai_inference/40_OpenAI_Clinical_Inference.ipynb` |

### FR-06. LLM-as-a-Judge 평가 및 보정 요약

| 항목 | 상세 |
|---|---|
| **ID** | FR-06 |
| **우선순위** | 🟡 Should |
| **설명** | 생성된 SOAP 노트를 LLM-as-a-Judge로 평가하고, 점수가 낮은 결과는 보정 요약을 생성하여 임상 품질을 개선 |
| **관련 컴포넌트** | `Databricks/model/05_judge/60_LLM_Judge_Pipeline.ipynb`, `Databricks/model/05_judge/61_Correction_Summary.ipynb` |

### FR-07. 응급실 대시보드

| 항목 | 상세 |
|---|---|
| **ID** | FR-07 |
| **우선순위** | 🔴 Must |
| **설명** | 이송된 환자의 바이탈, AI 분석 결과, 이력 차트를 통합 표시하는 병원측 대시보드 |
| **뷰 모드** | Paramedic View (구급대원), Hospital View (응급실) |
| **관련 컴포넌트** | `dmd-dashboard` > `ParamedicView.tsx`, `HospitalView.tsx` |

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
| SOAP 노트 | Text | `P2T2.ai_results.openai_soap_notes` 테이블 |
| Judge 평가 결과 | JSON(String) | `P2T2.ai_results.judge_evaluation` 테이블 |
| 보정 요약 | Text + confidence | `P2T2.ai_results.correction_summary` 테이블 |

---

## 4. 비기능 요구사항 (Non-Functional Requirements)

| ID | 항목 | 요구사항 | 검증 기준 |
|---|---|---|---|
| NFR-01 | 성능 | 텔레메트리 수집 주기 1.5초 유지, 요청 처리 지연 2초 이내 목표 | 부하 테스트 로그, 클라이언트 타이머 측정 |
| NFR-02 | 가용성 | 외부 연동 실패 시에도 대시보드 기본 기능 유지 | 장애 주입 테스트 시 UI 기능 지속 여부 |
| NFR-03 | 신뢰성 | 데이터 적재 실패 시 재시도 또는 로컬 백업 경로 보장 | 실패 시나리오에서 로그/백업 생성 확인 |
| NFR-04 | 보안 | API 키·토큰은 클라이언트 코드에 저장하지 않고 서버/비밀 저장소에서 관리 | 코드 스캔 및 시크릿 관리 정책 점검 |
| NFR-05 | 추적성 | 요구사항-설계-구현 간 양방향 추적 링크 유지 | RTM 정합성 점검 |

---

## 5. 요구사항 추적 매트릭스 (RTM)

| 요구사항 ID | 설계 | 구현 컴포넌트 | 검증 방법 |
|---|---|---|---|
| FR-01 | 2.1 Arch (Input Layer) | `useTelemetry.ts`, `telemetry-server.cjs` | 서버 로그, Blob 확인 |
| FR-02 | 2.1 Arch (Input Layer) | `useHospitalTransfer.ts` | UI 시나리오 |
| FR-03 | 2.3 Seq (Transfer Flow) | `HospitalTransferPanel.tsx` | UI 시나리오 |
| FR-04 | 2.1 Arch (Process Layer) | Databricks Notebooks | Delta Lake 확인 |
| FR-05 | 2.1 Arch (AI Layer) | `40_OpenAI_Clinical_Inference.ipynb` | `P2T2.ai_results.openai_soap_notes` 확인 |
| FR-06 | 2.3 Seq (Judge Flow) | `60_LLM_Judge_Pipeline.ipynb`, `61_Correction_Summary.ipynb` | `judge_evaluation`/`correction_summary` 확인 |
| FR-07 | 2.1 Arch (Output Layer) | `ParamedicView.tsx`, `HospitalView.tsx` | 화면 검증 |

---
