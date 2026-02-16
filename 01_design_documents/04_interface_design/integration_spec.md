# 3.1 연동 규격서 (Integration Specification)

> **Project:** Azure-Databricks Unified Data Hub  
> **Version:** 1.0  
> **Last Updated:** 2025.12.24  

---

## 1. 시스템 연동 개요 (Integration Overview)

### 1.1 연동 대상 시스템

```mermaid
graph LR
    AMB["Ambulance Vital Monitor<br/>(Frontend)"]
    TEL["Telemetry Server<br/>(Backend)"]
    API["Integration API (BFF)<br/>(Backend)"]
    BLOB["Azure Blob Storage"]
    DBR["Azure Databricks<br/>(SQL Warehouse)"]
    OAI["Azure OpenAI API"]
    ERD["ER Dashboard<br/>(Frontend)"]

    AMB -->|"IF-01"| TEL
    AMB -->|"IF-02"| TEL
    TEL -->|"IF-03"| BLOB
    ERD -->|"IF-04"| API
    ERD -->|"IF-05"| API
    ERD -->|"IF-06"| API
    API -->|"내부 SQL 실행"| DBR
    API -->|"내부 LLM 호출"| OAI

    style AMB fill:#dbeafe,stroke:#3b82f6
    style ERD fill:#d1fae5,stroke:#10b981
    style TEL fill:#fef3c7,stroke:#f59e0b
    style API fill:#ede9fe,stroke:#7c3aed
    style BLOB fill:#e0f2fe,stroke:#0284c7
    style DBR fill:#fef2f2,stroke:#ef4444
    style OAI fill:#fce7f3,stroke:#db2777
```

### 1.2 디렉토리 구조 분석

#### 📁 `ambulance-vital-monitor/` (바이탈 모니터)

```
ambulance-vital-monitor/
├── src/
│   ├── App.tsx                      # 메인 앱 (16:9 3-column 5:3:4 grid 레이아웃)
│   ├── types.ts                     # 📌 TelemetryData, LogEntry, SystemState, AzureConfig
│   ├── constants.ts                 # 📌 서버 URL, 타이밍 상수
│   ├── index.tsx                    # React 엔트리
│   ├── index.css                    # 글로벌 스타일
│   ├── components/
│   │   ├── ArchitectureDiagram.tsx   # 데이터 흐름 시각화 (idle→generating→ingesting→storing)
│   │   ├── DataChart.tsx            # 바이탈 데이터 차트
│   │   └── TelemetryChart.tsx       # 텔레메트리 시계열 차트
│   ├── sections/
│   │   ├── HeaderSection.tsx        # 상단 헤더 (연결 상태)
│   │   ├── VitalsDashboard.tsx      # 📌 바이탈 대시보드 (HR/BP/SpO2/BT/RR)
│   │   ├── HospitalTransferPanel.tsx # 📌 병원 이송 요청/수락
│   │   ├── PatientInfoPanel.tsx     # 환자 신원 확인
│   │   ├── FieldActionsPanel.tsx    # 기본 처치 토글
│   │   └── LogConsole.tsx           # 이벤트 로그 (APP/EVENT_HUB/ADLS)
│   ├── hooks/
│   │   ├── useTelemetry.ts          # 📌 바이탈 생성 + 전송 로직 (핵심 비즈니스 로직)
│   │   └── useHospitalTransfer.ts   # 📌 이송 연계 상태 관리
│   ├── data/
│   │   ├── hospitals.ts             # 병원 목록 데이터
│   │   └── identityMethods.ts       # 신원확인 방법 목록
│   └── utils/
│       └── vitalStatus.ts           # 바이탈 정상/경고/위험 판정
├── server/
│   ├── telemetry-server.cjs         # 📌 Express 서버 (Azure Blob 연동)
│   └── telemetry-server.js          # CJS 래퍼
├── package.json                     # 의존성 (React 18, Vite, TailwindCSS, Azure SDK)
├── vite.config.ts                   # Vite 빌드 설정
└── dist/                            # 빌드 산출물
```

#### 📁 `emergency-room-dashboard/dmd-dashboard/` (응급실 대시보드)

