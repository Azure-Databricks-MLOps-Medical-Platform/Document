https://github.com/Azure-Databricks-MLOps-Medical-Platform/Document

## PROJECT OUTLINE

---

## PROJECT INFORMATION

---

**Name** :  Azure-Databricks Unified Data Hub: Powering Real-time Clinical Insights for Emergency Care

**Period :**   2025.12.12 - 2025.12.24

**Organization** : Microsoft/Microsoft Academy

**Key Technologies :**  

- **Cloud Foundation & Storage:** Azure, Azure Data Lake Gen2
- **Data Processing & Pipeline:** Azure Databricks, SQL
- **Intelligence & Modeling:** Python, OpenAI API
- **Insight & Visualization:** PowerBI, Google Analytics
- **Development & Collaboration:** GitHub, Teams, Notion

## **PROJECT R&R(Role & Responsibility)**

---

- **프로젝트 리더 (Project Leader):**
    - 목표 정의 및 범위 관리 (Scope Management): 프로젝트 배경,자료조사,목표 설정, 요구사항 작성, 프로젝트 구축 범위 설정
    - 일정 계획 및 리소스 배분 (Planning): 업무 세분화(WBS), 팀원 역할 배분
    - 소통 및 의사결정 (Communication):  팀 내 의사결정 주도
    - 리스크 관리 및 문제 해결 (Risk Management): 리스크 사전 식별, 이슈 발생 시 대응 방안 수립
    - 품질 보증 및 성과 측정 (Quality Assurance): 결과물 검토, 목표 대비 성과 측정
- **데이터 엔지니어 (Data Engineer)**
    - 합성 데이터 설계 (Synthetic Data Engineering):
        - **국가 표준 의료 데이터 카탈로그(NHIS, HIRA) 메타데이터 분석** → 인조 데이터 생성
        - 의료통계 논문 기반 데이터 분포 및 통계량 확인 → MCMC 알고리즘으로 질병 발생률 확률적 조정
    - 데이터 파이프라인 구축 (ETL Pipeline):
        - **Bronze/Silver/Gold** 레이어 아키텍처 (Medallion Architecture) 설계 및 구현
        - Azure Data Lake Gen2 및 Spark (Databricks) 기반의 대용량 의료 로그 처리 구현
        - HL7 CDA 문서 파싱 및 비정형 의료 영상(DICOM) 메타데이터 추출, 레퍼런스 데이터 수집
- **데이터 사이언티스트 & MLOps (Data Scientist & MLOps Lead):**
    - 멀티모달 ML 모델 통합 및 최적화:
        - **GMAI-VL (General Medical AI Vision-Language)**: 550만 이미지-텍스트 페어 기반 의료 VLM 도입
        - **BioMedCLIP / LlaVa-Med**: 의료 영상 해석 및 임상 추론 결합 모델 Fine-tuning
    - MLOps 아키텍처 설계 (MLflow):
        - **Experiment Tracking**: 하이퍼파라미터 튜닝 이력 관리 및 최적 모델 선정
        - **Model Registry**: 학습된 모델의 버전 관리 및 배포 파이프라인(CD) 자동화
- **핀옵스 (FinOps):**
    - Azure 비용 분석 및 최적화

## PROJECT BACKGROUND

---

 본 프로젝트는 한국의 고령화현상으로 인한 의료 수요 급증과 저출산과 의료파업 장기화로 인한 필수의료 인력 부족으로 발생하는 '지역 의료 공백' 및 '조사망률 상승' 문제를 해결하기 위해 기획,실행되었다.

 현재 정부와 민간 차원에서 의료 인력 확대 및 PA 간호사의 업무 범위 조정등의 변화가이어지고 있으나, 한정된 자원으로 폭증하는 의료 수요를 감당하기에는 한계가 있다. 따라서 단순한 인력 충원을 넘어, 데이터와 AI를 활용한 근본적인 '의료 업무 재설계(Process Reengineering)'가 필수적이라고 판단하여 그 중 하나인 ‘진료자동화’를 제안하고자 하였다.

