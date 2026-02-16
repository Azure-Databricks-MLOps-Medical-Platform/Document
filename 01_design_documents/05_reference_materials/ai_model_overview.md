# AI Model Technical Specification: GMAI-VL, BioMedCLIP, Azure OpenAI

> **Project:** Azure-Databricks Unified Data Hub  
> **Topic:** Emergency Clinical AI Pipeline (Databricks 기준)  
> **Last Updated:** 2025.12.24  

---

## 1. 도입 배경 및 개요 (Overview)

본 프로젝트는 응급 환자 골든타임 대응을 위해 정형 바이탈 데이터와 비정형 의료 이미지를 결합한 **멀티모달 의료 AI 파이프라인**을 구성한다.  
Databricks 기준 핵심 결과는 `P2T2.ai_results.*` 테이블에 저장된다.

### 핵심 모델 구성

| 모델명 | 역할 | 주요 입력 | 주요 출력(저장 위치) |
|---|---|---|---|
| **GMAI-VL** | 의료 영상 이해 기반 추론 보강 | Gold 환자 요약 + 의료 영상 | 임상 해석 피처 |
| **BioMedCLIP** | 영상-텍스트 매칭 | DICOM/JPG + 환자 문맥 | `P2T2.ai_results.biomedclip_results` |
| **Azure OpenAI (`gpt-51-deploy`)** | SOAP 노트 생성 | `P2T2.gold.patient_clinical_summary` | `P2T2.ai_results.openai_soap_notes` |
| **LLM-as-a-Judge (`gpt-51-deploy`)** | SOAP 품질 평가/보정 | SOAP + 환자 컨텍스트 | `judge_evaluation`, `correction_summary` |

---

## 2. 모델 상세 사양 (Model Specifications)

### 2.1 GMAI-VL (Vision-Language Backbone)
- **역할:** 의료 영상과 임상 텍스트를 함께 해석할 수 있는 기반 멀티모달 모델
- **활용 위치:** Databricks `41_GMAI_VL_ImageAnalysis.ipynb`
- **기대 효과:** 영상 기반 이상 징후를 정형 임상 데이터와 함께 판단

### 2.2 BioMedCLIP (Image-Text Matching)
- **역할:** 환자 임상 문맥과 영상 특징의 유사도 매칭
- **활용 위치:** Databricks `42_BioMedCLIP_Matching.ipynb`
- **출력 테이블:** `P2T2.ai_results.biomedclip_results`

### 2.3 Azure OpenAI + Judge 파이프라인
- **SOAP 생성:** `40_OpenAI_Clinical_Inference.ipynb` → `P2T2.ai_results.openai_soap_notes`
- **Judge 평가:** `60_LLM_Judge_Pipeline.ipynb` → `P2T2.ai_results.judge_evaluation`
- **보정 요약:** `61_Correction_Summary.ipynb` → `P2T2.ai_results.correction_summary`

---

## 3. 데이터 파이프라인 (Data Pipeline)

### Input Data (입력)
1. **정형 데이터:** `P2T2.gold.patient_clinical_summary` (환자별 집계 바이탈/임상 요약)
2. **비정형 데이터:** DICOM/JPG 의료 영상 및 메타데이터

### Process (처리)
1. BioMedCLIP/GMAI-VL로 환자-영상 문맥 매칭
2. Azure OpenAI로 SOAP 노트 생성
3. Judge 파이프라인으로 품질 점수화 및 보정 요약 생성

### Output Results (결과)
1. SOAP 노트: `P2T2.ai_results.openai_soap_notes`
2. Judge 평가: `P2T2.ai_results.judge_evaluation`
3. 보정 요약: `P2T2.ai_results.correction_summary`

---

## 4. 응급 진단 적용 시나리오 (Application Scenario)

| 단계 | 사용자 액션 | AI 시스템 동작 |
|---|---|---|
| **Step 1** | 환자 이송 중 바이탈 데이터 수집 | Gold Layer 환자 요약 데이터 갱신 |
| **Step 2** | 응급실에서 AI 결과 조회 | SOAP 노트 조회 (`openai_soap_notes`) |
| **Step 3** | 저품질 SOAP 검토 필요 | Judge 점수/평가 조회 (`judge_evaluation`) |
| **Step 4** | 최종 진료 판단 | 보정 요약 확인 (`correction_summary`) 후 의사결정 |

---

## 5. 기대 효과 (Expected Benefits)

- **임상 문서 품질 향상:** SOAP 생성 후 Judge 평가/보정으로 일관성 강화
- **설명 가능성 강화:** 평가 점수와 보정 근거를 함께 제공
- **워크플로우 단축:** 데이터 집계-생성-평가가 Databricks 파이프라인으로 일원화
