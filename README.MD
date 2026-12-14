# 중소형 병원 하이브리드 클라우드 보안 아키텍처 (Wazuh 기반 SIEM)

- **기간**: 2026.04 ~ 2026.06 (2개월) / **형태**: 팀 프로젝트 (3인)
- **담당**: Wazuh 보안 관제 인프라 설계와 구축, 탐지 규칙 작성, 관제 서버 장애 자동 복구
- 온프레미스(민감 데이터), AWS(운영), GCP(DR)로 나뉜 인프라의 로그를 Wazuh로 모아 통합 관제

## 결과 요약

- 관제 서버 장애 시 자동 복구 실측: **관제 3분 4초 / Indexer 3분 9초 / 모니터링 1분 58초** (목표 10분)
- 진료 시간 외 DB 접근 등 탐지와 억제 규칙 **220여 개** 작성, `wazuh-logtest`로 하나씩 검증 후 적용
- 랜섬웨어 시나리오를 재현해 단계별 탐지와 Slack 알림 확인

![Wazuh 아키텍처](./images/wazuh_architecture.png)

## 왜 Wazuh인가

- 서버의 로그와 행위를 실시간으로 감시해 보안 위협을 탐지하는 오픈소스 SIEM
- 온프레미스, AWS, GCP 환경에 맞춰 탐지 규칙을 처음부터 직접 설계할 수 있음
- 목표는 사전 차단이 아니라 빠른 탐지

## 왜 Ansible인가

- Wazuh는 설치 순서가 하나라도 틀리면 설치 자체가 안 되고, Wazuh 공식 문서도 Ansible 배포를 권장
- 태그 기반 플레이북으로 설치, 설정, 룰, 에이전트, 모니터링을 구간별로 분리 → 오류가 난 구간만 다시 실행 가능
- 서버 추가나 룰 변경 시 플레이북 한 번으로 전체 서버에 같은 설정 적용

## 탐지 규칙

- 온프레미스는 진료 시간 외와 주말 DB 접근, AWS는 RDS 대량 조회, GCP는 Cloud SQL 외부 IP 접속처럼 환경마다 탐지 규칙을 직접 작성 → 억제 규칙 포함 220여 개
- 모든 규칙은 `wazuh-logtest`로 하나씩 검증한 뒤 적용
- 억제 규칙은 적용 후 대시보드에 더 이상 뜨지 않는지 하나씩 확인
- Slack 알림은 level 12 이상만 전송

## 핵심 설계 포인트

