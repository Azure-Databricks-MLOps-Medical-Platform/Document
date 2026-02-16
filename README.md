# Azure-Databricks Unified Data Hub — Documentation

> Powering Real-time Clinical Insights for Emergency Care  
> **Period:** 2025.12.12 - 2025.12.24 | **Organization:** Microsoft Academy  
> **Last Updated:** 2026-02-16

---

## 1. 문서 목적

이 README는 `Document` 폴더의 인덱스이자 운영 기준 문서입니다.

- 문서 카테고리와 읽기 순서를 안내
- 구현 근거(Source of Truth)와 확장 항목을 구분
- 핵심 산출물 링크를 한 곳에서 제공

---

## 2. Team

| 이름 | 이메일 |
|---|---|
| 김태진 | xgy013@gmail.com |
| 이사빈 | kapitalismho@gmail.com |
| 김도현 | woomee0@gmail.com |

---

## 3. Document Map

```text
Document/
├── 01_design_documents/                 # 설계문서 (레퍼런스자료, 설계도)
│   ├── 01_governance_overview/
│   │   └── document_standardization.md
│   ├── 02_requirements_planning/
│   │   ├── requirements_srs.md
│   │   └── service_blueprint.md
│   ├── 03_system_design/
│   │   ├── architecture_diagram.md
│   │   └── sequence_diagram.md
│   ├── 04_interface_design/
│   │   └── integration_spec.md
│   └── 05_reference_materials/
│       ├── ai_model_overview.md
│       ├── infra.md
│       └── sync_data.md
├── 02_experiment_validation/            # 실험/검증 문서
│   ├── evaluation_report.md
│   └── databricks_mlflow_pipeline_exec_log.md


```

---

## 4. 권장 읽기 순서

### 신규 개발자
1. `01_design_documents/01_governance_overview/document_standardization.md`
2. `01_design_documents/02_requirements_planning/requirements_srs.md`
3. `01_design_documents/03_system_design/architecture_diagram.md`
4. `01_design_documents/03_system_design/sequence_diagram.md`
5. `01_design_documents/04_interface_design/integration_spec.md`

### 리뷰/평가자
1. `01_design_documents/02_requirements_planning/requirements_srs.md`
2. `01_design_documents/04_interface_design/integration_spec.md`
3. `02_experiment_validation/evaluation_report.md`
4. `02_experiment_validation/databricks_mlflow_pipeline_exec_log.md`

### 포트폴리오 검토자
1. `03_portfolio/portfolio_unified.md`
2. `03_portfolio/project_proposal.md`
3. `03_portfolio/portfolio_databricks_only.md`
4. `03_portfolio/portfolio_draft.md`
5. `03_portfolio/portfolio_unification_recommendation.md`

---

## 5. Source of Truth

| 구분 | 기준 위치 | 설명 |
|---|---|---|
| 구현 코드/파이프라인 | `Databricks/` | 실제 실행 로직 및 노트북 |
| 설계/규격 | `Document/01_design_documents/` | 요구사항, 설계도, 연동 규격 |
| 검증 근거 | `Document/02_experiment_validation/` | 평가 보고서 및 실행 로그 |
| 대외 전달물 | `Document/03_portfolio/` | 제안서 및 포트폴리오 문서 |

---

## 6. 구현 범위 vs 확장 범위

| 항목 | 상태 | 근거 |
|---|---|---|
| Medallion 파이프라인 (Bronze/Silver/Gold) | 구현 완료 | `Databricks/model/03_pipeline/` |
| Azure OpenAI SOAP 배치 생성 | 구현 완료 | `Databricks/model/04_ai_inference/40_OpenAI_Clinical_Inference.ipynb` |
| LLM-as-a-Judge 평가/보정 요약 | 구현 완료 | `Databricks/model/05_judge/` |
| ER Dashboard BFF 경유 온디맨드 SOAP API | 운영 확장 항목 | `01_design_documents/04_interface_design/integration_spec.md` IF-06 |
| 운영 보안/권한 강화(실서비스) | 운영 확장 항목 | `01_design_documents/05_reference_materials/infra.md` |