```
dmd-dashboard/
├── index.html                       # HTML 엔트리 (Lucide Icons, Google Fonts)
├── index.tsx                        # 📌 App 엔트리 (Scenario Step 0~4)
├── types.ts                         # 📌 ViewMode, Patient, VitalSign, ChartData, Treatment
├── vite.config.ts                   # Vite 설정
├── package.json                     # 의존성 (React 18, lucide-react, recharts, OpenAI/Azure SDK)
├── components/
│   ├── ParamedicView.tsx            # 📌 구급대원 뷰 (Step 별 UI 전환)
│   ├── HospitalView.tsx             # 📌 응급실 뷰 (40KB, 핵심 대시보드)
│   ├── ChartWidget.tsx              # BP/BS/Cholesterol 이력 차트
│   ├── VitalsPanel.tsx              # 바이탈 카드 컴포넌트
│   ├── RadarWidget.tsx              # 대사 증후군 레이더 차트
│   ├── ct.jpg                       # CT 영상 샘플
│   └── mri.jpg                      # MRI 영상 샘플
└── services/
    ├── databricksService.ts         # 📌 Integration API(BFF) 연동 (3개 함수)
    └── soapService.ts               # 📌 Integration API(BFF) 경유 SOAP 노트 요청
```

#### 📁 `integration-api/` (권장 운영 구성)

```
integration-api/
├── routes/
│   ├── aiAnalysis.ts                # /api/ai/analysis
│   ├── aiSummary.ts                 # /api/ai/summary
│   └── soap.ts                      # /api/soap
├── services/
│   ├── databricksClient.ts          # Databricks SQL Statement API 호출
│   ├── openaiClient.ts              # Azure OpenAI API 호출
│   └── secretProvider.ts            # Key Vault / 환경변수 비밀 로딩
└── app.ts                           # 서버 엔트리
```

### 1.3 운영 모드 기준

| 구분 | 데모(개발) | 운영(권장) |
|---|---|---|
| ER Dashboard 외부 호출 | 클라이언트 직접 호출 가능 | **Integration API(BFF) 경유 권장 (별도 구현 필요)** |
| Databricks 인증 정보 | 임시 토큰 테스트 가능 | **서버 비밀 저장소(Key Vault)에서 관리** |
| Azure OpenAI API 키 | 로컬 환경변수 테스트 가능 | **서버 전용 환경변수/Key Vault 관리** |
| 에러 처리 | UI 경고 + 로컬 로그 | API 재시도 + 장애 코드 + 로컬 백업 |

---

## 2. 인터페이스 상세 규격

### IF-01. Telemetry Data 전송

> **소스:** Ambulance Vital Monitor → Telemetry Server

| 항목 | 상세 |
|---|---|
| **Protocol** | HTTP/1.1 |
| **Method** | `POST` |
| **URL** | `/telemetry` |
| **Content-Type** | `application/json` |
| **CORS** | `Access-Control-Allow-Origin: *` |
| **Payload Limit** | 1MB |
| **호출 주기** | 1,500ms (`DATA_GENERATION_INTERVAL_MS`) |
| **소스 파일** | `useTelemetry.ts` → `processDataPipeline()` |

#### Request Body

```typescript
interface TelemetryData {
    id: string;            // 랜덤 9자리 (base36)
    timestamp: string;     // ISO 8601
    heartRate: number;     // bpm (40~180)
    bpSys: number;         // mmHg, Systolic
    bpDia: number;         // mmHg, Diastolic (≈ sys * 0.65 ± 5)
    spo2: number;          // % (94~100)
    bodyTemp: number;      // °C (36.5~38.0)
    respRate: number;      // /min (16 ± 5)
    status: 'normal' | 'warning' | 'critical';
}
```

#### Status 판정 로직

```typescript
// useTelemetry.ts generateDataPoint()
if (heartRate > 120 || spo2 < 90 || bpSys > 160) → 'critical'
else if (heartRate > 100 || bpSys > 140 || bodyTemp > 37.5) → 'warning'
else → 'normal'
```

#### Response

| Status | Body | 설명 |
|---|---|---|
| `204 No Content` | - | 정상 적재 |
| `400 Bad Request` | `{ "error": "..." }` | 페이로드 오류 |

---

### IF-02. Telemetry Log 전송

> **소스:** Ambulance Vital Monitor → Telemetry Server

| 항목 | 상세 |
|---|---|
| **Method** | `POST` |
| **URL** | `/telemetry-log` |
| **Content-Type** | `application/json` |
| **저장 경로** | `./data/telemetry-logs.txt` (서버 로컬) |

#### Request Body

```typescript
interface LogPayload {
    timestamp?: string;    // ISO 8601
    source?: string;       // 'APP' | 'EVENT_HUB' | 'ADLS'
    type?: string;         // 'info' | 'success' | 'error'
    message?: string;      // 이벤트 메시지
}
```

