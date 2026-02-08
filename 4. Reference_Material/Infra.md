# 🏗️ DMD 프로젝트 Azure 인프라 구성

| 카테고리 | Azure 리소스 | 주요 역할 | 비고 |
|---|---|---|---|
| 실시간 데이터 수집 | Azure IoT Hub | 구급차 태블릿(디바이스) 관리, 양방향 통신, 디바이스 프로비저닝 | Device Provisioning Service(DPS)와 함께 사용 추천 |
| 실시간 데이터 수집 | Azure Event Hubs | 고속 실시간 데이터 ingestion (바이탈 사인, 위치 등 스트리밍 데이터 처리) | 대용량 이벤트 처리에 최적 |
| 서버리스 API | Azure Functions | 태블릿에서 호출하는 API 로직 (국가 통합 의료 DB 데이터 조회 및 병합) | 서버리스로 비용 효율적 |
| 서버리스 API | Azure App Service (옵션) | 태블릿 백엔드 API 호스팅 | Functions보다 지속적 실행 필요 시 사용 |
| API 관리 | Azure API Management | 국가 통합 의료 DB API 보안 게이트웨이 및 트래픽 관리 | 인증, 속도 제한, 로깅 제공 |
| 실시간 분석 (옵션) | Azure Stream Analytics | 실시간 데이터 처리 및 이상 바이탈 감지 시 알림 생성 | 즉시 알림/경고 기능 필요 시 |
| 인증 및 보안 | Azure Active Directory (Entra ID) | 태블릿 앱 사용자 인증 및 역할 기반 접근 제어 (응급요원 로그인) | Single Sign-On 지원 |
| 보안 | Azure Key Vault | 데이터 암호화 키 및 비밀 관리 | 앱 내 민감 정보 보호 |
| 보안 | Azure Defender for IoT | 태블릿 디바이스 및 IoT 보안 모니터링 | 위협 탐지 및 대응 |
| 데이터 처리 | Azure Databricks | Medallion Architecture 구현 (Bronze → Silver → Gold 레이어 처리) | 대규모 의료 빅데이터 분석 파이프라인 |
| 데이터 저장 | Azure Data Lake Storage | 처리된 데이터 장기 보관 (System of Record) | 계층적 저장 및 분석 기반 제공 |
| 모니터링 및 관찰성 | Azure Monitor | 전체 시스템 성능 및 건강 상태 모니터링 | 로그 및 메트릭 수집 |
| 모니터링 및 관찰성 | Application Insights | 태블릿 앱 크래시, 성능, 사용 패턴 추적 | 앱 레벨 상세 진단 |
| 디바이스 관리 (옵션) | Microsoft Intune | 태블릿 fleet 관리 (앱 업데이트 배포, 원격 잠금/와이프) | MDM(Mobile Device Management)으로 보안 강화 |

---

### 💰 FULL SERVICE 가격 (월간 추정)

> 중규모 운영 가정: 일 1,000건 메시지, 10TB 저장, 50명 사용자 / 2025년 기준, US East 지역, 세금 제외