응급 상황에서의 신속한 의사결정을 지원하기 위해, 환자의 실시간 생체 데이터와 의료 기록을 통합 분석하는 **멀티모달 ML 및 LLM 기반 CDSS(임상의사결정지원시스템)**를 개발하였습니다. 방대한 의학 정보를 즉시 실행 가능한 진료 가이드로 전환함으로써 의료진의 인지 부하를 경감하고, 처치 효율성을 극대화하여 **필수의료 인력 공백 문제를 기술적으로 보완**하고자 합니다

## PROJECT INTRODUCTION

---

본 프로젝트는 Azure-Databricks 기반의 통합 데이터 허브를 구축하여 응급 의료 현장의 데이터 통합 및 실시간 인사이트 도출을 실현하고자 하였다. 데이터 설계패턴중 하나인 메달리온 **아키텍처**를 통해 방대한 의료 로그를 체계화하고, **MCMC 알고리즘** 기반의 고정밀 합성 데이터를 설계하여 임상적 신뢰성이 확보된 데이터 환경을 조성헸디. 기술적으로는 GMAI-VL 및 BioMedCLIP 등 **멀티모달 AI 모델**과 Azure OpenAI 를 결합하여, 실시간 생체 데이터와 비정형 영상 정보를 즉시 실행 가능한 진료 가이드로 전환하는 차세대 CDSS를 개발하였다.

시스템의 안정적 운영을 위해 **MLflow 기반의 MLOps 아키텍처**를 설계하고, **LLM-as-a-Judge** 기법으로 모델의 추론 성능을 고도화했습니다. 본 플랫폼은 의료진의 과도한 인지 부하를 경감하고 처치 생산성을 획기적으로 향상시켜, 기술을 통해 지역 및 필수 의료 공백 문제를 보완하고 의료 시스템의 지속 가능성을 제시하는 것을 최종 목표로 합니다.

## PROJECT DETAIL INFORMATION

---

**🟦 멀티모달 머신러닝(ML) 기반의 통합 지능형 임상 의사결정 지원 시스템(CDSS)**

본 프로젝트는 환자의 실시간 생체 신호, 비정형 의료 영상(DICOM), 표준화된 의료 기록(HL7 CDA)을 하나로 통합하는 통합데이터 허브를 구축했습니다.

- **데이터 전략(거버넌스) :** Azure Databricks의 메달리온 아키텍처(Medallion Architecture)를 채택하여 환자의 의료기록데이터를 정제하고, MCMC(Markov Chain Monte Carlo) 알고리즘을 활용한 합성 데이터 엔지니어링으로 실제 질병 분포를 정밀하게 반영한 고품질 데이터셋을 확보했습니다.
- **멀티모달 AI 엔진:** 550만 개의 이미지-텍스트 페어를 학습한 **GMAI-VL** 및 **BioMedCLIP** 등의 최첨단 의료 VLM을 도입했습니다. 이를 OpenAI API와 결합하여 단순한 데이터 수치를 넘어, 의료진이 즉시 실행 가능한 형태의 '진료 가이드'를 LLM이 생성하도록 설계했습니다.

**🟦 Databricks MLfow를 통한 MLOps** 

단순한 모델 개발에 그치지 않고, 실제 의료 현장에서의 신뢰성과 지속 가능성을 확보하기 위한 운영 체계를 강화했습니다.

- **MLOps & 품질 관리:** **MLflow**를 통해 하이퍼파라미터 튜닝 이력을 관리하고, (**LLM-as-a-Judge** 기법을 도입하여 모델의 임상 추론 성능을 객관적으로 검증)
- **실시간 인사이트 제공:** 처리된 데이터는 PowerBI와 Google Analytics를 통해 시각화되어, 의료진이 환자의 상태 변화를 한눈에 파악하고 즉각적인 처치를 수행할 수 있는 대시보드 환경을 제공합니다.
- **FinOps 기반 최적화:** Azure 클라우드 자원의 효율적 배분과 비용 분석을 통해, 실제 병원 환경 도입 시의 경제적 타당성까지 고려했습니다.