#### 저장 포맷 (텍스트 파일)

```
2025-12-20T09:30:15.123Z [APP] (info) Vitals Captured: HR 82 bpm
2025-12-20T09:30:15.723Z [EVENT_HUB] (info) Event Hub: Patient Vitals [HR:82, BP:125/81, SPO2:97%]
2025-12-20T09:30:16.123Z [ADLS] (success) ADLS Gen2: Saved vital_log_abc123.json
```

---

### IF-03. Azure Blob Storage 적재

> **소스:** Telemetry Server → Azure Blob Storage

| 항목 | 상세 |
|---|---|
| **프로토콜** | Azure SDK (`@azure/storage-blob`) |
| **인증** | `DefaultAzureCredential` (Managed Identity / 환경변수) |
| **Blob 유형** | Append Blob (추가 전용) |
| **포맷** | CSV |
| **소스 파일** | `telemetry-server.cjs` |

#### 환경변수

| 변수명 | 설명 | 기본값 |
|---|---|---|
| `STORAGE_ACCOUNT_NAME` | Azure Storage Account 이름 | (필수) |
| `CONTAINER_NAME` | Blob Container 이름 | (필수) |
| `CSV_BLOB_NAME` | CSV 파일명 | `telemetry.csv` |
| `CSV_BLOB_PREFIX` | Blob 경로 접두어 | `raw/treatments` |
| `PORT` | 서버 포트 | `5174` |

#### Blob 경로 규칙

```
{CONTAINER_NAME}/{CSV_BLOB_PREFIX}/year={YYYY}/month={MM}/day={DD}/{CSV_BLOB_NAME}
```

**예시:**
```
raw-telemetry-data/raw/treatments/year=2025/month=12/day=20/telemetry.csv
```

#### CSV 스키마

```csv
timestamp,heartRate,bpSys,bpDia,spo2,bodyTemp,respRate,status
2025-12-20T09:30:15.123Z,82,125,81,97,36.8,18,normal
2025-12-20T09:30:16.623Z,105,142,92,95,37.2,22,warning
```

#### 생성 로직

| 단계 | 동작 |
|---|---|
| 1 | `buildBlobName(timestamp)` → 날짜 기반 경로 생성 |
| 2 | `getAppendBlobClient(blobName)` → SDK 클라이언트 생성 |
| 3 | `ensureAppendBlob()` → Blob 미존재 시 생성 + CSV 헤더 삽입 |
| 4 | `appendBlock(row)` → CSV 행 추가 |

---

### IF-04. Databricks SOAP 노트 조회

> **소스:** ER Dashboard → Integration API(BFF) → Azure Databricks (SQL Execution API 2.0)

| 항목 | 상세 |
|---|---|
| **프로토콜** | HTTPS |
| **Method** | `POST` |
| **Frontend URL** | `/api/ai/analysis` |
| **Backend 동작** | Databricks SQL Statement API 호출 |
| **인증** | 사용자 JWT(클라이언트) + Databricks Credential(서버) |
| **소스 파일** | `databricksService.ts` → `fetchAiAnalysis()` (BFF 호출) |

#### Request Body

```json
{
    "patientId": "M00001"
}
```

#### Response (성공)

```json
{
    "status": "SUCCEEDED",
    "patientId": "M00001",
    "soap_note": "Subjective ... Objective ... Assessment ... Plan ..."
}
```

#### 내부 SQL 예시 (Backend)

```sql
SELECT soap_note, model_version, created_at
FROM P2T2.ai_results.openai_soap_notes
WHERE patient_id = 'M00001'
ORDER BY created_at DESC
LIMIT 1
```

---

### IF-05. Judge 보정 요약 조회

> **소스:** ER Dashboard → Integration API(BFF) → Databricks (Correction Summary)

| 항목 | 상세 |
|---|---|
| **Method / URL** | `POST /api/ai/summary` |
| **소스 파일** | `databricksService.ts` → `fetchAiSummary()` (BFF 호출) |
| **대상 테이블** | `P2T2.ai_results.correction_summary` |

#### SQL Statement

```sql
SELECT summary 
FROM P2T2.ai_results.correction_summary
WHERE patient_id = 'M00001' 
LIMIT 1
```

---

### IF-06. Azure OpenAI SOAP 노트 생성 (운영 확장)

