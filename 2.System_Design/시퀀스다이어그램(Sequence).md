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
    participant Proxy as CORS Proxy<br/>(corsproxy.io)
    participant DB as Azure Databricks<br/>(SQL Warehouse)
    participant UC as Unity Catalog<br/>(dmd_ai.openai_results)

    DR->>UI: AI 분석 탭 클릭
    UI->>UI: fetchAiAnalysis(patientId)
    
    Note over UI,DB: SQL: SELECT analysis_report FROM dmd_ai.openai_results WHERE patient_id = '...' LIMIT 1

    UI->>Proxy: POST (targetUrl 인코딩)
    Proxy->>DB: POST /api/2.0/sql/statements<br/>Authorization: Bearer PAT<br/>{statement, warehouse_id, wait_timeout: "30s"}
    
    DB->>UC: SQL 실행
    UC-->>DB: result.data_array
    DB-->>Proxy: 200 OK + JSON
    Proxy-->>UI: analysis_report 텍스트

    UI->>DR: AI 분석 리포트 표시

    alt CORS/Proxy 오류 시
        UI->>DR: "실제 DB 연결에 실패했습니다" 안내 메시지
    end
```

---

## 4. SOAP 노트 생성 시퀀스

> Gemini API를 통한 실시간 SOAP 노트 자동 생성 흐름

```mermaid
sequenceDiagram
    participant DR as 응급실 의료진
    participant UI as Hospital View
    participant GEM as Gemini API<br/>(gemini-3-flash)

    DR->>UI: SOAP 노트 요청
    UI->>UI: generateSOAPNote(patientData)

    alt API_KEY 존재
        UI->>GEM: POST generateContent<br/>model: 'gemini-3-flash-preview'<br/>contents: "Generate a SOAP note..."
        GEM-->>UI: Subjective / Objective / Assessment / Plan
    else API_KEY 미설정
        UI->>UI: 1500ms 후 Mock SOAP 반환
        Note over UI: 63세 남성 시뮬레이션 데이터
    end

    UI->>DR: SOAP 노트 표시<br/>(Subjective → Objective → Assessment → Plan)
```

---

## 5. A/B 테스트 기록 시퀀스

> 진료 소요 시간 측정 및 Databricks 기록 흐름

```mermaid
sequenceDiagram
    participant DR as 의료진
    participant UI as Hospital View
    participant DB as Databricks<br/>(dmd_ai.ab_test_logs)
    participant LS as localStorage

    Note over DR,LS: 그룹 배정: Math.random() < 0.5 ? 'A' : 'B'

    DR->>UI: 처치 시작 (타이머 시작)
    DR->>UI: 처치 완료 (타이머 중지)
    UI->>UI: logAbTestResult(patientId, group, duration)

    UI->>DB: INSERT INTO dmd_ai.ab_test_logs<br/>(patient_id, group_type, duration, created_at)

    alt DB 기록 성공
        DB-->>UI: SUCCEEDED
        UI->>UI: console.log("DB 기록 성공")
        UI->>LS: saveToLocalLogs(status: "SUCCESS")
    else 네트워크 제한
        UI->>LS: saveToLocalLogs(status: "LOCAL_ONLY")
        Note over LS: localStorage['dmd_ab_logs']에 JSON 배열 추가
    end
```

---

## 6. 전체 End-to-End 시퀀스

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
    participant AI as OpenAI/Gemini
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
        AI-->>DBR: analysis_report → Unity Catalog
    end

    rect rgb(236, 253, 245)
        Note over ER,DR: Phase 5: 진료 지원
        EMS->>ER: 환자 이관 (View 전환)
        ER->>DBR: SQL 조회 (CORS Proxy)
        DBR-->>ER: AI 분석 결과
        ER->>AI: SOAP 노트 요청
        AI-->>ER: Subjective/Objective/Assessment/Plan
        ER->>DR: 통합 진료 가이드 표시
    end
```

---