- **Terraform 코드 관리**: 담당한 관제와 로그 수집 인프라(CloudTrail, GuardDuty, VPC Flow Log, VPN, WAF 로그 수집, S3, Lambda)를 코드로 관리. 비밀번호와 서버 IP는 Terraform Cloud sensitive 변수로 설정. GitHub와 Terraform Cloud를 연동해 merge 시 Plan 자동 실행, Apply는 결과를 확인한 뒤 수동 실행
- **Bedrock 일일 보안 보고서**: `EventBridge(08:30) → Lambda → S3 로그와 취약점 데이터 → Bedrock(Claude Haiku) → Slack`. 로그가 외부로 나가지 않도록 AWS 내부망만 사용하고, Bedrock이 입력 데이터를 모델 학습에 쓰지 않는 점을 확인한 뒤 채택. 보고서 형식이 정형화돼 있어 저비용 Haiku로 충분하다고 판단
- **Prometheus, Grafana 모니터링**: Wazuh(보안 이벤트)와 별도로 인프라 상태를 보는 모니터링 서버 구성. 각 서버(AWS, GCP, 온프레미스)에 Alloy를 두고 지표를 Push로 수집. 프로세스 다운과 EC2 장애를 구분해 다른 알람 경로로 대응
- **장애 자동 복구**: 관제, Indexer, 모니터링 서버 각각 골든 AMI와 Lambda로 자동 복구. EventBridge가 EC2 중지와 종료를 감지하면 Lambda가 같은 고정 IP로 서버를 다시 생성. Indexer와 모니터링 서버는 데이터를 별도 EBS에 두고 새 서버에 다시 연결해 데이터 유지
  - 복구 영상: [관제, Indexer, 모니터링 서버 복구](https://github.com/kkhwan0822-collab/hybrid-hospital-system/issues/2)
- **ISMS-P 로그 보존**: 보안 로그 2년 보존, 90일 후 Glacier 이동, S3 버저닝과 KMS 암호화로 위변조 방지

## 탐지 검증: 랜섬웨어 시뮬레이션

`드로퍼 배포 → 권한 상승 → 파일 암호화 → 확장자 변경 → 원본 삭제` 과정을 재현해 탐지 확인

| 단계 | 결과 |
|---|---|
| 드로퍼 생성 | level 14 → Slack |
| sudo root 전환 | level 8 → 대시보드 |
| 대량 암호화, 확장자 변경, 원본 삭제 | level 15 → Slack |

https://github.com/user-attachments/assets/d7541fd1-b508-431a-aafc-5c01944fed6c

## 트러블슈팅

### 1) 통합 서버 2대 클러스터의 데이터 연속성 문제 → Indexer 분리
처음에는 룰과 에이전트를 공유하려고 Manager, Indexer, Dashboard를 모두 담은 통합 서버 2대를 클러스터로 구성. 두 서버의 Indexer가 각자 따로 동작해 장애 시 데이터 연속성이 깨지는 문제를 확인하고, Indexer를 별도 서버 한 대로 분리

### 2) 마스터 중지 시 대시보드가 멈추는 이중화 한계 → 단일 서버와 Lambda 자동 복구**
마스터와 워커 클러스터에서 마스터를 멈추자 워커의 대시보드도 멈춤. 인증 토큰이 마스터에만 있고 대시보드가 마스터 API에만 연결되는 구조임을 공식 문서로 확인. 관제 서버가 멈춰도 에이전트가 로그를 보관해 손실이 없으므로 서버를 한 대로 줄이고 Lambda 자동 복구로 보완. 에이전트가 고정 사설 IP로 로그를 보내므로 ASG 대신 같은 IP로 재생성하는 Lambda 방식 선택. **목표 10분 → 실측 3분 4초**

### 3) Wodle 중복 수집과 CloudWatch 감지 지연**
관제 서버가 2대일 때 두 서버 모두 Wodle을 켜면 같은 로그가 Indexer에 두 번 쌓여, 평소엔 1번 서버만 켜고 장애 시 2번 서버를 켜는 failover가 필요했음. 그런데 CloudWatch 기본 평가(60초 × 5회)로는 장애 감지에만 5분 이상 걸림. Manager에서 Cron으로 30초마다 상태 메트릭을 보내고 period를 30초(연속 2회)로 줄여 **감지 5분 → 약 60초**로 단축

### 4) Indexer 단일 장애점**
3대 클러스터는 비용상 어려워 단일 Indexer로 구성. 대신 1시간마다 S3 스냅샷(최근 5개 보관)과 Lambda 자동 복구로 이중 대비

### 5) 모니터링 Pull → Push 전환**
node_exporter Pull 방식은 버퍼가 없어 Prometheus 서버가 내려가 있는 동안의 지표가 유실됨. 지표를 로컬에 버퍼링했다가 보내는 Alloy Push 방식으로 전환. Prometheus 서버는 고정 IP가 필요해 ASG 대신 CloudWatch 알람(Reboot, Recover)과 Lambda 복구로 가용성 확보

### 6) Lambda 복구 시 EBS 충돌과 KMS 권한**
데이터 EBS가 붙은 채로 골든 AMI를 만들어 복구 시 빈 볼륨이 같은 자리에 생겨 충돌 → 데이터 EBS를 뗀 상태로 AMI 재생성. 볼륨이 KMS로 암호화되어 있어 Lambda 역할에 KMS 권한 5종(`kms:Encrypt/Decrypt/ReEncrypt*/GenerateDataKey*/CreateGrant`) 추가

## 로그 소스별 수집 구조

11개 소스마다 필요한 실시간성과 AWS 서비스별 제약이 달라 소스별로 수집 경로를 다르게 설계

| 소스 | 수집 경로 | 비고 |
|---|---|---|
| 온프레미스 (auth.log, DB/EMR/Vault 감사, FIM) | Agent → Manager | Cron으로 S3 원본 백업 (KST 02:05) |
| ECS (FastAPI 감사) | Agent → Manager | Vector로 S3 별도 보존 |
| CloudTrail | S3 → Wodle / Metric Filter → Alarm → Slack | 원본은 S3 보존 |
| GuardDuty | S3 → Wodle (대시보드) / EventBridge → Slack (실시간) | 위험도 7 이상만 Slack |
| VPC Flow Logs | REJECT만 S3 → Wodle | ACCEPT는 노이즈로 제외, 동일 IP 1분 내 50회 이상 REJECT는 포트스캔으로 Slack 알림 |
| WAF | S3 → Wodle | Firehose 경유로 순수 JSON 저장 |
| VPN | CloudWatch → Wodle | 터널 DOWN은 CloudWatch 알람으로 실시간 알림 |
| RDS (pgaudit) | CloudWatch Logs → Firehose → S3 → Wodle | 정상 트래픽 먼저 억제 후 이상 행위만 탐지 |
| ALB | 전용 SSE-S3 버킷 → Wodle | KMS CMK 버킷은 ALB 서비스 계정 권한 문제로 저장 불가 |
| Cloud SQL (GCP DR) | 수집 스크립트 → HAProxy GCE의 Agent → Manager | Wazuh에 GCP Cloud Logging 직접 수집 모듈이 없어 우회 |
| 모니터링 서버 (Grafana, Keycloak) | Agent → Manager | |

## 레포지토리 구조

```
hybrid-hospital-system/
├── .github/workflows/      # GitHub Actions (ECR 푸시, DR 앱 배포, tfstate 백업 등)
├── terraform/
│   ├── aws/
│   │   ├── wazuh/          # [담당] Wazuh 관제 서버, Ansible 배포, 탐지 룰, 복구 Lambda, 일일 보고서
│   │   ├── wazuh-indexer/  # [담당] Wazuh Indexer, 데이터 EBS, 복구 Lambda
│   │   ├── monitoring/     # [담당] Prometheus, Grafana 모니터링 서버와 복구 Lambda
│   │   ├── security/       # CloudTrail 알람, VPC Flow Log 등 보안 로그 설정
│   │   ├── vpc, alb, ecs, rds, waf, vpn, kms, s3 ...
│   │   └── bedrock/        # 비용 분석 Lambda
│   ├── gcp/                # GCP DR (Cloud SQL, VPN, Proxy 등)
│   └── cloudflare/         # DNS
├── onprem-iac/             # 온프레미스 서버 구축 스크립트
├── packer/                 # 이미지 빌드
├── docker/                 # API, Nginx 컨테이너
├── app/                    # 병원 웹 서비스 (환자, 의료진, DR 앱)
├── images/                 # README 이미지
└── README.MD
```