> **소스:** ER Dashboard → Integration API(BFF) → Azure OpenAI API

| 항목 | 상세 |
|---|---|
| **SDK** | `openai` (`AzureOpenAI`) |
| **모델** | `gpt-51-deploy` |
| **Frontend URL** | `POST /api/soap` |
| **인증** | 사용자 JWT(클라이언트) + `AZURE_OPENAI_API_KEY`(서버) |
| **소스 파일** | `soapService.ts` → `generateSOAPNote()` (BFF 호출) |
| **운영 상태** | Databricks 기본 파이프라인은 배치 생성(`40_OpenAI_Clinical_Inference.ipynb`), 본 API는 온디맨드 확장 경로 |

#### Request

```typescript
const response = await client.chat.completions.create({
    model: 'gpt-51-deploy',
    messages: [
        { role: 'system', content: 'You are an ER clinical assistant.' },
        { role: 'user', content: `Generate a SOAP note for: ${JSON.stringify(patientData)}` }
    ],
    temperature: 0.3
});
```

#### Response (Mock - 서버 API 키 미설정 시)

```
Subjective (주관적 호소):
- 63세 남성, 응급 이송 중. 의식 명료, 흉통 호소 없음.

Objective (객관적 소견):
- BP: 140/90 mmHg (Hypertensive)
- HR: 112 bpm (Tachycardia)
- Metabolic Syndrome Score: 3/5
- Vascular Age: +9 years vs actual

Assessment (평가):
- Metabolic Syndrome with Acute Hypertension Risk.
- Rapid deterioration in BP control noted (+20mmHg slope).

Plan (계획):
- Immediate: ABGA, Serum Mg Level checks.
- Diagnostic: Carotid Ultrasound to assess vascular status.
- Monitor: Continuous EKG for arrhythmia.
```

---

## 3. 데이터 타입 호환성 매트릭스

| 필드 | Ambulance (`TelemetryData`) | ER Dashboard (`VitalSign`) | Blob CSV | Databricks |
|---|---|---|---|---|
| 혈압 | `bpSys` + `bpDia` (number) | `BP.value` + `BP.subValue` (string) | `bpSys,bpDia` | INT |
| 심박수 | `heartRate` (number, bpm) | `HR.value` (string) | `heartRate` | INT |
| 산소포화도 | `spo2` (number, %) | `SpO2.value` (string) | `spo2` | INT |
| 체온 | `bodyTemp` (number, °C) | `BT.value` (string) | `bodyTemp` | FLOAT |
| 호흡수 | `respRate` (number, /min) | `RR.value` (string) | `respRate` | INT |
| 상태 | `status` (enum) | `status` (enum) | `status` | STRING |

> ⚠️ **주의:** Ambulance 앱은 `number` 타입, ER Dashboard는 `string` 타입으로 동일 데이터를 표현합니다. 연동 시 타입 변환이 필요합니다.

---

## 4. 에러 코드 정의

| 코드 | 인터페이스 | 설명 | 처리 방법 |
|---|---|---|---|
| `204` | IF-01, IF-02 | 정상 처리 | - |
| `400` | IF-01, IF-02 | 페이로드 오류 | `{ error: message }` 반환 |
| `413` | IF-01 | 페이로드 1MB 초과 | 연결 파괴 (`req.destroy()`) |
| `401/403` | IF-04~06 | 인증 실패 또는 권한 부족 | 토큰 재발급/권한 재검증 |
| `504` | IF-04~05 | Databricks 쿼리 타임아웃 | 재시도 + 로컬 백업 |
| `API_KEY missing` | IF-06 | 서버 Azure OpenAI API 키 미설정 | Mock 응답 또는 기능 비활성화 |
| `Storage config missing` | IF-03 | 환경변수 미설정 | 경고 로그 + 서버 에러 |

---

## 5. 인증 및 보안

| 인터페이스 | 인증 방식 | 비고 |
|---|---|---|
| IF-01, IF-02 | 내부망 또는 서비스 토큰(권장) | 운영 환경에서는 Allowlist/CORS 제한 권장 |
| IF-03 | Azure Managed Identity (`DefaultAzureCredential`) | Key Vault 연동 권장 |
| IF-04~05 | 사용자 JWT + 서버 Databricks Credential | 클라이언트에 PAT 저장 금지 |
| IF-06 | 사용자 JWT + 서버 Azure OpenAI API Key | `AZURE_OPENAI_API_KEY`는 서버 전용 |

---