### 🟦 ARCHITECTURE

---

![ [Fig.01 Architecture for Presentation]](attachment:dfa40931-4105-44dc-a86c-d79a26d27bf2:Project_dmd__Cloud_Architecture_Overview.png)

 [Fig.01 Architecture for Presentation]

- **Logical Architecture**
    
    ```mermaid
    graph TD
        subgraph INPUT ["INPUT"]
            DB1["National Integrated Medical DB"]
            App1["Azure App Service"]
            Func["Azure Function / <br/>Azure API Management"]
        end
    
        subgraph PROCESS ["PROCESS (Azure Databricks: Unified Data Analytics Platform)"]
            subgraph Medallion ["Medallion Architecture (Delta Lake)"]
                Bronze["Bronze Layer<br/>(Raw: JSON/CSV)"]
                Silver["Silver Layer<br/>(Cleaned/Filtered Data)"]
                Gold["Gold Layer<br/>(Aggregated / AI Result Data)"]
            end
            
            ADLS["Azure Data Lake Storage Gen2<br/>(system of record)"]
            HospDB[("Hospital Operations DB<br/>(On Premise)")]
            Images["CT / MRI Images"]
            OpenAI[["OpenAI"]]
        end
    
        subgraph OUTPUT ["OUTPUT"]
            Synapse["Azure SQL Database"]
            App2["Azure Web App Service"]
        end
    
        %% Connections: Input to Process
        DB1 -- "API" --> App1
        App1 --> Bronze
        Func -- "Ingest / Capture" --> ADLS
    
        %% Connections: Internal Process
        ADLS --> Silver
        Bronze --> Silver
        Silver --> Gold
        HospDB --> Gold
        Images -- "Sync" --> HospDB
        Images --> OpenAI
        
        Gold -- "ML Model" --> OpenAI
        OpenAI -- "AI Inference Result" --> Gold
    
        %% Connections: Process to Output
        Gold -- "JDBC / ODBC" --> Synapse
        Synapse <--> App2
    
        %% Styling
        style PROCESS fill:#fff1f1,stroke:#f66,stroke-width:2px
        style Medallion fill:#fff,stroke:#333,stroke-dasharray: 5 5
        style OpenAI fill:#f9f,stroke:#333,stroke-width:2px
        style Bronze fill:#fff5ad
        style Silver fill:#d3d3d3
        style Gold fill:#ffcc00
    ```
    
