# 📋 프로젝트 표준 문서화 가이드

> **프로젝트:** Azure-Databricks Unified Data Hub: Powering Real-time Clinical Insights for Emergency Care  
> **기간:** 2025.12.12 - 2025.12.24  
> **조직:** Microsoft / Microsoft Academy  

---

## 📌 가이드 개요

본 문서는 프로젝트 전(全) 생명주기에 걸쳐 산출물의 **일관성, 추적성, 재현성**을 보장하기 위한 표준 문서화 가이드입니다.

### 문서화 3원칙

| 원칙 | 설명 |
|---|---|
| **일관성 (Consistency)** | 모든 문서는 동일한 템플릿과 명명 규칙을 따른다 |
| **추적성 (Traceability)** | 요구사항 → 설계 → 구현 → 테스트 간 양방향 추적이 가능하다 |
| **재현성 (Reproducibility)** | 문서만으로 시스템을 재구축할 수 있을 만큼 구체적이어야 한다 |

---

## 📌 문서 제작 우선순위

```mermaid
graph LR
    subgraph P1["Phase 1: 기획 및 요구사항"]
        SRS["1.1 요구사항 정의서<br/>(SRS)"]
        SB["1.2 서비스 기획서<br/>(Service Blueprint)"]
    end

    subgraph P2["Phase 2: 시스템 설계"]
        ARCH["2.1 아키텍처 구성도"]
        SEQ["2.3 시퀀스 다이어그램"]
    end

    subgraph P3["Phase 3: 개발 및 인터페이스"]
        API["3.1 연동 규격서"]
    end

    SRS --> SB --> ARCH --> SEQ --> API

    style P1 fill:#dbeafe,stroke:#3b82f6,stroke-width:2px
    style P2 fill:#fef3c7,stroke:#f59e0b,stroke-width:2px
    style P3 fill:#d1fae5,stroke:#10b981,stroke-width:2px
```

| 우선순위 | Phase | 산출물 | 파일명 | 상태 |
|:---:|---|---|---|:---:|
|  1 | Phase 1 | 요구사항 정의서 (SRS) | `01_design_documents/02_requirements_planning/requirements_srs.md` | ✅ |
|  2 | Phase 1 | 서비스 기획서 (Service Blueprint) | `01_design_documents/02_requirements_planning/service_blueprint.md` | ✅ |
|  3 | Phase 2 | 아키텍처 구성도 | `01_design_documents/03_system_design/architecture_diagram.md` | ✅ |
|  4 | Phase 2 | 시퀀스 다이어그램 | `01_design_documents/03_system_design/sequence_diagram.md` | ✅ |
|  5 | Phase 3 | 연동 규격서 | `01_design_documents/04_interface_design/integration_spec.md` | ✅ |

---

## 📌 문서 명명 규칙

```
{PhaseFolder}/{문서파일명}.md
```

- **카테고리 폴더 규칙**: `NN_lower_snake_case` (예: `01_design_documents`, `02_experiment_validation`, `03_portfolio`)
- **설계 하위 폴더 규칙**: `NN_lower_snake_case` (예: `01_governance_overview`, `02_requirements_planning`, `03_system_design`)
- **문서 파일 규칙**: `lower_snake_case.md` (예: `requirements_srs.md`, `integration_spec.md`)
- **표기 규칙**: 문서 내부 경로/링크는 실제 파일명과 대소문자까지 동일하게 유지 (`infra.md` 등)
- **버전 관리**: Git 기반, 문서 내 `Last Updated` 필드 관리

---

## 📌 각 Phase 개요

### Phase 1. 기획 및 요구사항 (Planning & Requirements)

> **목표:** "무엇을 만들 것인가"를 정의

| 번호 | 산출물 | 목적 | 핵심 내용 |
|:---:|---|---|---|
| 1.1 | **요구사항 정의서 (SRS)** | 시스템이 충족해야 할 기능적/비기능적 요구사항 정의 | 기능 목록, 성능 요구, 보안 요구, 데이터 요구 |
| 1.2 | **서비스 기획서 (SB)** | 사용자 관점의 서비스 흐름과 주요 화면 정의 | 유저 시나리오, 화면 구성, 데이터 흐름 |

### Phase 2. 시스템 설계 (System Design)

> **목표:** "어떻게 만들 것인가"를 설계

| 번호 | 산출물 | 목적 | 핵심 내용 |
|:---:|---|---|---|
| 2.1 | **아키텍처 구성도** | 시스템의 전체 구조와 컴포넌트 관계 시각화 | Logical/Physical Architecture, Cloud Infra |
| 2.3 | **시퀀스 다이어그램** | 주요 유스케이스의 시간순 상호작용 표현 | 데이터 수집→처리→추론→시각화 흐름 |

### Phase 3. 개발 및 인터페이스 (Interface)

> **목표:** "시스템 간 어떻게 연결되는가"를 규격화

| 번호 | 산출물 | 목적 | 핵심 내용 |
|:---:|---|---|---|
| 3.1 | **연동 규격서** | 시스템 간 인터페이스 상세 스펙 정의 | API 엔드포인트, 데이터 포맷, 인증 방식, 에러 코드 |

---

