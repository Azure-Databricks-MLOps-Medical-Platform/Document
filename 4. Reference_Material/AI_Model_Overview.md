# AI Model Technical Specification: GMAI-VL & LlaVa-Med

> **Project:** Azure-Databricks Unified Data Hub  
> **Topic:** Advanced Medical Vision-Language Models for Emergency Diagnosis  
> **Last Updated:** 2025.12.24  

---

## 1. 도입 배경 및 개요 (Overview)

본 프로젝트는 골든타임 내 정확한 진단을 지원하기 위해 기존의 정형 데이터(Vital Signs) 분석을 넘어선 **멀티모달(Multimodal) 의료 AI**를 도입합니다.

### 핵심 모델 구성

| 모델명 | 역할 | 특징 | 학습 데이터 |
|---|---|---|---|
| **GMAI-VL** | 의료 영상-텍스트 해석 (Backbone) | 범용 의료 지식 보유 | 550만 Image-Text Pairs (PubMed, Radiopaedia) |
| **BioMedCLIP** | 임상 문맥 매칭 (Retrieval) | 영상과 증상 텍스트 간의 연관성 분석 | PMC-15M (1500만 바이오메디컬 페어) |
| **LlaVa-Med** | 시각적 질의응답 (VQA) | 대화형 진단 보조 및 리포트 생성 | LlaVa 아키텍처 + PubMed Central Fine-tuning |

---

## 2. 모델 상세 사양 (Model Specifications)

### 2.1 GMAI-VL (General Medical AI Vision-Language)
*   **구조:** Vision Encoder (ViT-L/14) + Text Encoder (BERT-base) + Cross-Attention
*   **학습 데이터:** 550만 개의 의료 이미지-텍스트 쌍. X-ray, CT, MRI, 병리 조직 슬라이드 등을 포함.
*   **강점:** 특정 질환에 국한되지 않고 다양한 의료 영상에서의 일반적인 병변 탐지 및 해부학적 구조 인식 능력이 탁월함.

### 2.2 BioMedCLIP / LlaVa-Med (Fine-tuning Layer)
*   **목적:** 응급 상황에 특화된 정밀 진단 및 임상 추론(Clinical Reasoning).
*   **Fine-tuning:** 응급의학과 전문의의 판독 소견(Findings)과 매칭된 데이터셋으로 미세 조정.
*   **기능:**
    *   **Visual Question Answering (VQA):** "이 CT에서 뇌출혈 징후가 보이는가?" → "네, 우측 전두엽에 2cm 크기의 고음영 영역이 관찰됩니다."
    *   **Report Generation:** 영상 판독 소견서 초안 자동 생성.

---

## 3. 데이터 파이프라인 (Data Pipeline)

### Input Data (입력)
1.  **Medical Imaging (영상 데이터):**
    *   Portable CT / X-ray (구급차 내 촬영 또는 이송 전 병원 데이터)
    *   포맷: DICOM (.dcm) 또는 고해상도 JPG
2.  **Clinical Context (임상 문맥):**
    *   환자의 주호소 (Chief Complaint)
    *   실시간 바이탈 (HR, BP, SpO2, BT, RR) - *Ambulance Vital Monitor 연동*

### Process (처리 과정)
1.  **Image Encoding:** GMAI-VL이 영상을 벡터화하여 병변 특징 추출.
2.  **Context Fusion:** BioMedCLIP이 바이탈 데이터와 영상 특징을 결합하여 위급도 평가.
3.  **Inference:** LlaVa-Med가 통합 정보를 바탕으로 텍스트 형태의 진단 가이드 생성.

### Output Results (결과)
1.  **Diagnosis Probability:** "Acute Ischemic Stroke (Probability: 87%)"
2.  **Abnormality Localization:** 영상 내 병변 부위 Bounding Box 표시.
3.  **Treatment Suggestion:** "즉시 tPA 투여 고려 및 혈전제거술 팀 호출 권장."

---

## 4. 응급 진단 적용 시나리오 (Application Scenario)

### 상황: 급성 뇌졸중 의심 환자 이송 (Stroke Protocol)

| 단계 | 사용자 (구급대원/의료진) | AI 시스템 동작 (GMAI-VL + LlaVa-Med) |
|---|---|---|
| **Step 1**<br>(현장) | 구급대원이 환자의 안면 마비 확인 및 모바일 CT 촬영 후 클라우드 전송 | **[Input]** CT 영상 + "Face drop observed" 텍스트 수신 |
| **Step 2**<br>(이송 중) | 구급차 내 모니터에 분석 진행 상태 표시 | **[Analysis]** GMAI-VL이 뇌 영상에서 고음영(출혈) vs 저음영(경색) 분석<br>**[Reasoning]** 출혈이 없음(Negative Finding)을 확인하고 허혈성 뇌졸중으로 추론 |
| **Step 3**<br>(응급실) | 환자 도착 전 **ER Dashboard** 알림 수신 | **[Output]** "Ischemic Stroke 의심. tPA 투여 준비 필요." 메시지와 함께 뇌 CT상 막힌 혈관 부위 하이라이트 표시 |
| **Step 4**<br>(진료) | 의사가 AI 소견 확인 후 즉시 시술 결정 | **[Result]** 진단-치료 소요 시간(Door-to-Needle Time) **30분 단축** |

---

## 5. 기대 효과 (Expected Benefits)

*   **진단 보조의 정확성 향상:** 550만 건의 데이터로 학습된 GMAI-VL이 놓치기 쉬운 미세 병변까지 탐지.
*   **설명 가능한 AI (XAI):** LlaVa-Med가 "왜" 뇌졸중으로 판단했는지 텍스트로 근거를 제시하여 의료진 신뢰도 확보.
*   **워크플로우 최적화:** 영상 판독 대기 시간을 제거하여 골든타임 확보.