| 리소스 | 실제 서비스 비용 (월간 추정) | 비고 |
|---|---|---|
| Azure IoT Hub | $25 (Standard tier) + $100 (메시지) = **약 $125** | 메시지 기반 과금 ($0.10/1M). 프로토타입 테스트에 충분 |
| Azure Event Hubs | $11 (Throughput Unit) + $28 (1M 이벤트) = **약 $39** | 대용량 스트리밍. 소량 이벤트로 저비용 |
| Azure Functions | $0.20/1M executions + $0.000016/GB-s = **약 $50** | 서버리스 로직. 무료 한도 내 |
| Azure App Service | **$55** (B1 인스턴스, $0.075/시간) | 지속 호스팅. 간헐적 사용에 무료 |
| Azure API Management | $46 (Developer tier) + 호출 $10 = **약 $56** | API 보안. Consumption으로 저비용 |
| Azure Stream Analytics | $11/시간 per SU × 1 SU = **약 $330** (24/7) | 실시간 분석. 옵션으로 생략 가능 |
| Azure Active Directory (Entra ID) | $6/user × 50 = **$300** (P1 tier) | 사용자 인증. 기본 기능 무료 |
| Azure Key Vault | $0.03/10,000 ops × 100K = **$3** | 저비용 |
| Azure Defender for IoT | $0.001/device/시간 × 10 × 720시간 = **$7.2** | IoT 보안. 최소 디바이스 |
| Azure Databricks | $0.40/DBU/시간 × 10 DBU × 720시간 = **$2,880** (Premium) | 빅데이터 처리. 무료 에디션으로 테스트 |
| Azure Data Lake Storage Gen2 | $0.023/GB × 10,000GB + ops $10 = **$240** | 대용량 저장. 최소 데이터 |
| Azure Monitor | $0.25/GB × 10GB = **$2.5** | 저비용 모니터링 |
| Application Insights | $2.30/GB × 5GB = **$11.5** | 앱 진단. 무료 한도 |
| Microsoft Intune | $6/user × 50 = **$300** | 디바이스 관리. 옵션 |
| Azure Synapse Analytics | $1.20/100 DWU/시간 × 100 DWU × 720시간 = **$864** (Dedicated) | 고성능 쿼리. Serverless 저비용 |
| Power BI Embedded | $1/시간 × 720 = **$720** (A1 capacity) | 대시보드. 무료 버전 |
| Azure SignalR Service | $0.60/1M 메시지 × 1M = **$0.6** | 저비용 알림 |
| Azure App Service / Front Door | $55 + $0.08/GB × 100GB = **$63** | 트래픽 관리. 무료 |
| Azure Health Data Services | $0.50/GB × 10GB + ops $10 = **$15** | 영상 처리. 최소 |
| **총 비용 추정** | **약 $5,000 ~ $6,000 (변동 가능)** | 사용량 기반. 프로토타입에 최적 |

---

### 실제 서비스 비용 vs 프로젝트 비용 비교

> 중규모 운영 가정: 일 1,000건 메시지, 10TB 저장, 50명 사용자 / 2025년 기준, US East 지역, 세금 제외