- **Data Flow**
    
    ```mermaid
    graph TD
        %% 1. Data Ingestion & Generation
        subgraph S1 [Step 1: Data Acquisition & Generation]
            A1[National Medical Metadata] --> B1[MCMC Probability Adjustment]
            B1 --> C1([Synthetic Medical Data])
            D1[Real-time HL7 CDA / DICOM] --> E1([Live Clinical Logs])
        end
    
        %% 2. Bronze: Landing
        subgraph S2 [Step 2: Bronze - Raw Landing]
            C1 & E1 --> F1[Bronze Layer: Raw Format Storage]
            note1[Store as JSON/CSV/Parquet] --- F1
        end
    
        %% 3. Silver: Refinement (Processing Focus)
        subgraph S3 [Step 3: Silver - Data Refinement]
            F1 --> G1{Data Processing & Cleaning}
            G1 -->|HL7 Parsing| H1[Structured Medical Records]
            G1 -->|DICOM Metadata Extraction| I1[Image Metadata]
            G1 -->|Anonymization| J1[Refined Clinical Data]
            H1 & I1 & J1 --> K1[Silver Layer: Cleaned & Filtered]
        end
    
        %% 4. AI Transformation
        subgraph S4 [Step 4: AI Enhancement & Inference]
            K1 --> L1[Multimodal Model: GMAI-VL / BioMedCLIP]
            L1 --> M1[Azure OpenAI API: Clinical Reasoning]
            M1 --> N1([AI-Generated Diagnosis Guides])
        end
    
        %% 5. Gold: Insight Aggregation
        subgraph S5 [Step 5: Gold - Business/Clinical Logic]
            K1 & N1 --> O1[Data Aggregation & Joining]
            O1 --> P1[Gold Layer: Final Actionable Insights]
        end
    
        %% 6. Serving
        subgraph S6 [Step 6: Serving & Consumption]
            P1 --> Q1[Azure SQL Database]
            Q1 --> R1[Azure Web App Dashboard]
            Q1 --> S1_App[Real-time CDSS Guide for Medics]
        end
    
        %% Styling
        style S2 fill:#fff5ad,stroke:#d4af37
        style S3 fill:#e1e1e1,stroke:#a6a6a6
        style S5 fill:#ffcc00,stroke:#d4af37
        style S4 fill:#f0f7ff,stroke:#0078d4
        style N1 fill:#f9f,stroke:#333
    ```
    
- **MLOps(MLflow)**
    
    ```mermaid
    graph TD
        %% 1. Data Ingestion & Generation
        subgraph S1 [Step 1: Data Acquisition & Generation]
            A1[National Medical Metadata] --> B1[MCMC Probability Adjustment]
            B1 --> C1([Synthetic Medical Data])
            D1[Real-time HL7 CDA / DICOM] --> E1([Live Clinical Logs])
        end
    
        %% 2. Bronze: Landing
        subgraph S2 [Step 2: Bronze - Raw Landing]
            C1 & E1 --> F1[Bronze Layer: Raw Storage]
        end
    
        %% 3. Silver: Refinement
        subgraph S3 [Step 3: Silver - Data Refinement]
            F1 --> G1{Data Processing & Cleaning}
            G1 --> J1[Refined Clinical Data]
        end
    
        %% 4. MLOps with MLflow (반영된 부분)
        subgraph S4 [Step 4: MLOps - MLflow Lifecycle]
            J1 --> L1[Model Training: GMAI-VL / BioMedCLIP]
            
            subgraph MLflow [MLflow Platform]
                direction TB
                M1[Experiment Tracking: Hyperparameter]
                M2[Model Registry: Version Control & Approval]
            end
            
            L1 --> M1
            M1 -->|Select Best Model| M2
            M2 -->|Model Deployment / CD| N1[Inference Engine: Multimodal Reasoning]
        end
    
        %% 5. Gold & AI Inference
        subgraph S5 [Step 5: Gold - Actionable Insights]
            J1 --> O1[Data Aggregation]
            N1 -->|AI Inference Result| O1
            O1 --> P1[Gold Layer: Final Clinical Insights]
        end
    
        %% 6. Serving
        subgraph S6 [Step 6: Serving & Consumption]
            P1 --> Q1[Azure SQL Database]
            Q1 --> R1[Azure Web App/Real-time CDSS Guide]
        end
    
        %% Styling
        style S4 fill:#fdf2ff,stroke:#a435f0,stroke-width:2px
        style MLflow fill:#ffffff,stroke:#a435f0,stroke-dasharray: 5 5
        style M1 fill:#f5e6ff,stroke:#a435f0
        style M2 fill:#f5e6ff,stroke:#a435f0
        style N1 fill:#f9f,stroke:#333
        style S5 fill:#ffcc00
    ```
    

### 🟦 데이터(Data)

---

**1. 임상 및 정형 데이터 (Structured Data)**

가장 기본이 되는 데이터로, 주로 **EHR(전자건강기록)**에서 추출됩니다.