---

## 7. 핵심 문서 링크

| 카테고리 | 문서 | 목적 |
|---|---|---|
| 문서 기준 | `01_design_documents/01_governance_overview/document_standardization.md` | 문서 품질/명명 규칙 |
| 요구사항 | `01_design_documents/02_requirements_planning/requirements_srs.md` | 기능/비기능 요구사항 |
| 서비스 기획 | `01_design_documents/02_requirements_planning/service_blueprint.md` | 사용자 흐름/화면 설계 |
| 구조 설계 | `01_design_documents/03_system_design/architecture_diagram.md` | 전체 아키텍처 |
| 시퀀스 설계 | `01_design_documents/03_system_design/sequence_diagram.md` | E2E 흐름 |
| 연동 규격 | `01_design_documents/04_interface_design/integration_spec.md` | IF-01 ~ IF-06 인터페이스 |
| 기술 근거 | `01_design_documents/05_reference_materials/ai_model_overview.md` | AI 모델/파이프라인 요약 |
| 검증 보고 | `02_experiment_validation/evaluation_report.md` | 성능/통계 해석 |
| 실행 로그 | `02_experiment_validation/databricks_mlflow_pipeline_exec_log.md` | 실행 이력/재현 근거 |
| 포트폴리오 | `03_portfolio/portfolio_databricks_only.md` | 발표/면접용 요약 |
| 통합 가이드 | `03_portfolio/portfolio_unification_recommendation.md` | 1문서 병합 기준/템플릿 |
| 통합본 | `03_portfolio/portfolio_unified.md` | 제출/발표용 단일 포트폴리오 문서 |

---

## 8. 인터페이스 요약

| ID | 인터페이스 | 설명 |
|---|---|---|
| IF-01 | Telemetry Data 전송 | Ambulance App -> Telemetry Server |
| IF-02 | Telemetry Log 전송 | Ambulance App -> Telemetry Server |
| IF-03 | Blob 적재 | Telemetry Server -> Azure Blob Storage |
| IF-04 | SOAP 노트 조회 | ER Dashboard -> Databricks SQL |
| IF-05 | Judge 보정 요약 조회 | ER Dashboard -> Databricks SQL |
| IF-06 | Azure OpenAI SOAP 생성(확장) | ER Dashboard -> BFF -> Azure OpenAI |

세부 규격은 `01_design_documents/04_interface_design/integration_spec.md` 참고.

---

## 9. System Overview

```mermaid
graph LR
    A["Ambulance Vital Monitor"] -->|실시간 바이탈| B["Azure Cloud<br/>Blob -> ADLS Gen2"]
    B -->|Medallion Pipeline| C["Databricks AI/ML Engine<br/>GMAI-VL · OpenAI · Judge"]
    C -->|SOAP/Judge 결과| D["ER Dashboard"]
```

---

## 10. Related Repositories

| Repository | Description |
|---|---|
| [Ambulance-Vital-Monitor](https://github.com/Azure-Databricks-MLOps-Medical-Platform/Ambulance-Vital-Monitor) | 구급차 실시간 바이탈 모니터링 앱 (React/TypeScript) |
| [Emergency-Room-Dashboard](https://github.com/Azure-Databricks-MLOps-Medical-Platform/Emergency-Room-Dashboard) | 응급실 통합 대시보드 |

---

## 11. Documentation Standards

- 일관성(Consistency): 동일한 문서 형식/명명 규칙 사용
- 추적성(Traceability): 요구사항 -> 설계 -> 구현 -> 검증 연결 유지
- 재현성(Reproducibility): 로그/근거 기반으로 재현 가능해야 함

표준 가이드: `01_design_documents/01_governance_overview/document_standardization.md`

---

## 12. Changelog

| Date | Change |
|---|---|
| 2026-02-16 | 문서 구조를 `01_design_documents` / `02_experiment_validation` / `03_portfolio`로 재분류 |
| 2026-02-16 | README에 읽기 순서, Source of Truth, 구현/확장 범위, 핵심 문서 링크 추가 |