<table>
<thead>
<tr>
<th>리소스</th>
<th>실제 서비스 비용 (월간 추정)</th>
<th>프로젝트 비용 (월간 추정, Free tier 중심)</th>
<th>비고</th>
</tr>
</thead>
<tbody>
<tr>
<td>Azure IoT Hub</td>
<td>$25 (Standard) + $100 (메시지) = <b>약 $125</b></td>
<td><b>$0</b> (Free tier: 8,000 메시지/일)</td>
<td>실제: 메시지 기반 과금 ($0.10/1M). 프로젝트: 프로토타입 테스트에 충분</td>
</tr>
<tr>
<td>Azure Event Hubs</td>
<td>$11 (TU) + $28 (1M 이벤트) = <b>약 $39</b></td>
<td><b>$0</b> (최소 Basic tier $0.028/1M → $5 이하)</td>
<td>실제: 대용량 스트리밍. 프로젝트: 소량 이벤트로 저비용</td>
</tr>
<tr>
<td>Azure Functions</td>
<td>$0.20/1M exec + $0.000016/GB-s ≈ <b>$50</b></td>
<td><b>$0</b> (Consumption plan, 1M 무료)</td>
<td>실제: 서버리스 로직. 프로젝트: 무료 한도 내</td>
</tr>
<tr style="background-color: #1e3a5f; color: #93c5fd;">
<td><b>Azure App Service ✅</b></td>
<td><b>$55</b> (B1, $0.075/시간)</td>
<td><b>$0</b> (Free tier F1, 60분/일 CPU)</td>
<td>실제: 지속 호스팅. 프로젝트: 간헐적 사용에 무료</td>
</tr>
<tr>
<td>Azure API Management</td>
<td>$46 (Developer) + $10 호출 = <b>약 $56</b></td>
<td><b>$0.032</b>/10K calls (Consumption, $5 이하)</td>
<td>실제: API 보안. 프로젝트: Consumption으로 저비용</td>
</tr>
<tr>
<td>Azure Stream Analytics</td>
<td>$11/시간 × 1 SU = <b>약 $330</b> (24/7)</td>
<td><b>$0</b> (테스트 시 1 SU 짧은 시간, $5 이하)</td>
<td>실제: 실시간 분석. 프로젝트: 옵션으로 생략 가능</td>
</tr>
<tr>
<td>Azure Active Directory (Entra ID)</td>
<td>$6/user × 50 = <b>$300</b> (P1)</td>
<td><b>$0</b> (Free tier)</td>
<td>실제: 사용자 인증. 프로젝트: 기본 기능 무료</td>
</tr>
<tr style="background-color: #1e3a5f; color: #93c5fd;">
<td><b>Azure Key Vault ✅</b></td>
<td>$0.03/10K ops × 100K = <b>$3</b></td>
<td><b>$0</b> (첫 10,000 ops 무료)</td>
<td>실제/프로젝트: 저비용</td>
</tr>
<tr>
<td>Azure Defender for IoT</td>
<td>$0.001/device/시간 × 10 × 720h = <b>$7.2</b></td>
<td><b>$0</b> (평가 기간 무료)</td>
<td>실제: IoT 보안. 프로젝트: 최소 디바이스</td>
</tr>
<tr style="background-color: #1e3a5f; color: #93c5fd;">
<td><b>Azure Databricks ✅</b></td>
<td>$0.40/DBU × 10 DBU × 720h = <b>$2,880</b> (Premium)</td>
<td><b>$0</b> (Community Edition 또는 14일 Trial)</td>
<td>실제: 빅데이터 처리. 프로젝트: 무료 에디션으로 테스트</td>
</tr>
<tr>
<td>Azure Data Lake Storage Gen2</td>
<td>$0.023/GB × 10,000GB + $10 = <b>$240</b></td>
<td><b>$0</b> (첫 5GB 무료 + 소량 $5 이하)</td>
<td>실제: 대용량 저장. 프로젝트: 최소 데이터</td>
</tr>
<tr>
<td>Azure Monitor</td>
<td>$0.25/GB × 10GB = <b>$2.5</b></td>
<td><b>$0</b> (기본 무료)</td>
<td>실제/프로젝트: 저비용 모니터링</td>
</tr>
<tr>
<td>Application Insights</td>
<td>$2.30/GB × 5GB = <b>$11.5</b></td>
<td><b>$0</b> (기본 무료)</td>
<td>실제: 앱 진단. 프로젝트: 무료 한도</td>
</tr>
<tr>
<td>Microsoft Intune</td>
<td>$6/user × 50 = <b>$300</b></td>
<td><b>$0</b> (평가/소규모 무료)</td>
<td>실제: 디바이스 관리. 프로젝트: 옵션</td>
</tr>
<tr>
<td>Azure Synapse Analytics</td>
<td>$1.20/100 DWU × 100 DWU × 720h = <b>$864</b> (Dedicated)</td>
<td><b>$5</b>/TB queried (Serverless, $10 이하)</td>
<td>실제: 고성능 쿼리. 프로젝트: Serverless 저비용</td>
</tr>
<tr>
<td>Power BI Embedded</td>
<td>$1/시간 × 720 = <b>$720</b> (A1)</td>
<td><b>$0</b> (Power BI Free + Embedded Trial)</td>
<td>실제: 대시보드. 프로젝트: 무료 버전</td>
</tr>
<tr>
<td>Azure SignalR Service</td>
<td>$0.60/1M 메시지 × 1M = <b>$0.6</b></td>
<td><b>$0</b> (첫 20K 메시지 무료)</td>
<td>실제/프로젝트: 저비용 알림</td>
</tr>
<tr style="background-color: #1e3a5f; color: #93c5fd;">
<td><b>Azure App Service / Front Door ✅</b></td>
<td>$55 + $0.08/GB × 100GB = <b>$63</b></td>
<td><b>$0</b> (Free tier App Service)</td>
<td>실제: 트래픽 관리. 프로젝트: 무료</td>
</tr>
<tr>
<td>Azure Health Data Services</td>
<td>$0.50/GB × 10GB + $10 = <b>$15</b></td>
<td><b>$0</b> (소량 테스트 $5 이하)</td>
<td>실제: 영상 처리. 프로젝트: 최소</td>
</tr>
<tr style="font-weight: bold;">
<td>총 비용 추정</td>
<td>약 $5,000 ~ $6,000 (변동 가능)</td>
<td>약 $0 ~ $50 (Free tier 중심)</td>
<td>실제: 사용량 기반. 프로젝트: 프로토타입에 최적</td>
</tr>
</tbody>
</table>

> ✅ = 실제 프로젝트에서 사용한 서비스