- **인적 사항:** 연령, 성별, 체질량지수(BMI), 직업, 거주 지역 등.
- **활력 징후(Vital Signs):** 혈압, 맥박, 호흡수, 체온 등.
- **검사 수치:** 혈액 검사(CBC, 전해질 등), 소변 검사, 당화혈색소 수치 등.
- **투약 및 처방 기록:** 과거 및 현재 복용 약물, 알레르기 반응, 약물 상호작용 내역.

**2. 의료 영상 및 이미지 데이터 (Imaging Data)**

병변의 물리적 상태를 확인하기 위한 핵심적인 비정형 데이터입니다.

- **방사선 영상:** X-ray(흉부, 근골격), CT, MRI, 초음파(US), PET/SPECT.
- **병리 이미지:** 조직 생검 슬라이드 영상(WSI).
- **임상 이미지:** 안저 촬영(Fundus), 피부과 더모스코피(Dermoscopy), 내시경 영상 등.

**3. 비정형 텍스트 및 음성 데이터 (Unstructured Text & Audio)**

의료진의 판단과 환자의 주관적 증상을 담고 있습니다.

- **임상 노트:** 의사의 진료 기록(Soap Note), 간호 기록지, 퇴원 요약지.
- **의학 문헌 및 가이드라인:** 최신 논문, 표준 진료 지침(CPG) 데이터베이스.

**4. 생체 신호 및 시계열 데이터 (Time-series & Sensor Data)**

연속적인 변화를 감지하여 응급 상황을 예측하는 데 사용됩니다.

- **연속 모니터링:** 심전도(ECG/EKG), 뇌파(EEG), 산소포화도(SpO2) 시계열 데이터.
- **웨어러블 데이터:** 스마트워치 등을 통한 활동량, 수면 패턴, 실시간 심박수.

**5. 멀티오믹스 데이터 (Multi-omics Data)**

정밀 의료와 개인 맞춤형 치료를 위해 최근 중요도가 높아지고 있습니다.

- **유전체(Genomics):** DNA 서열 및 변이 정보.
- **전사체(Transcriptomics) 및 단백질체(Proteomics):** 유전자 발현 패턴 및 단백질

---

- **합성 의료 데이터 (Synthetic Data):** 국가 표준 의료 데이터 카탈로그(NHIS, HIRA)의 메타데이터를 기반으로 설계된 **통계 기반 보정 데이터**입니다.
    - 의료 통계 논문상의 질병 발생률을 반영하기 위해 $MCMC$**(Markov Chain Monte Carlo)** 알고리즘을 적용하여 데이터의 분포를 확률적으로 정밀하게 조정하였습니다.
    - 참조 : https://www.kaggle.com/datasets/divyabhavana/synthetic-healthcare-dataset
- **표준 임상 데이터 (Standard Clinical Records):** 의료 정보 교환의 국제 표준인 **HL7 CDA** 형식의 문서 데이터 및 비정형 의료 로그입니다.
    - 참조 : https://www.kaggle.com/datasets/prasad22/healthcare-dataset
- **의료 영상 데이터 (Medical Imaging):** 비정형 데이터인 **DICOM** 포맷의 의료 영상(CT, MRI) 및 여기서 추출된 임상 메타데이터입니다. A의 ~를 참조하였습니다.
    - 참조 :
    1. https://www.kaggle.com/c/rsna-str-pulmonary-embolism-detection/data
    2. https://www.kaggle.com/c/siim-covid19-detection/data

### 🟦 **인공지능 및 추론 모델 (AI & Inference Models)**

---

시각 정보와 임상 텍스트를 통합 분석하여 의료진의 의사결정을 지원하는 핵심 엔진입니다.

