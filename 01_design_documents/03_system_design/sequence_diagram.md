# 2.3 시퀀스 다이어그램 (Sequence Diagram)

> **Project:** Azure-Databricks Unified Data Hub  
> **Version:** 1.0  
> **Last Updated:** 2025.12.24  

---

## 1. 실시간 바이탈 수집 및 적재 시퀀스

> 구급차 태블릿에서 환자 바이탈 데이터가 Azure Blob Storage에 적재되기까지의 흐름

```mermaid
sequenceDiagram
    participant UI as Ambulance UI<br/>(React)
    participant Hook as useTelemetry<br/>(Hook)
    participant Server as Telemetry Server<br/>(Express :5174)
    participant Blob as Azure Blob<br/>(Append Blob)

    Note over UI,Blob: START 버튼 클릭 → SystemState = RUNNING

    loop 매 1500ms (DATA_GENERATION_INTERVAL_MS)
        Hook->>Hook: generateDataPoint()<br/>HR, BP, SpO2, BT, RR 시뮬레이션
        Hook->>UI: setCurrentData(data)
        Hook->>UI: setActiveFlowStage('generating')
        
        rect rgb(255, 245, 173)
            Note over Hook,Server: 600ms 후 (NETWORK_LATENCY_MS)
            Hook->>UI: setActiveFlowStage('ingesting')
            Hook->>UI: addLog("Event Hub: Patient Vitals...")
        end

        rect rgb(211, 211, 211)
            Note over Server,Blob: 400ms 후 (STORAGE_LATENCY_MS)
            Hook->>UI: setActiveFlowStage('storing')
            Hook->>UI: addLog("ADLS Gen2: Saved vital_log_*.json")
        end

        Hook->>Server: POST /telemetry<br/>{heartRate, bpSys, bpDia, spo2, bodyTemp, respRate, status}
        Server->>Server: toCsvRow(payload)
        Server->>Blob: buildBlobName(timestamp)<br/>raw/treatments/year=YYYY/month=MM/day=DD/telemetry.csv
        Server->>Blob: ensureAppendBlob() + appendBlock(row)
        Blob-->>Server: 204 No Content
    end
```

---

## 2. 병원 이송 연계 시퀀스

> 구급대원이 응급실을 선택하고 이송 요청 → 수락 응답까지의 흐름

```mermaid
sequenceDiagram
    participant EMS as Paramedic<br/>(구급대원)
    participant UI as Ambulance UI
    participant Hook as useHospitalTransfer<br/>(Hook)
    participant ER as 응급실

    Note over EMS,ER: SystemState = RUNNING

    Hook->>Hook: Random Delay (0~30초)
    Hook->>UI: setTransferRequestActive(true)
    UI->>EMS: 🔴 "이송 요청 수신" 표시<br/>병원 목록 활성화

    EMS->>UI: 병원 선택 (handleHospitalSelect)
    UI->>Hook: setSelectedHospital(hospital)

    Hook->>Hook: 응답 대기 (2000~3000ms)
    Hook->>UI: setTransferResponseActive(true)
    Hook->>UI: addLog("${hospital.name} 응급실 회신 수신")
    UI->>EMS: ✅ "응급실 수락" 표시

    Note over EMS,ER: Step 4: 이송 전달
    EMS->>UI: Transfer 버튼 클릭
    UI->>UI: setViewMode('hospital') (800ms 전환)
```

---

## 3. AI 분석 결과 조회 시퀀스

> 응급실 대시보드에서 Databricks Unity Catalog를 통해 AI 분석 결과를 조회하는 흐름