| 카테고리 | 주요 모델 및 기술 | 역할 및 상세 내용 |
| --- | --- | --- |
| **Multimodal VLM** | **GMAI-VL** | 550만 개의 이미지-텍스트 페어를 학습하여 의료 영상과 임상 맥락을 동시 이해 |
| **Medical Imaging AI** | **BioMedCLIP / LlaVa-Med** | 의료 영상 특화 $Fine-tuning$을 통해 정밀한 영상 해석 및 임상 추론 수행 |
| **Reasoning LLM** | **OpenAI API** | 가공된 멀티모달 데이터를 바탕으로 즉시 실행 가능한 형태의 진료 가이드 생성 |
| **Quality Evaluation** | **LLM-as-a-Judge** | 생성된 진료 가이드의 임상적 타당성과 신뢰성을 AI 기반으로 객관적 검증 |

### 🟦 결과 (Results)

---

![[Fig.02 Azure App Service UI(구급차 화면)]](attachment:1365a646-4b00-4c0e-9a17-a920450a3a9b:8580A2A7-28B3-41AD-9E93-34BD32FE319C.png)

[Fig.02 Azure App Service UI(구급차 화면)]

![[Fig.03 Azure App Service UI(응급실 화면)]](attachment:c1e81db7-afb7-406b-8744-82a72217b51d:80E5E001-6B47-4C78-B52D-280D07423B98.png)

[Fig.03 Azure App Service UI(응급실 화면)]

![[Fig.04 Azure App Service UI(AI 의사결정 지원탭)] ](attachment:9d4b29f0-9eeb-4332-8ce2-95247dc5a236:231910FA-0599-409D-A18E-DB4F9A64245F.png)

[Fig.04 Azure App Service UI(AI 의사결정 지원탭)] 

# PROJECT REVIEW

---

### 🟦 Problem - Solving

---

### 1. 의료데이터 수집의 법적제약 및 공개데이터 부족

- **배경**
    
    응급 환자의 골든타임 확보를 위한 위험도 예측 모델을 검증하기 위해서 환자의 실시간 바이탈 사인(혈압, 맥박)과 이에 따른 응급 처치 결과 데이터가 필수적
    
- **해결 과정**
    
    팀원의 지인 의료인으로부터 자문을 구해 사전분포를 정의하고, **MCMC(Markov Chain Monte Carlo) 알고리즘**을 적용하여 의학적 정합성을 갖춘 데이터를 생성했습니다.
    
    *초기 Bootstrapping기법을 사용하려 하였으나 변수 간의 **임상적 상관관계**를 반영하지 못하는 한계가 있어 MCMC알고리즘 적용
    
- **결과 및 향후 개선 사항**
    
    혈압이 떨어지면 맥박이 오른다와 같은 생리학적 특성이 반영된 시뮬레이션 데이터를 구축
    
    현실과 동떨어진 노이즈 데이터로 인한 모델의 환각현상을 방지
    

### 2. Azure Key Vault와 Databricks 연동 시 IAM 권한 분리 문제

- **원인**
    
    Key Vault 리소스를 생성하고 Databricks에서 Secret을 호출했으나, 리소스의 Owner 권한을 가지고 있었음에도 불구하고 에러가 발생하며 접근거부현상 발생
    
- **해결 과정**
    
    Owner 권한은 리소스를 생성/삭제할 수 있는 관리 권한일 뿐, Key Vault 내부에 저장된 실제Secret을 읽을 수 있는 데이터 접근 권한은 포함하지 않음을 확인
    
    권한 재설계 (IAM):
    
    사용자(Me): IAM 설정에서 제 계정에 'Key Vault Administrator' 역할을 별도로 할당하여 Secret 관리 권한을 확보했습니다.
    
    시스템(Databricks): Databricks 서비스 자체에는 최소 권한 원칙을 적용하여, 수정/삭제는 불가능하고 오직 읽기만 가능한 'Key Vault Secrets User' 역할을 부여했습니다.
    
- **결과 및 향후 개선 사항**
    
    소스 코드 상에 어떠한 비밀번호나 키 값도 노출시키지 않는 환경을 구축
    

### 3. 실시간성 구현으로 인한 데이터 유실 발생

- **원인**
실시간성을 위해 생성된 로그를 대시보드로 직접 전송
하지만 네트워크 불안정 시 패킷이 Loss되고, 지나간 환자 상태를 다시 조회할 수 없는 데이터 휘발 문제발생
- **해결 과정**
    - 의료 도메인 특성상 데이터 무결성과기록 보관이 선행되어야 한다고 판단
    - 이에 따라 데이터를 곧바로 시각화하지 않고, 먼저 DB에 안전하게 적재한 후 조회하는 Batch Layer를 우선 구축하여 안정성을 확보
    
    프로젝트의 진행을 위해 새로운 기능보다는 직관적인 해결 방법으로 접근.
    
- **결과**
    
    시스템 장애 시에도 환자 기록이 유실되지 않는 내결함성을 확보
    

### 4. Databricks(Spark) Driver 메모리문제 발생

- **원인**
    
    수백만 건의 대용량 로그 데이터를 분석하는 과정에서, toPandas()를 실행하면 클러스터 Driver Node가 멈추거나 **Out Of Memory** 에러가 발생
    처리 속도를 높이기 위해 Worker Node의 개수를 늘려보았으나(Scale-out), Driver의 메모리 부족 현상은 전혀 개선되지 않았음
    
- **해결 과정**
    
    **구조적 병목:** 
    
    Spark의 collect() 계열 함수는 분산된 모든 데이터를 **단일 Driver Node의 메모리**로 집중시킵니다. 따라서 Worker Node를 아무리 늘려도, 최종 데이터를 받아내는 Driver의 물리적 메모리 한계인 병목현상은 해결되지 않음을 파악
    
    **비용 비효율성:**
    
    Driver Node의 사양 자체를 높이는 **Scale-up** 방식을 고려했으나, 데이터는 지속적으로 증가할 것이므로 하드웨어 증설은 일시적일 뿐 비용 효율의 문제를 해결하지 못함
    
    ***-> 하드웨어 비용을 늘리는 대신, 데이터 이동을 최소화하는 코드 최적화로 문제를 해결***
    
    모든 데이터를 Driver로 가져와서 Python으로 연산하는 방식을 버리고, **Spark SQL**을 활용해 분산 환경에서 집계 연산을 모두 마친 후 요약된 결과만 가져오도록 로직을 수정
    
    복잡한 데이터 프레임 조작이 필요한 경우, 로컬 Pandas 대신 Databricks 내장 Pandas API를 적용했습니다 이를 통해 기존 Pandas 문법을 유지하면서 연산은 여러 노드에서 분산 처리되도록 하여 메모리 부하를 분산시킴
    
    (어디서 어떤 부분에 개선사항인지 체크) 
    
    데이터를 Driver로 전송하는 네트워크 오버헤드를 제거함으로써, 전체 분석 파이프라인의 처리 속도를 약 5배 단축할수 있을것이다.
    
    고사양 인스턴스로의 Scale-up 없이 기존 리소스만으로 메모리문제를 해결하여 클라우드 비용을 절감할 수 있을것이다.
    

### 🟦 Improvements

---

- Polling 방식에서 Event-Driven(Push) 방식으로의 전환을 통한 지연 시간 최소화
    - 현재 시스템은 분석결과를 먼저 DB에 적재한 후, 대시보드가 주기적으로 DB를 조회하는 Polling 방식으로 구현
    - 데이터 파이프라인을 모든 데이터를 DB에 안전하게 저장하고, 추후 사후 분석 및 의료 분쟁 시 증거 자료로 활용할 수 있는 **저장용**과 DB를 거치지 않고 WebSocket등을 통해 대시보드로 즉시 JSON 패킷을 전송하는 **알림용**으로 이원화하여 속도와 안정성을 동시에 확보.

### 🟦 References

---