```mermaid
sequenceDiagram
    participant DR as 응급실 의료진
    participant UI as Hospital View<br/>(React)
    participant API as Integration API<br/>(BFF)
    participant DB as Azure Databricks<br/>(SQL Warehouse)
    participant UC as Unity Catalog<br/>(P2T2.ai_results.openai_soap_notes)

    DR->>UI: SOAP 노트 탭 클릭
    UI->>UI: fetchAiAnalysis(patientId)
    
    Note over UI,DB: SQL: SELECT soap_note FROM P2T2.ai_results.openai_soap_notes WHERE patient_id = '...' ORDER BY created_at DESC LIMIT 1

    UI->>API: POST /api/ai/analysis<br/>{patientId}
    API->>DB: POST /api/2.0/sql/statements<br/>(Server Credential 기반)
    
    DB->>UC: SQL 실행
    UC-->>DB: result.data_array
    DB-->>API: 200 OK + JSON
    API-->>UI: soap_note 텍스트

    UI->>DR: SOAP 노트 표시

    alt API/DB 오류 시
        UI->>DR: "AI 분석 데이터를 조회할 수 없습니다" 안내 메시지
    end
```

---

## 4. Judge 보정 요약 조회 시퀀스

> LLM-as-a-Judge 결과 기반 보정 요약을 Databricks에서 조회하는 흐름

```mermaid
sequenceDiagram
    participant DR as 응급실 의료진
    participant UI as Hospital View
    participant API as Integration API<br/>(BFF)
    participant DB as Azure Databricks<br/>(SQL Warehouse)
    participant UC as Unity Catalog<br/>(P2T2.ai_results.correction_summary)

    DR->>UI: AI Summary 탭 클릭
    UI->>UI: fetchAiSummary(patientId)

    Note over UI,DB: SQL: SELECT summary, confidence FROM P2T2.ai_results.correction_summary WHERE patient_id = '...' LIMIT 1

    UI->>API: POST /api/ai/summary<br/>{patientId}
    API->>DB: POST /api/2.0/sql/statements
    DB->>UC: SQL 실행
    UC-->>DB: result.data_array
    DB-->>API: 200 OK + JSON
    API-->>UI: summary + confidence

    UI->>DR: 보정 요약 표시
```

---

## 5. 전체 End-to-End 시퀀스

> 환자 발생 → 바이탈 수집 → AI 추론 → 진료 가이드 제공까지의 전체 흐름

```mermaid
sequenceDiagram
    participant P as 환자
    participant EMS as 구급대원
    participant AMB as Ambulance App
    participant TEL as Telemetry Server
    participant BLOB as Azure Blob
    participant ADLS as ADLS Gen2
    participant DBR as Databricks
    participant API as Integration API
    participant AI as OpenAI
    participant ER as ER Dashboard
    participant DR as 응급실 의료진

    rect rgb(219, 234, 254)
        Note over P,AMB: Phase 1: 현장 대응
        P->>EMS: 응급 신고
        EMS->>AMB: 모니터링 시작
    end

    rect rgb(254, 243, 199)
        Note over AMB,BLOB: Phase 2: 데이터 수집
        loop 1.5초 주기
            AMB->>TEL: POST /telemetry (JSON)
            TEL->>BLOB: Append CSV Row
        end
    end

    rect rgb(209, 250, 229)
        Note over BLOB,DBR: Phase 3: 데이터 처리
        BLOB->>ADLS: 원시 데이터 이관
        ADLS->>DBR: Bronze → Silver → Gold
    end

    rect rgb(245, 243, 255)
        Note over DBR,AI: Phase 4: AI 추론
        DBR->>AI: Gold Layer 데이터
        AI-->>DBR: SOAP/Judge/Correction 결과 → Unity Catalog
    end

    rect rgb(236, 253, 245)
        Note over ER,DR: Phase 5: 진료 지원
        EMS->>ER: 환자 이관 (View 전환)
        ER->>API: SOAP/Judge/요약 조회 요청
        API->>DBR: SQL 조회
        DBR-->>API: AI 결과 테이블 응답
        API-->>ER: 통합 응답
        ER->>DR: 통합 진료 가이드 표시
    end
```

---
