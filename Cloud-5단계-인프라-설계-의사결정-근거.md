# v3 인프라 설계 의사결정 근거

> 기준일: 2026-11-02
>
> 구성, 정책: [v3 인프라 설계](Cloud-5단계-인프라-설계), 서비스, 조직 상황: [설계 배경](Cloud-5단계-인프라-설계-전-배경)

- 배경의 AWS, GCP 공통 운영 방향을 기준으로, 이 문서는 현재 설계 범위인 AWS EKS의 의사결정을 정리했습니다.
- 클라우드별 관리형 서비스의 종속성과 이전, 복구 시 필요한 연동 설정 변경은 감수하기로 했습니다.

## 목차

- [1. 설계 방향과 요구사항](#1-설계-방향과-요구사항)
  - [1.1 Kubernetes 도입](#11-kubernetes-도입)
- [2. 전체 인프라 아키텍처](#2-전체-인프라-아키텍처)
  - [2.1 AWS 배치 범위](#21-aws-배치-범위)
  - [2.2 기존 인프라 유지, 변경](#22-기존-인프라-유지-변경)
  - [2.3 Kubernetes 전환 범위](#23-kubernetes-전환-범위)
  - [2.4 VPC와 Pod 네트워크](#24-vpc와-pod-네트워크)
    - [NetworkPolicy와 Pod별 보안그룹](#networkpolicy와-pod별-보안그룹)
    - [Service Mesh 미도입](#service-mesh-미도입)
  - [2.5 데이터 배치](#25-데이터-배치)
    - [MySQL 배치 비교](#mysql-배치-비교)
    - [PostgreSQL 배치 근거](#postgresql-배치-근거)
    - [Redis 배치 근거](#redis-배치-근거)
- [3. EKS 클러스터와 Worker Node](#3-eks-클러스터와-worker-node)
  - [3.1 플랫폼과 클러스터 범위](#31-플랫폼과-클러스터-범위)
    - [AWS: EKS 선택](#aws-eks-선택)
  - [3.2 Worker Node 운영 구조](#32-worker-node-운영-구조)
    - [Karpenter 실행 기반](#karpenter-실행-기반)
  - [3.3 애플리케이션용 NodePool](#33-애플리케이션용-nodepool)
- [4. Namespace와 워크로드](#4-namespace와-워크로드)
  - [4.1 Namespace 구성](#41-namespace-구성)
  - [4.2 애플리케이션 배포 단위](#42-애플리케이션-배포-단위)
  - [4.3 Pod 구성](#43-pod-구성)
    - [Probe 기본 정책](#probe-기본-정책)
  - [4.4 Service와 외부 라우팅](#44-service와-외부-라우팅)
  - [4.5 Kafka 연동](#45-kafka-연동)
    - [현재 구조와 외부 MQ의 필요성](#현재-구조와-외부-mq의-필요성)
    - [대안 비교와 선택 이유](#대안-비교와-선택-이유)
    - [Kafka 운영 방식](#kafka-운영-방식)
    - [Kafka 접속 보안](#kafka-접속-보안)
    - [감수할 부담과 남은 검증](#감수할-부담과-남은-검증)
- [5. 자원, 배치, 확장 정책](#5-자원-배치-확장-정책)
  - [5.1 Pod requests, limits](#51-pod-requests-limits)
  - [5.2 시스템용, 앱 Node 배치](#52-시스템용-앱-node-배치)
  - [5.3 FE, BE HPA와 Replica](#53-fe-be-hpa와-replica)
    - [초기 최소, 최대 Replica](#초기-최소-최대-replica)
  - [5.4 Karpenter Node 확장, 정리](#54-karpenter-node-확장-정리)
  - [5.5 Redis 운영](#55-redis-운영)
- [6. 인프라 구축과 CI/CD](#6-인프라-구축과-cicd)
  - [6.1 IaC: AWS CloudFormation](#61-iac-aws-cloudformation)
  - [6.2 CI와 이미지 공급](#62-ci와-이미지-공급)
    - [이미지 Registry: GHCR 유지](#이미지-registry-ghcr-유지)
  - [6.3 CD: Helm, Argo CD와 Blue/Green](#63-cd-helm-argo-cd와-bluegreen)
    - [FE, BE, AI API Blue/Green 배포](#fe-be-ai-api-bluegreen-배포)
- [7. 운영 권한과 Secret](#7-운영-권한과-secret)
  - [7.1 환경, 트랙별 접근 권한](#71-환경-트랙별-접근-권한)
  - [7.2 Secret 공급: Sealed Secrets](#72-secret-공급-sealed-secrets)
  - [7.3 Secret 저장 암호화](#73-secret-저장-암호화)
- [8. 관측: Prometheus, Loki, Grafana](#8-관측-prometheus-loki-grafana)
- [9. 장애 대응](#9-장애-대응)
- [10. 비용과 운영 복잡성](#10-비용과-운영-복잡성)
- [11. 검증 계획](#11-검증-계획)

---

## 1. 설계 방향과 요구사항

### 1.1 Kubernetes 도입

**결정 요약**: AWS, GCP에서 애플리케이션 배포 정의와 운영 절차를 재사용하기 위해 Kubernetes를 공통 플랫폼으로 선택하고, AWS에서는 ECS를 EKS로 전환하기로 했습니다.

**이유**

- **배포 정의, 운영 절차 재사용** — AWS에서 ECS를 유지하고 GCP에 별도 운영 플랫폼을 두면 배포 정의와 운영 절차를 각각 관리해야 하므로, Kubernetes와 Helm, GitOps를 공통 기준으로 사용하기로 했습니다.
- **관리형 서비스 활용** — AWS 서비스의 종속성을 모두 제거하기보다 서비스별 연동 변경을 감수하고 공통 운영 기준을 확보하기로 했습니다.

**근거**

- **기존 대안과 비교** — 독립 배포, 자원 제한, 자동 확장은 ECS에서도 구성할 수 있는 것으로 검토했습니다. AWS만 운영한다면 ECS 유지가 가능한 선택이지만, 배경에서 정한 두 클라우드의 공통 운영을 선택 기준으로 삼았습니다.
- **도구의 역할 구분** — 공통 배포, 권한, 운영 기준은 Kubernetes, Helm, Argo CD로 관리하고, Karpenter와 AWS 네트워크, 스토리지 연동은 AWS 환경에 맞춘 구성으로 구분했습니다.

**트레이드오프**

- **전환, 유지관리 부담** — 기존 배포 정의를 Kubernetes 자원으로 옮기고 클러스터, Controller, 구성요소의 호환성을 관리하는 부담을 감수했습니다.
- **효과 검증** — 배포 정의, 운영 절차의 재사용과 장애 대응 효과는 구축 후 검증하기로 했습니다.

---

## 2. 전체 인프라 아키텍처

### 2.1 AWS 배치 범위

**결정 요약**: AWS 서울 리전을 사용하고 앱, 시스템 Node와 MySQL Primary는 단일 AZ에 배치하기로 했습니다.

**이유**

- **기존 운영 기반 활용** — 국내 사용자 접근과 기존 AWS 인프라의 위치를 고려해 서울 리전을 선택했습니다.

**트레이드오프**

- **AZ 장애 수용** — 해당 AZ에 장애가 발생하면 앱, DB가 중단될 수 있는 위험을 감수했습니다.

### 2.2 기존 인프라 유지, 변경

**결정 요약**: 기존 VPC, Subnet, MySQL 데이터, Node 사양, OS와 운영 경험을 활용하기로 했습니다.

**이유**

- **전환 범위 제한** — Kubernetes 전환과 직접 관련된 변경에 집중하고 기존 인프라를 활용하기로 했습니다.

**트레이드오프**

- **기존 제약 유지** — 재사용하는 자원의 주소 용량과 자원 여유가 EKS 운영에 충분한지는 별도로 확인하기로 했습니다.

### 2.3 Kubernetes 전환 범위

**결정 요약**: 실행 환경, AMI, 클러스터 등록, 권한, 확장 연동은 EKS에 맞춰 변경하기로 했습니다.

**이유**

- **실행 환경 변경 반영** — OS를 유지하더라도 ECS용 AMI와 등록, 배포 설정은 EKS용으로 변경하기로 했습니다.

**트레이드오프**

- **기존 자원 인계 검증** — 기존 ALB를 Controller 관리 대상으로 인계할 수 있는지는 전환 절차와 함께 검증하기로 했습니다.

### 2.4 VPC와 Pod 네트워크

**결정 요약**: 기존 prod VPC `10.20.0.0/16`, Subnet, NAT Gateway를 재사용하고 Amazon VPC CNI를 사용하기로 했습니다.

**이유**

- **기존 네트워크 활용** — VPC, Subnet, NAT Gateway를 재사용하여 네트워크 전환 범위를 줄이기로 했습니다.
- **외부 통신 유지** — Private Node의 GHCR 이미지 다운로드와 RunPod 등 외부 서비스 호출은 기존 NAT Gateway를 경유하도록 정했습니다.
- **초기 운영 부담 축소** — AWS 기본 연동을 활용하고 별도 CNI의 설치, 운영 범위를 추가하지 않기로 했습니다.

**근거**

- **EKS 생성 요건** — 앱, DB의 배치 AZ 수와 별개로 클러스터 생성 시 서로 다른 2개 AZ의 Subnet이 필요하여 유지하기로 했습니다.
- **ALB 구성 요건** — Internal ALB에도 서로 다른 2개 AZ의 Subnet이 필요하므로, DB의 AWS Multi-AZ 대기 구성 여부와 별개로 해당 Subnet을 유지하기로 했습니다.

**트레이드오프**

- **Pod IP 용량 검증** — 확장, 배포 중 필요한 Pod IP 수요와 Subnet의 주소 여유를 함께 검증하기로 했습니다.

**출처**

- [EKS VPC, Subnet 요구사항](https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html)
- [ALB Subnet 요구사항](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer)

#### NetworkPolicy와 Pod별 보안그룹

**결정 요약**: 환경 간 Pod 통신은 NetworkPolicy로 제한하고, Security Groups for Pods를 도입해 환경, 서비스별 SG를 연결하기로 했습니다. 서비스별 통신 허용표는 설계서 2.4절에서 관리하기로 했습니다.

**이유**

- **공유 Node의 접근 권한 구분** — BE와 AI API가 같은 Node에 배치되더라도, DB SG에서 같은 환경의 BE Pod SG는 MySQL에, AI API Pod SG는 PostgreSQL에만 접근하도록 허용하기로 했습니다.
- **환경 간 접근 제한** — 같은 Namespace 내부에서도 필요한 서비스 연결만 허용하고, 다른 환경의 앱, DB, Kafka 접근은 차단하기로 했습니다. DNS, 상태 점검, 관측과 관리 통신은 운영에 필요한 예외로 구분했습니다.
- **변경 관리 범위 구분** — AWS SG는 CloudFormation으로, Namespace, 서비스 라벨에 연결되는 NetworkPolicy와 SecurityGroupPolicy는 Helm, Argo CD로 관리하기로 했습니다.

**근거**

- **Pod별 SG 연결** — SecurityGroupPolicy의 Pod 선택자로 환경, 서비스별 SG를 지정하는 방식을 검토했습니다. Pod가 이동하거나 Replica가 증가해도 같은 서비스 권한을 적용할 수 있어 NodePool을 서비스별로 나누지 않기로 했습니다.
- **NetworkPolicy 병행** — VPC CNI의 standard 모드로 구성하고 지원 버전에서 Pod별 SG와 NetworkPolicy를 함께 적용하기로 했습니다. VPC 외부 송신은 기본 SNAT 구성에서 Node SG가 적용되므로, RunPod 등 외부 HTTPS 허용은 Pod의 Egress 정책과 함께 관리하기로 했습니다.

**트레이드오프**

- **추가 네트워크 관리** — Pod ENI 활성화, IAM 권한, 지원 인스턴스, branch ENI와 IP 수용량을 관리하고 Pod 생성 지연, SG와 NetworkPolicy 규칙의 불일치를 검증하는 부담을 감수했습니다.
- **AWS 연동 유지** — 표준 NetworkPolicy는 공통 통신 규칙으로 유지하되, Pod별 SG와 DB의 SG 참조 규칙은 다른 환경으로 이전할 때 재구성이 필요함을 수용했습니다.
- **외부 송신 제어 범위** — 외부 TCP 443 허용은 도메인별 접근 제한을 보장하지 않으므로, 특정 외부 도메인만 허용하는 정책과 구분했습니다.

**출처**

- [EKS Pod별 SG 사용 조건](https://docs.aws.amazon.com/eks/latest/userguide/security-groups-for-pods.html)
- [Pod별 SG 적용과 DNS, Probe 연결](https://docs.aws.amazon.com/eks/latest/userguide/sg-pods-example-deployment.html)
- [Pod별 SG의 네트워크 적용 모드](https://docs.aws.amazon.com/eks/latest/best-practices/sgpp.html)
- [VPC CNI NetworkPolicy](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)

#### Service Mesh 미도입

**결정 요약**: 초기 구성에는 Service Mesh를 도입하지 않기로 했습니다.

**이유**

- **현재 통신 제어 요구 충족** — 환경 간 통신 격리와 서비스별 연결 제한은 NetworkPolicy와 보안그룹으로 구성하기로 했습니다.
- **도입 판단 기준** — MSA 여부만으로 Service Mesh 도입을 결정하지 않고, 서비스 간 통신 관계의 복잡성과 인증서, 접근 정책, 요청 제어를 공통으로 관리할 필요성을 기준으로 삼았습니다.
- **추가 기능의 필요성 부족** — 서비스 간 mTLS, 신원 기반 접근 제어, 세밀한 요청 라우팅을 공통 계층에서 관리할 필요가 아직 크지 않아, 프록시와 관리 프로그램의 자원, 버전, 정책을 추가로 운영할 부담을 정당화하기 어렵다고 판단했습니다.

**트레이드오프**

- **통신 기능의 공통 관리 범위 제한** — NetworkPolicy와 보안그룹은 Service Mesh의 mTLS나 HTTP 요청 제어를 대신하지 않으므로, 해당 기능을 공통으로 제공하는 계층은 두지 않기로 했습니다.
- **mTLS와 도입 여부 구분** — mTLS는 Service Mesh 없이도 구성할 수 있으므로, 서비스 수와 별개로 통신 상대 인증과 암호화가 필요한 구간이 생기면 적용 방식을 별도로 검토하기로 했습니다.

**출처**

- [Istio 구성 요소와 운영 구조](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Istio 통신 보안 기능](https://istio.io/latest/docs/concepts/security/)

### 2.5 데이터 배치

#### MySQL 배치 비교

**결정 요약**: MySQL은 환경별로 Kubernetes 외부 EC2에서 운영하고 DB 계정, 데이터를 분리하기로 했습니다.

**이유**

- **기존 운영 경험 활용** — 자체 구축 MySQL의 운영 경험을 활용하고 DB를 Kubernetes 수명주기와 분리하기로 했습니다.
- **환경별 데이터 분리** — dev, stage의 개발, 검증 요청이 prod 업무 데이터에 영향을 주지 않도록 환경별 DB를 유지하기로 했습니다.

**근거**

- **대안 비교** — Kubernetes 내부 운영에는 Operator, PVC, 스토리지 복구 구성이 추가되어 초기 운영 범위가 커진다고 판단했습니다.

**트레이드오프**

- **별도 서버 운영** — DB 서버의 운영, 복구는 Kubernetes 워크로드 관리와 별도로 담당하기로 했습니다.
- **AWS 내부 장애 전환 제외** — prod는 Primary 1대이며 AWS 내부의 별도 Multi-AZ Standby는 두지 않아, 인스턴스, AZ 장애 시 AWS 내부의 자동 DB 장애 전환을 제공하지 않는 것으로 정리했습니다.

#### PostgreSQL 배치 근거

**결정 요약**: AI용 PostgreSQL은 각 환경의 MySQL과 같은 DB용 EC2에서 별도 엔진으로 실행하기로 했습니다.

**이유**

- **DB 서버 운영 통합** — PostgreSQL 전용 EC2를 추가하지 않고 기존 환경별 DB 서버에서 함께 관리하기로 했습니다.
- **기존 데이터 역할 유지** — BE의 MySQL과 AI의 PostgreSQL을 유지하고 엔진별 계정, 데이터 경로와 연결 설정을 구분하기로 했습니다.

**트레이드오프**

- **자원, 장애 영향 공유** — MySQL과 PostgreSQL이 CPU, 메모리, 디스크를 공유하고 같은 EC2 장애에 영향을 받는 부담을 감수했습니다. 두 엔진의 합산 부하를 기준으로 서버 용량을 검증하기로 했습니다.

#### Redis 배치 근거

**결정 요약**: Redis는 dev, stage, prod Namespace에 각각 단일 Replica StatefulSet과 전용 PVC로 배치하고, v2 prod의 AOF 정책을 유지하기로 했습니다.

**이유**

- **Pod 운영 정책과 통합** — Redis의 재시작과 자원 관리를 Kubernetes에서 함께 관리하고, 재생성된 Pod가 같은 PVC의 AOF를 읽도록 구성하기로 했습니다.
- **환경별 상태 분리** — v2의 환경별 Redis 사용 구조를 유지하기로 했습니다.
- **서비스 상태 유지** — Redis는 단순 조회 캐시 외에 Refresh Token과 회전, 폐기 상태, AI 작업 상태를 저장하므로, 매번 빈 상태로 기동해 로그인 갱신과 작업 조회에 영향을 주는 구성을 피하기로 했습니다.

**근거**

- **v2 구성 확인** — prod Redis의 실제 설정에서 `appendonly yes`, `appendfsync everysec`와 호스트 디렉터리의 `/data` 연결을 확인했습니다. v3에서는 이를 PVC와 EBS 연결로 옮기기로 했습니다.
- **저장 데이터 확인** — 보관된 BE `origin/main` 코드에서 RedisRefreshSessionStore의 로그인 세션, 토큰 회전과 폐기 상태 저장, AnalysisJobStore의 분석 작업 저장과 AnalysisPendingNotificationStore의 알림 재확인 대상 저장을 확인했습니다. 유효기간이 있는 데이터도 그 기간 안의 재시작에서는 유지할 필요가 있다고 판단했습니다.
- **데이터 역할 구분** — DB의 업무 데이터, Kafka의 작업 이벤트와 Redis의 서비스 상태는 구분했습니다. Kafka 도입만으로 Redis의 인증 상태나 작업 조회 상태가 자동 복원되지는 않는 것으로 정리했습니다.
- **단일 구성의 범위** — 단일 Pod는 전체 환경이 공유하는 1개가 아닌 환경별 1개로 정했습니다.
- **동적 볼륨 공급** — StatefulSet의 volumeClaimTemplates로 환경별 PVC를 요청하고, EBS CSI Driver가 gp3 EBS와 PV를 공급하도록 정했습니다. WaitForFirstConsumer로 Pod 배치 AZ와 디스크 AZ를 맞추고, 초기 용량은 환경별 10Gi로 시작해 사용량에 따라 확장하기로 했습니다.
- **저장소 보존** — StatefulSet의 PVC 보존 정책과 PV 반환 정책을 Retain으로 지정하여 재배포, Pod 재생성과 볼륨 삭제의 수명을 구분하기로 했습니다. 공급한 EBS를 CloudFormation에서 중복 관리하지 않기로 했습니다.

**트레이드오프**

- **저장소 관리 부담** — EBS CSI, PVC, 같은 AZ의 볼륨 재연결과 AOF 파일 용량을 관리하는 부담을 감수했습니다.
- **보존 자원 정리** — Retain 정책으로 남은 PV와 EBS는 자동으로 삭제되지 않아 비용이 계속 발생하므로, 환경 폐기 시 Cloud 팀이 수동 정리하는 부담을 감수했습니다.
- **복구 보장 범위** — AOF는 단일 Redis의 복원 수단이며 고가용성과 완전한 무손실을 보장하지 않습니다. everysec 동기화의 장애 직전 쓰기 유실 가능성과 볼륨 손실, 복원 중 서비스 중단은 남는 것으로 정리했습니다. Redis Pub/Sub 메시지는 AOF의 재전송 대상이 아닌 것으로 구분했습니다.

**출처**

- [Redis AOF와 동기화 정책](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis Pub/Sub의 전달 보장 범위](https://redis.io/docs/latest/develop/pubsub/)
- [BE Refresh Token 저장 코드](https://github.com/100-hours-a-week/KTB4-5th-BE/blob/a7e46c05acde4973eebd9ed687b7e2324a579380/src/main/java/com/dameokja/backend/auth/infrastructure/RedisRefreshSessionStore.java)
- [BE AI 작업 저장 코드](https://github.com/100-hours-a-week/KTB4-5th-BE/blob/a7e46c05acde4973eebd9ed687b7e2324a579380/src/main/java/com/dameokja/backend/analysis/infrastructure/AnalysisJobStore.java)
- [BE AI 알림 재확인 대상 저장 코드](https://github.com/100-hours-a-week/KTB4-5th-BE/blob/a7e46c05acde4973eebd9ed687b7e2324a579380/src/main/java/com/dameokja/backend/analysis/infrastructure/AnalysisPendingNotificationStore.java)
- [EKS의 EBS CSI 기반 영속 볼륨](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- [PVC의 동적 볼륨 공급](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)
- [StorageClass의 바인딩, 반환과 확장 정책](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [StatefulSet의 볼륨 요청과 PVC 보존](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

---

## 3. EKS 클러스터와 Worker Node

### 3.1 플랫폼과 클러스터 범위

**결정 요약**: AWS 서울에 EKS 클러스터 1개를 두기로 했습니다.

**이유**

- **관리 대상 제한** — 환경별 클러스터를 따로 운영하는 대신 하나의 클러스터에서 환경별 Namespace를 관리하기로 했습니다.

**출처**

- [설계 문서](Cloud-5단계-인프라-설계#31-플랫폼과-클러스터-범위)

#### AWS: EKS 선택

**결정 요약**: Control Plane은 kubeadm으로 직접 구축하지 않고 EKS에 맡기기로 했습니다.

**이유**

- **Cloud 팀의 운영 범위 조절** — 전환 일정 안에서 Node, 워크로드, 배포 운영에 집중하기로 했습니다.

**근거**

- **kubeadm과 비교** — 직접 구축 시 Control Plane, etcd의 구축, 업그레이드, 백업, 장애 복구까지 담당해야 하는 점을 비교했습니다.

**트레이드오프**

- **서비스 의존성 수용** — Control Plane 운영을 EKS에 맡기는 대신 해당 관리형 서비스에 대한 의존성을 감수했습니다.

### 3.2 Worker Node 운영 구조

**결정 요약**: 앱 Node는 Karpenter로 공급하고 EKS Auto Mode 대신 Karpenter를 직접 운영하기로 했습니다.

**이유**

- **Node 공급 정책 구성** — ASG, Cluster Autoscaler 방식과 비교해 Pod의 자원, 배치 조건에 맞춰 Node를 공급하는 구성을 선택했습니다.
- **구축, 운영 학습** — Node 공급, 교체와 AMI, 구성요소 업데이트, 장애 분석을 직접 경험하는 범위를 확보하기로 했습니다.
- **추가 관리 요금 절감** — Auto Mode의 추가 관리 요금을 줄이기로 했습니다.

**트레이드오프**

- **직접 운영 비용** — Controller의 실행 자원과 유지관리, 장애 대응에 필요한 인력 비용은 부담하기로 했습니다.

#### Karpenter 실행 기반

**결정 요약**: Karpenter, Argo CD, Sealed Secrets Controller, Strimzi Cluster Operator는 시스템용 Self-managed EC2 한 대에서 실행하고, ASG 없이 상시 운영하기로 했습니다.

**이유**

- **실행 기반 확보** — Karpenter Controller가 자신이 앞으로 생성할 앱 Node에 의존하지 않도록 시스템용 Node를 별도로 두기로 했습니다.
- **초기 구성 단순화** — 시스템용 EC2 한 대를 유지하는 현재 범위에서는 ASG의 대수 유지, 교체 자동화를 추가하지 않기로 했습니다.
- **관리 범위 구분** — 시스템용 EC2는 Cloud 팀이 직접 운영하고 앱 Node는 Karpenter가 ASG 없이 공급하도록 정했습니다.
- **운영 절차 통제** — Self-managed Node의 초기화, 업데이트, 교체 절차를 직접 구성하기로 했습니다.

**트레이드오프**

- **Node 유지관리 책임** — AMI, 보안 패치, 클러스터 등록, Node 장애 복구는 직접 관리하기로 했습니다.
- **수동 복구와 단일 장애점** — 시스템용 EC2 장애 시 Cloud 팀이 복구, 교체와 클러스터 재등록을 수행하기로 했습니다. 복구 전에는 신규 앱 Node 공급, GitOps 배포, SealedSecret 공급과 Strimzi의 Kafka 구성 조정이 중단되는 부담을 감수했습니다. 기존 앱 Pod와 Secret이 함께 삭제되는 것은 아닌 것으로 구분했습니다.
- **클라우드 연동 유지** — EC2, IAM과 Node 초기화 설정은 다른 환경으로 이전할 때 변경할 대상으로 남겼습니다.

**출처**

- [Karpenter 운영 지침](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)
- [Self-managed Node](https://docs.aws.amazon.com/eks/latest/userguide/worker.html)
- [Auto Mode 요금](https://aws.amazon.com/eks/pricing/)

### 3.3 애플리케이션용 NodePool

**결정 요약**: 각 환경의 FE, 통합 BE, AI API, Redis는 하나의 앱 NodePool을 공유하고, 계산상 최대 12대와 Node 교체 여유 1대를 반영하여 자원 검토안의 앱 Node 상한을 13대로 제안했습니다.

**이유**

- **초기 운영 대상 축소** — 워크로드별 NodePool을 별도로 관리하는 대신 공통 앱 NodePool을 사용하기로 했습니다.
- **GPU 실행 분리** — EKS에는 AI API 서버를 배치하고 GPU 모델 실행은 외부 RunPod에 맡기기로 했습니다.

**근거**

- **상한의 범위** — 앱 상한 13대와 시스템용 Node 1대를 구분했습니다. 앱 13대는 상시 유지 대수가 아닌 공급 상한으로 계산했습니다.
- **배포 용량 포함** — dev의 FE, BE는 각각 1개로 고정하고 stage, prod는 같은 2~4개 범위로 확장하는 검토안을 사용했습니다. FE, BE, AI API의 모든 환경 Blue/Green, 단일 Redis들과 dev Kafka를 합산한 CPU requests 17.25 vCPU, 메모리 limits 69Gi를 앱 상한 13대의 계산 예산 19.5 vCPU, 91Gi와 대조했습니다. stage, prod Kafka의 다중 구성 자원은 별도 확정 후 추가 산정하기로 했습니다.

**트레이드오프**

- **자원 경합 수용** — 같은 NodePool을 사용하는 워크로드의 합산 자원과 배치 가능 용량을 함께 검증하기로 했습니다.

---

## 4. Namespace와 워크로드

### 4.1 Namespace 구성

**결정 요약**: dev, stage, prod로 애플리케이션 환경을 구분하고 관리 도구는 `tool` Namespace에 통합하기로 했습니다.

**이유**

- **클러스터 관리 대상 축소** — 환경별 클러스터를 추가하지 않고 Namespace로 운영 단위를 구분하기로 했습니다.
- **공통 관리 도구 통합** — Karpenter, Argo CD, Sealed Secrets Controller, Strimzi Cluster Operator를 tool에서 관리하고 도구별 자원, ServiceAccount는 구분하기로 했습니다.

**트레이드오프**

- **공통 장애 영향** — 각 환경이 같은 클러스터의 장애, 변경 영향을 공유하는 부담을 감수했습니다.

### 4.2 애플리케이션 배포 단위

**결정 요약**: 환경별 FE, BE, AI API는 별도 Deployment로 배포하고 API, 정기 Batch, 알림 Consumer, AI 결과 Consumer는 같은 BE 프로세스에 유지하기로 했습니다. AI 작업 Consumer는 AI API Pod에서 실행하기로 했습니다.

**이유**

- **BE 전환 범위 제한** — API, Consumer, Batch를 별도 서버로 분리하지 않고 기존 BE 실행 단위를 유지하기로 했습니다.
- **AI 역할 구분** — AI API는 Kafka 작업 소비와 결과 발행을, RunPod는 모델 서빙을 담당하도록 정했습니다.
- **환경별 작업 상태 분리** — dev, stage 요청이 prod AI API의 작업 상태에 섞이지 않도록 환경별 AI API 서버, 내부 Service, 호출 설정을 구분하기로 했습니다.

**트레이드오프**

- **BE 실행 단위의 결합** — API, Consumer, Batch가 자원, 배포, 확장을 공유하는 부담을 감수했습니다.

### 4.3 Pod 구성

**결정 요약**: FE, BE, AI API를 별도 Pod로 실행하고 앱 Pod에 nginx, 로그 수집 Sidecar를 추가하지 않기로 했습니다. AI API는 Kafka 연동과 작업 복구 방식을 갖춘 뒤 HPA를 적용하기로 했습니다.

**이유**

- **공통 기능의 중복 축소** — 외부 라우팅은 ALB가 담당하고 로그는 Node별 Alloy로 수집하기로 했습니다.
- **AI 운영 방식 통일** — 별도 EC2 배포 체계를 추가하는 대신 기존 Helm, Argo CD, 관측 구성과 Karpenter의 Node 공급을 활용하기로 했습니다.
- **작업 상태 의존성 완화** — AI 요청과 결과를 Kafka로 교환하고, FastAPI 내부 큐의 미완료 작업을 Pod 종료 후 재처리할 수 있도록 구성한 뒤 수평 확장하기로 했습니다. 내부 큐 제거는 필수 조건으로 두지 않았습니다.

**트레이드오프**

- **공통 구성의 영향 공유** — 라우팅, 수집 기능을 앱별로 두는 대신 공통 로드밸런서와 Node 수집기에 의존하기로 했습니다.
- **AI 작업 복구 구현** — Kafka 도입만으로 기존 인메모리 작업이 복구되지는 않으므로 결과 발행, 커밋, 재처리, 중복 방지와 종료 처리를 애플리케이션에서 함께 구현하는 부담을 감수했습니다.

**출처**

- [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [HPA](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kafka Consumer의 오프셋, Consumer Group](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

#### Probe 기본 정책

**결정 요약**: FE, BE, AI API, Redis에 Startup, Readiness, Liveness를 구분한 초안을 구성했습니다. 기동 예산은 FE 2분, BE 5분, AI API 3분, Redis 10분으로 두고 stage, prod에 같은 정책을 적용하기로 했습니다.

**이유**

- **느린 기동 보호** — JVM 초기화와 Redis AOF 복원 도중 Liveness가 컨테이너를 반복 재시작하지 않도록 Startup이 성공하기 전까지 Readiness, Liveness를 실행하지 않도록 했습니다. Redis는 AOF 로딩을 고려해 10분의 초기 예산을 두었습니다.
- **일시 장애와 컨테이너 장애 구분** — DB, Kafka, 외부 모델 서버 장애는 BE, AI API의 Liveness 실패로 연결하지 않기로 했습니다. 운영 중에는 10초 간격으로 6회 연속 실패했을 때 컨테이너를 재시작하는 초안으로 일시 지연의 영향을 줄였습니다.
- **요청 수신 제어** — Readiness는 5초 간격으로 검사하고 3회 연속 실패하면 Service의 요청 전달 대상에서 제외하도록 정했습니다. Kafka Consumer의 작업 수신은 별도 애플리케이션 제어 대상으로 구분했습니다.

**근거**

| 대상 | 확인 내용과 적용 판단 |
|---|---|
| FE | 현재 로컬 소스에서 전용 헬스 경로를 확인하지 못하여 3000 포트의 TCP 연결을 확인하는 초안으로 정했습니다. |
| BE | Actuator 의존성과 health 경로의 접근 허용을 확인했습니다. 전체 health 대신 Readiness, Liveness 전용 그룹을 주 서비스 포트에서 사용하기로 했습니다. |
| AI API | 기존 `/health/live`, `/health/ready`를 확인했습니다. ready 경로의 내부 API 키 인증은 Secret 환경변수를 사용하는 exec 검사로 연결하고 모델 준비 실패가 컨테이너 재시작으로 이어지지 않도록 했습니다. |
| Redis | TCP 접속만으로 기동 완료를 판단하지 않고 인증 후 `PING`의 `PONG` 응답을 확인하도록 정했습니다. |

**트레이드오프**

- **기동 실패 판정 지연** — 기동 예산을 늘리면 실제 기동 실패를 판정하는 시간도 길어지는 부담을 감수했습니다. 초안 값은 실제 기동, 복구 시간으로 조정하기로 했습니다.
- **FE 검사 범위 제한** — TCP 검사는 포트 접근을 확인하지만 화면 렌더링이나 애플리케이션 내부의 모든 비정상 상태를 검증하지 못하는 한계를 명시했습니다.
- **검사 연결 검증** — BE Probe 그룹 활성화, AI 내부 API 키 인증과 검사 시간, Redis 인증, 응답 판정을 구축 시 확인하기로 했습니다.

**출처**

- [Kubernetes Probe 설정과 느린 기동 보호](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Spring Boot Kubernetes Probe와 외부 의존성](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes)
- [Redis PING](https://redis.io/docs/latest/commands/ping/)

### 4.4 Service와 외부 라우팅

**결정 요약**: Gateway API, AWS Load Balancer Controller를 사용하고 세 환경이 CloudFront 1개와 Internal ALB 1개를 공유하기로 했습니다.

**이유**

- **팀별 관리 범위 구분** — Cloud 팀은 Gateway를, FE, BE 팀은 각자의 HTTPRoute를 관리하도록 정했습니다.
- **프록시 운영 부담 축소** — Envoy Gateway, NGINX Gateway Fabric 방식과 비교해 현재 라우팅, 분산 요구는 ALB로 충족하기로 했습니다.
- **공용 진입점 관리** — 공통 VPC, EKS에서 진입점 분리만으로 보안 격리가 완성되지 않는다고 판단하여 자원 수와 관리 부담을 줄이는 공유 구성을 선택했습니다.
- **인증서 관리 범위 제한** — 사용자 HTTPS는 CloudFront에서 종료하고 Internal ALB는 VPC Origin으로 연결하기로 했습니다.
- **반복 이미지 조회 완화** — 요리 추천 이미지는 CloudFront에서 S3 오리진을 캐싱하기로 했습니다.

**근거**

- **권한, 라우팅 경계** — `tool` Namespace의 공용 Gateway에 환경별 HTTPRoute를 연결하고 도메인, 권한, Secret, 데이터 접근 기준으로 환경을 구분하기로 했습니다.
- **내부 통신 기준** — 비공개 경로와 보안 그룹을 신뢰 경계로 삼아 CloudFront 이후 앱 구간은 HTTP로 연결하고 ALB 인증서는 생략하기로 했습니다.
- **캐시 구분** — S3는 OAC로 접근하고 API는 캐시하지 않으며 ALB 오리진의 FE 응답을 캐시할 때는 `Host`로 환경별 캐시를 구분하기로 했습니다.

**트레이드오프**

- **사용량에 따른 비용** — ALB 기본 요금, LCU 요금과 CloudFront 요청, 전송 비용을 감수했습니다.
- **공통 변경 영향** — 공용 설정의 실수나 변경이 prod를 포함한 모든 환경에 영향을 줄 수 있는 부담을 감수했습니다.
- **클라우드별 연동 설정** — GatewayClass, IAM, 전용 설정은 클라우드별로 달라지는 점을 감수했습니다.
- **운영 정책 관리** — 인증서, 캐시, 오리진 정책을 별도로 관리하기로 했습니다.

**출처**

- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Controller의 Gateway API, ALB 구성](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/l7gateway/)
- [Helm 설치, IAM](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html)
- [ALB 요금](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [CloudFront 인증서 리전](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)
- [VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)
- [오리진 연결 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html#DownloadDistValuesOriginProtocolPolicy)
- [S3 OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [캐시, 오리진 요청 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)

### 4.5 Kafka 연동

**결정 요약**: 작업 보관, 분배를 외부 MQ로 분리하기 위해 Kafka를 도입했습니다. 알림과 AI 결과 Consumer는 BE 내부에 유지하고, AI 작업 Consumer는 AI API에서 실행하기로 했습니다.

Kafka는 MSK 대신 Strimzi로 직접 운영하기로 했습니다. dev는 Broker, Controller 겸용 Pod 1개로 먼저 구축하고, stage, prod는 장애 대응이 가능한 다중 구성으로 설계하기로 했습니다. 환경별 Kafka 클러스터, bootstrap 주소, Topic, Consumer Group과 저장 데이터를 분리하기로 했습니다.

#### 현재 구조와 외부 MQ의 필요성

**이유**

- **업무 DB의 역할 분리** — API 업무 데이터와 발송 대기 작업을 같은 DB에서 관리하는 부담을 줄이기로 했습니다.
- **참여와 알림 실패 분리** — 공유 참여를 먼저 확정하고 BE 내부 Consumer가 이벤트를 받아 알림을 생성하도록 정했습니다.
- **외부 처리량 제어** — 알림, AI 작업은 외부 서비스 처리 한도에 맞춰 실행하기로 했습니다.
- **AI 요청, 결과 분리** — 이미지 분석, 추천의 요청과 완료 토픽을 구분해 BE와 AI API가 비동기로 작업을 교환하도록 정했습니다.
- **Kubernetes 운영 통합** — Kafka 설정을 Strimzi의 선언형 리소스로 관리하고, Pod 재생성과 영속 볼륨 연결을 기존 EKS 운영 체계에 통합하기로 했습니다.
- **dev 우선 구축** — 개발 연동에는 Broker, Controller 겸용 Pod 1개를 사용하고, stage, prod의 장애 대응 설계는 dev 구축의 선행 조건으로 두지 않기로 했습니다.
- **환경별 작업 구분** — 접속 주소, cluster ID, 저장 데이터와 Topic, Consumer Group을 환경별로 구분하고, 같은 환경의 BE, AI API Pod만 클라이언트 접속을 허용하기로 했습니다. 공유 Node, AZ와 네트워크의 공통 장애 가능성은 남는 것으로 정리했습니다.

#### 대안 비교와 선택 이유

**근거**

- **순차 처리와 분담** — 냉장고 ID 기반 Partition과 Consumer Group으로 같은 냉장고의 작업 순서와 서버 간 분담, 재배정을 구성하기로 했습니다.
- **선택 기준** — 현재의 작업 전달, 분담 요구와 Kafka Streams의 집계, 이벤트 결합 활용 가능성을 함께 고려했습니다.
- **순서 보장의 범위** — Partition 내 순서와 별개로 Producer 발행, 재시도까지 포함한 업무 순서는 애플리케이션에서 보장하기로 했습니다.
- **AI 소비 병렬성** — 로컬의 파티션 1개는 기능 검증 기준으로 두고, 운영에서는 AI Pod 증가가 소비 병렬성으로 이어지도록 파티션 수, 소비 동시성, RunPod 처리 한도를 함께 검토하기로 했습니다.

| 대안 | 판단 |
|---|---|
| DB 큐 유지 | 기존 구성을 활용하지만 업무 데이터와 대기 작업 관리가 같은 DB에 남아 채택하지 않았습니다. |
| RabbitMQ Super Streams, Single Active Consumer | 순차 처리와 작업 분담을 충족할 수 있는 대안으로 검토했습니다. |
| Kafka | 냉장고 ID 기반 Partition, Consumer Group과 Streams 집계, 이벤트 결합 활용 가능성을 고려해 선택했습니다. |

#### Kafka 운영 방식

Kafka 기반 운영은 직접 담당하되, 클러스터와 토픽 설정은 Strimzi, Helm, Argo CD로 관리하기로 했습니다. dev는 기존 앱 NodePool을 사용하고 Strimzi Cluster Operator는 시스템용 Node의 `tool` Namespace에 배치하기로 했습니다.

| 대안 | 판단 |
|---|---|
| EC2, Docker Compose | 단일 서버의 설정과 디스크를 직접 관리하기 쉽지만, Kubernetes 밖의 Kafka 배포와 복구 절차를 별도로 유지해야 하므로 채택하지 않았습니다. |
| EKS Pod, Strimzi | Kafka 클러스터, 토픽과 저장소를 선언형 리소스로 관리하고 기존 GitOps 운영에 통합하기 위해 선택했습니다. |
| Amazon MSK | 기반 운영 부담은 줄지만 다중 Broker의 상시 비용과 관리형 서비스 요금이 발생합니다. Kafka 4.2 계열의 지원 구성과 비용을 확인한 뒤 현재 예산에서는 채택하지 않았습니다. |

#### dev 초기 자원과 보관 정책

**결정 요약**: dev Kafka는 CPU limit 2, 메모리 2Gi, gp3 PVC 10Gi와 업무 메시지 보관 기간 30일로 시작하기로 했습니다. CPU request는 500m, 메모리 request는 2Gi로 구성하기로 했습니다.

**이유**

- **초기 규모의 참고값** — MSK에서 소형 개발용으로 제공하는 `t3.small`의 2 vCPU, 메모리 2GiB를 참고하여 dev Pod의 자원 상한을 정했습니다. dev의 사용량을 확인하여 조정하기로 했습니다.
- **Node 배치 가능성 확보** — 기존 2 vCPU Node의 앱 CPU 계산 예산이 1.5 vCPU이므로, CPU 2개를 전부 request로 예약하는 대신 500m으로 시작하고 limit은 2로 구성하기로 했습니다. 별도 `t3.small` EC2를 생성하는 선택과 구분했습니다.
- **저장과 재확인 기간 확보** — 초기 PVC는 10Gi로 시작하고 업무 토픽의 `retention.ms`를 2592000000으로 설정하여 30일 보관 정책을 적용하기로 했습니다. PVC는 Pod 재생성 후 재사용하고, 삭제 시 자동 폐기하지 않기로 했습니다.

**트레이드오프**

- **메모리 사용 범위** — JVM Heap 외의 메모리와 캐시도 Pod의 2Gi 안에서 사용하므로 기동과 소비 중 메모리 사용량을 확인하기로 했습니다.
- **저장 용량 제한** — 10Gi는 업무 메시지와 내부 메타데이터가 함께 사용하는 용량이며 30일치 수용량을 보장하지 않습니다. 디스크 사용량에 따라 용량을 확장하기로 했습니다.
- **관리 도구의 별도 예산** — Kafka Pod의 자원값에 Strimzi Operator 등 관리 Pod는 포함하지 않고 시스템용 Node에서 별도로 검토하기로 했습니다.

**출처**

- [EC2 T3 사양](https://aws.amazon.com/ec2/instance-types/t3/)
- [MSK의 T3 개발용 사용 기준](https://docs.aws.amazon.com/msk/latest/developerguide/broker-instance-sizes.html)
- [Strimzi의 Kafka 이미지, 자원, 영속 저장소](https://strimzi.io/docs/operators/latest/deploying.html)
- [Kafka 보관 기간 설정](https://kafka.apache.org/42/configuration/broker-configs/)

#### Kafka 접속 보안

**결정 요약**: dev, stage, prod의 클라이언트는 사설 경로의 TCP 9092에서 PLAINTEXT를 사용하고, 클라이언트 접속에 TLS와 SASL 인증을 추가하지 않기로 했습니다. Strimzi 내부 연결은 지원 기본 설정으로 관리하기로 했습니다.

**이유**

- **현재 내부 통신 기준 유지** — 내부 앱 구간에 추가 암호화를 적용하지 않는 현재 범위에 맞춰 Kafka도 같은 기준으로 구성하기로 했습니다.
- **초기 구성 범위 제한** — 클라이언트 인증서 발급, 갱신과 Kafka 인증 계정 관리를 추가하지 않고, 환경별 클러스터 분리와 SG, NetworkPolicy로 접근 대상을 제한하기로 했습니다. Strimzi가 내부 운영에 사용하는 인증서는 Operator의 관리 범위로 구분했습니다.

**트레이드오프**

- **네트워크 접근 제한에 의존** — 사설망과 SG는 Kafka 통신을 암호화하거나 Kafka 클라이언트의 신원을 인증하지 않으므로, 메시지 암호화와 Kafka 자체 접속 인증을 제공하지 않는 구성을 수용했습니다.

**출처**

- [Kafka Listener의 보안 프로토콜](https://kafka.apache.org/42/security/listener-configuration/)

#### 감수할 부담과 남은 검증

**트레이드오프**

- **Broker, 스토리지 운영** — Kafka 클러스터와 이벤트 발행, 소비 구현의 부담을 감수했습니다.
- **누락, 중복 처리** — DB 저장과 이벤트 전달 사이의 누락 및 재처리 중복을 별도로 해결하기로 했습니다.
- **순차 재시도 지연** — 순서 유지를 위한 재시도가 다른 작업까지 지연시킬 수 있는 부담을 감수했습니다.
- **BE 확장과의 연동** — Pod 증감에 따른 Consumer 실행량, Partition 재배정, DB 접근, API 지연을 함께 검증하기로 했습니다.
- **dev의 단일 장애점** — dev는 Broker, Controller 겸용 Pod 1개와 복제 수 1을 사용하여 Pod, Node 장애와 재시작 시 중단을 수용했습니다. PVC는 데이터 유지 수단이며 Broker 복제와 AZ 장애 전환을 대신하지 않는 것으로 구분했습니다.
- **직접 운영 책임** — Strimzi, Kafka 버전, PVC와 EBS, Node 자원, 디스크 용량과 장애 복구는 Cloud 팀이 관리하는 부담을 감수했습니다.
- **운영 용량 재산정** — dev Kafka를 앱 NodePool에 합산하고, stage, prod의 다중 구성은 Broker, Controller 수와 Node, AZ 배치, 자원, 저장 용량, 보관 기간과 파티션 수를 확정한 뒤 별도로 산정하기로 했습니다.

**출처**

- [Kafka 설계](https://kafka.apache.org/41/design/design/)
- [KRaft 역할과 개발 환경의 겸용 구성](https://kafka.apache.org/42/operations/kraft/)
- [Strimzi의 Kafka 클러스터와 영속 저장소 관리](https://strimzi.io/docs/operators/latest/deploying.html)
- [RabbitMQ Streams](https://www.rabbitmq.com/docs/4.1/streams)

---

## 5. 자원, 배치, 확장 정책

### 5.1 Pod requests, limits

**결정 요약**: FE, BE의 기존 requests, limits를 유지하고 AI API, Redis의 초기 자원 검토안을 추가했습니다. AI API는 CPU request 250m, limit 1000m, 메모리 request 512Mi, limit 1Gi, Redis는 CPU request 250m, limit 500m, 메모리 request 512Mi, limit 1Gi로 제안했습니다.

**이유**

- **합산 실행 부하 반영** — BE가 여러 역할을 같은 프로세스에서 실행하는 구성을 자원 배정에 반영하기로 했습니다.

**근거**

- **측정 자료의 범위** — ECS 시험은 앱 Task 2개의 합산 결과이므로 FE, BE별 자원 크기로 직접 환산하지 않았습니다.
- **AI, Redis 초기 예산** — AI 모델은 RunPod에서 실행하므로 AI API에는 요청, 결과와 큐 처리를 위한 초기 예산을 제안했습니다. Redis는 maxmemory 512Mi와 limit 1Gi를 구분하여 AOF 처리, 클라이언트 버퍼, 내부 관리 메모리와 메모리 단편화에 대한 여유를 두었습니다.
- **Node 계산 예산** — `m7i.large`의 CPU 2 vCPU, 메모리 8Gi에서 OS, Kubernetes, 공통 Pod 합산 예산 500m, 1Gi를 제외하여 앱 계산 예산을 Node당 1.5 vCPU, 7Gi로 잡았습니다. 실제 Allocatable과 DaemonSet requests로 확인하고 예약 자원을 중복 차감하지 않도록 구분했습니다.

**트레이드오프**

- **초기값 검증 필요** — 개별 사용량, 응답 지연, JVM 메모리, OOM, CPU 제한, DB 연결 수와 배포 여유를 측정해 조정하기로 했습니다.

**출처**

- [초기 requests, limits](Cloud-5단계-인프라-설계#51-pod-requests-limits)

### 5.2 시스템용, 앱 Node 배치

**결정 요약**: 관리 도구와 앱의 실행 Node를 나누고 역할 라벨, `taint`, `toleration`으로 배치를 제어하기로 했습니다.

**이유**

- **자원 경합 완화** — 관리 도구와 앱이 같은 실행 자원을 두고 경합하는 범위를 줄이기로 했습니다.
- **Node 교체 대응** — 특정 인스턴스를 고정하는 대신 역할별 배치 정책으로 교체 후에도 같은 역할의 Node에서 실행하도록 정했습니다.

**트레이드오프**

- **배치 정책 관리** — Node 교체, 초기화 시에도 역할 라벨과 taint를 유지하고 Pod의 배치 설정을 함께 관리하기로 했습니다.

### 5.3 FE, BE HPA와 Replica

**결정 요약**: stage, prod의 FE, BE는 같은 CPU 사용률 기반 HPA를 사용하고 VPA는 함께 적용하지 않기로 했습니다. 자원 검토안에서는 dev의 FE, BE만 각각 1개로 고정했습니다.

**이유**

- **독립 요청 분산** — Pod를 추가해 요청을 분산하는 방식이 FE, BE의 실행 구조에 맞는다고 판단했습니다.
- **초기 지표 선택** — Metrics Server로 공급할 수 있고 BE 내부 작업의 연산 부하도 반영하는 CPU를 선택했습니다.

**근거**

| 기준 | HPA | VPA |
|---|---|---|
| 확장 단위 | Pod를 추가하여 요청을 분산합니다. | 단일 Pod의 자원을 조정합니다. |
| 운영 중 영향 | 기존 Pod를 유지하지만 새 Pod, Node의 기동을 기다려야 합니다. | 적용 모드와 Node 여유 자원에 따라 변경이 보류되거나 재생성이 필요합니다. |
| 부담 | Pod별 런타임, 연결 풀과 여유 용량이 추가됩니다. | 단일 Node 수용 용량과 프로세스의 처리 한계에 제약을 받습니다. |

**트레이드오프**

- **확장 지연과 추가 자원** — 새 Pod, Node의 기동을 기다리고 Pod별 런타임, 연결 풀, 여유 용량을 추가하는 부담을 감수했습니다.
- **CPU 지표의 한계** — DB, 외부 API 대기는 CPU만으로 판단하기 어려우므로 합산 부하를 검증하기로 했습니다.
- **Consumer, DB 연결 증가** — BE Pod가 늘면 작업 실행량과 DB 연결도 늘어나는 점을 함께 검증하기로 했습니다.

**출처**

- [설계 문서 5.3절](Cloud-5단계-인프라-설계#53-fe-be-hpa와-replica)
- [Kubernetes HPA](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [EKS HPA 기본 설정](https://docs.aws.amazon.com/eks/latest/userguide/horizontal-pod-autoscaler.html)
- [HPA, VPA 병행 제약](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/known-limitations.md)

#### 초기 최소, 최대 Replica

**결정 요약**: BE 처리 목표는 100 RPS/Pod로 유지하고, 자원 검토안에서 stage, prod FE, BE는 각각 2~4개, dev는 각각 1개로 구분했습니다. AI API는 활성 버전 기준 dev 1개, stage 2개, prod 2개로 초기 수량을 고정하고, Redis는 환경별 1개로 계산했습니다. FE, BE, AI API의 신버전 실행 용량은 Blue/Green 기준으로 추가 합산했습니다.

**이유**

- **처리 목표의 여유 확보** — ECS 시험의 Task당 평균 처리량보다 낮은 목표를 사용하기로 했습니다.
- **Pod 1개 여유 반영** — prod의 평시, 피크 처리량을 Pod당 목표로 나눈 뒤 장애 여유 Pod 1개를 더했습니다. Blue/Green의 신버전 실행 자원은 이 여유와 별도로 합산했습니다.
- **운영 환경과 같은 검증 구성** — stage의 워크로드, requests, limits, Replica 범위, HPA와 배포 방식을 prod와 같게 구성하여 운영과 같은 조건에서 확장, 배포를 검증하기로 했습니다. 도메인, 데이터와 Secret은 환경별로 구분했습니다.
- **환경별 부하 구분** — 사용자 피크 300 RPS는 prod의 산정 기준이며 stage에서도 같은 처리 목표를 검증할 수 있도록 용량을 합산했습니다. dev만 개발 목적의 단일 FE, BE로 계산했습니다.

**근거**

- **측정 조건** — ECS Task 2개에 조회 80%, 재고 등록 20%의 API 부하를 전달한 결과를 사용했습니다.
- **응답 지연 검토** — 로그인 집중 구간의 DB 연결 대기와 최대 약 22초 지연도 관측하여 최고 처리 구간만으로 전체 응답 성능을 판단하지 않았습니다.

| 항목 | 측정값, 계산 |
|---|---|
| 목표 280 RPS 구간 | 합계 278 RPS, p95 42ms, p99 121ms, HTTP 실패 0건 |
| Task당 평균 | 균등 분산 기준 `278 / 2 = 139 RPS` |
| BE 초기 목표 | 평균보다 약 28% 낮춘 100 RPS/Pod |

**트레이드오프**

- **단일 Pod 최대치 검증 필요** — ECS, Kubernetes 자원 제한 차이와 Kafka 연동 부하를 추가 검증하기로 했습니다.
- **FE 처리량 검증 필요** — BE API 시험으로 FE의 처리량을 검증한 것으로 보지 않고 별도 검증 대상으로 남겼습니다.
- **개발 환경의 단일 구성** — dev의 FE, BE는 각각 한 개이므로 Pod 장애 시 해당 기능이 대체 Pod의 기동까지 중단될 수 있는 부담을 감수하는 검토안으로 정리했습니다.
- **공급, 배포 여유 비용** — Node당 앱 계산 예산 1.5 vCPU, 7Gi와 dev Kafka 1개를 합산하여 평시 5대, stage와 prod 동시 피크 7대, 이 상태의 prod Blue/Green 9대, 두 환경의 동시 Blue/Green 11대, 전체 환경의 Blue/Green 12대를 계산했습니다. 최대 계산값에 교체 여유 1대를 더해 상한 13대를 유지했으며 실제 공급은 Karpenter의 배치 판단에 따르기로 했습니다. stage, prod Kafka 다중 구성의 자원 확정 시 다시 합산하기로 했습니다.
- **확장, 장애 조건 검증** — 로그인, 토큰 갱신과 HPA 반응, Node, AZ 장애 수용 범위를 별도로 검증하기로 했습니다.

**출처**

- [2026-10-27 ECS 부하 시험](https://github.com/100-hours-a-week/KTB4-5th-CLOUD/blob/main/tests/DB%20HA/%EA%B2%B0%EA%B3%BC.md)
- [Replica 산식](Cloud-5단계-인프라-설계#53-fe-be-hpa와-replica)
- [M7i 인스턴스 사양](https://aws.amazon.com/ec2/instance-types/m7i/)
- [Pod 자원과 배치 기준](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

### 5.4 Karpenter Node 확장, 정리

**결정 요약**: 빈 Node만 5분 후 정리하고 자발적인 정리, 교체는 한 대씩 진행하기로 했습니다.

**이유**

- **실행 중 Pod 이동 최소화** — 사용 중인 Node의 통합보다 빈 Node 정리를 우선하기로 했습니다.
- **동시 교체 범위 제한** — 자발적인 교체가 한 번에 여러 Node에 영향을 주는 범위를 줄이기로 했습니다.

**트레이드오프**

- **용량 검증 필요** — 병렬 공급, 교체 중 일시적인 Node 수 초과와 실제 배치 가능 용량을 검증하기로 했습니다.
- **적용 범위 구분** — 장애, 수명 만료에 의한 종료는 별도로 검증하기로 했습니다.

### 5.5 Redis 운영

**결정 요약**: Redis는 환경별 단일 Pod로 운영하고 CPU, 메모리 requests, limits를 고정값으로 관리하기로 했습니다. 자원 부족 시 사용량을 확인하여 수동 조정하기로 했습니다.

**이유**

- **초기 운영 범위 제한** — 자동 자원 조정과 다른 Pod의 자원 회수 자동화를 추가하지 않고, 단일 Redis의 AOF 복원과 기본 운영을 먼저 구성하기로 했습니다.
- **메모리 여유 확보** — Redis `maxmemory`를 컨테이너 메모리 limit보다 낮게 설정하여 AOF 처리, 클라이언트 버퍼, 내부 관리 메모리와 메모리 단편화에 대한 여유를 두기로 했습니다.

**트레이드오프**

- **수동 자원 조정** — 부하 증가 시 자동으로 증설되지 않으므로 사용량 확인과 자원 변경을 직접 수행하는 부담을 감수했습니다.
- **변경 영향 확인** — 자원 변경의 반영 방식과 재시작 영향을 확인한 뒤 적용하기로 했습니다.

**출처**

- [Redis 메모리 상한](https://redis.io/docs/latest/develop/reference/eviction/)

---

## 6. 인프라 구축과 CI/CD

### 6.1 IaC: AWS CloudFormation

**결정 요약**: AWS IaC는 기존 CloudFormation을 유지하기로 했습니다.

**이유**

- **동시 전환 범위 제한** — Kubernetes, GitOps 구축과 Terraform 학습, 기존 자원 이관을 동시에 진행하는 부담을 줄이기로 했습니다.
- **기존 자산 활용** — 기존 템플릿과 운영 경험을 활용하기로 했습니다.

**트레이드오프**

- **AWS 전용 도구 의존성** — CloudFormation의 AWS 종속성은 감수했습니다.

**출처**

- [CloudFormation Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html)
- [Change Set 기반 변경](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [Terraform](https://developer.hashicorp.com/terraform/intro)

### 6.2 CI와 이미지 공급

**결정 요약**: GitHub Actions의 표준 GitHub-hosted Runner를 유지하고 별도 빌드 서버를 운영하지 않기로 했습니다.

**이유**

- **기존 Workflow 활용** — CI 도구 이전과 빌드 서버 관리를 추가하지 않고 기존 파이프라인을 활용하기로 했습니다.

**근거**

| 대안 | 판단 |
|---|---|
| GitHub-hosted 표준 Runner | 기존 Workflow를 활용하고 빌드 서버를 운영하지 않아도 되므로 유지했습니다. |
| GitHub Actions self-hosted runner | 자체 서버 자원, OS, 도구, 캐시 관리 부담으로 채택하지 않았습니다. |
| Jenkins | Controller, Agent, 플러그인 운영과 Pipeline 이전 부담으로 채택하지 않았습니다. |

**트레이드오프**

- **실행 환경의 통제 범위** — 자체 서버의 사양, OS, 캐시를 직접 관리하는 대신 GitHub가 제공하는 빌드 환경을 사용하기로 했습니다.

**출처**

- [GitHub-hosted Runner](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Self-hosted Runner](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners)

#### 이미지 Registry: GHCR 유지

**결정 요약**: 컨테이너 이미지 Registry는 GHCR을 유지하기로 했습니다.

**이유**

- **기존 공급 경로 활용** — 이미지 발행, 조회 권한과 배포 경로를 유지하여 Registry 이전 작업을 추가하지 않기로 했습니다.

### 6.3 CD: Helm, Argo CD와 Blue/Green

**결정 요약**: Helm, Argo CD로 GitOps를 구성하고 Argo CD는 기존 시스템용 Node의 `tool` Namespace에서 운영하기로 했습니다. 관리 UI는 별도 관리 도메인에서 HTTPS로 제공하고 Argo CD 기본 로컬 계정 로그인으로 인증하기로 했습니다.

**이유**

- **공통 설정 재사용** — Helm Chart와 환경별 Values를 사용하여 배포 정의를 관리하기로 했습니다.
- **Git 기준 운영** — 배포 Git과 클러스터 실행 상태를 동기화하기 위해 Argo CD를 선택했습니다.
- **별도 배포 서버 생략** — 기존 시스템용 Node를 활용하고 관리 UI는 별도 도메인으로 구분하기로 했습니다.
- **기본 로그인 활용** — Argo CD의 로컬 계정, 비밀번호 인증을 사용해 초기 인증 연동의 관리 범위를 줄이기로 했습니다. 익명 접근은 비활성화하고 로그인 후 허용 동작은 Argo CD RBAC로 관리하기로 했습니다.

**트레이드오프**

- **정책 유지관리** — Chart, 권한, 동기화 정책과 Argo CD의 운영을 담당하기로 했습니다.
- **실행 기반의 영향 공유** — 시스템용 Node, EKS 장애가 배포 도구에도 영향을 주는 점을 감수했습니다.
- **배포 도구와 앱 실행 구분** — Argo CD 중단 자체로 실행 중인 앱이 중지되는 것은 아니지만 배포, 동기화는 영향을 받을 수 있는 것으로 구분했습니다.
- **계정 직접 관리** — Cloud 팀이 로컬 계정, 비밀번호와 Argo CD 권한을 관리하는 부담을 감수했습니다.

**출처**

- [Argo CD의 Helm 사용](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
- [Argo CD 로컬 계정과 로그인](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
- [Argo CD RBAC와 익명 접근](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [Node 선택](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [taint, toleration](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

#### FE, BE, AI API Blue/Green 배포

**결정 요약**: FE, BE, AI API는 각각 Deployment, Service와 Helm, Argo CD를 사용한 Blue/Green으로 배포하기로 했습니다.

**이유**

- **기존 운영 경험 활용** — v2의 Blue/Green 경험을 활용하여 신, 구 버전과 트래픽 전환을 관리하기로 했습니다.
- **배포 방식 통일** — AI API에도 같은 배포 방식을 적용하여 신버전 검증, 버전 전환과 이전 버전 복귀 절차를 공통으로 관리하기로 했습니다.
- **구현 부담 대비 효과** — Canary는 일부 사용자에게 새 버전을 제공하며 반응, 오류율, 지연을 확인할 수 있지만, 현재 서비스에서는 이러한 단계별 검증의 추가 이점이 구현, 운영 부담에 비해 크지 않다고 판단했습니다. 트래픽 비중, 관측 시간, 진행, 중단 기준을 관리하는 대신 새 버전을 검증한 뒤 운영 트래픽을 전환하는 Blue/Green을 선택했습니다.
- **추가 Controller 운영 제한** — Deployment, Service와 기존 Helm, Argo CD로 배포를 구성하고, 별도 Rollouts Controller를 추가하지 않기로 했습니다.

**트레이드오프**

- **동시 실행 자원** — FE, BE, AI API의 신, 구 버전과 다른 환경의 자원, 단일 Redis들을 합산했습니다. 자원 검토안에서는 stage와 prod 동시 피크 중 prod Blue/Green에 앱 9대, 두 환경 동시 Blue/Green에 앱 11대, 전체 환경 동시 Blue/Green에 앱 12대를 계산했으며 실제 배치와 DB 연결 사용량을 검증하기로 했습니다.
- **HTTP 전환 범위** — Service selector가 전환하는 대상은 HTTP 요청이며, 이미 발행된 Kafka 작업을 되돌리거나 Consumer의 실행 대상을 전환하지는 않는 것으로 범위를 구분했습니다. BE의 정기 Batch는 기존 ShedLock으로 중복 실행을 제어하기로 했습니다.
- **전환 후 영향 범위** — 새 버전으로 전환한 뒤 문제가 발생하면 전체 운영 트래픽에 영향을 줄 수 있으므로, 전환 후 상태 확인과 이전 버전으로의 복귀 절차를 유지하기로 했습니다.
- **복구 범위 구분** — 트래픽 복귀와 DB 변경 복구를 별도로 관리하는 부담을 감수했습니다.

**출처**

- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service selector](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Argo Rollouts 배포 전략 개념](https://argo-rollouts.readthedocs.io/en/stable/concepts/)

---

## 7. 운영 권한과 Secret

### 7.1 환경, 트랙별 접근 권한

**결정 요약**: FE, BE, AI, Cloud 팀에 환경, 담당 Secret별 권한을 부여하고 prod Secret의 직접 관리 권한은 부여하지 않기로 했습니다.

**이유**

- **개발 설정의 직접 관리** — dev, stage에서는 각 팀이 담당 Secret을 생성, 조회, 수정, 삭제하도록 정했습니다.
- **운영 변경 통제** — 로그는 모든 환경에서 조회하고 Deployment 직접 수정은 dev로 제한하기로 했습니다.
- **공통 운영 권한 구분** — 위 기준은 애플리케이션 직접 접근 권한이며, Cloud 팀의 `tool` Namespace, 클러스터 공통 관리 권한과 Argo CD 배포 권한은 별도로 관리하기로 했습니다.

**근거**

- **이름별 권한 적용** — `resourceNames`로 조회, 수정, 삭제 범위를 제한하고 목록, 감시에는 이름 필드 선택자를 사용하기로 했습니다.
- **생성, 일괄 삭제 구분** — 생성 이름은 RBAC만으로 제한할 수 없어 별도 검증 정책을 구성하고 일괄 삭제는 허용하지 않기로 했습니다.

**트레이드오프**

- **완전한 격리의 한계** — dev Deployment 수정으로 다른 팀의 Secret을 참조할 수 있어 이름별 API 권한만으로 강한 격리를 제공하지는 않는 점을 감수했습니다.

**출처**

- [RBAC 이름별 리소스 제한](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources)
- [워크로드 권한과 Secret 접근](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#workload-creation)

### 7.2 Secret 공급: Sealed Secrets

**결정 요약**: Kubernetes Secret의 암호화, Git 보관, 클러스터 공급에 Sealed Secrets를 사용하기로 했습니다.

**이유**

- **필요한 관리 범위에 집중** — 일반 설정 파일까지 암호화하는 범위보다 Kubernetes Secret의 Git 보관, 공급에 집중하기로 했습니다.
- **Argo CD 연동 부담 축소** — Argo CD에 별도 복호화 플러그인을 추가하지 않고 대상 클러스터에서 Secret을 생성하도록 정했습니다.
- **별도 저장 서버 운영 제한** — Vault의 저장 서버, 인증, 공급 구성을 초기 운영 범위에 추가하지 않기로 했습니다.

**근거**

- **암호화 범위** — 기본 `strict` 범위로 이름, Namespace 변경에 의한 재사용을 제한하기로 했습니다.
- **변경 권한 연계** — SealedSecret, Git 변경 권한에도 환경, 담당 팀 기준을 적용하기로 했습니다.

**트레이드오프**

- **Controller 운영** — 복호화 Controller와 키의 백업, 복구를 관리하는 부담을 감수했습니다.
- **키 유실 대응** — 기존 암호문을 복호화할 수 없게 되는 위험에 대비해 Git 외부 백업과 클러스터 재구축 시 복원을 준비하기로 했습니다.

**출처**

- [Sealed Secrets, 암호화 범위, 키 백업](https://github.com/bitnami/sealed-secrets)
- [Argo CD의 Secret 관리 권고](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)
- [SOPS](https://getsops.io/docs/)

### 7.3 Secret 저장 암호화

**결정 요약**: EKS Kubernetes 1.28 이상의 기본 저장 암호화를 사용하고 고객 관리형 KMS 키는 추가하지 않기로 했습니다.

**이유**

- **추가 키 운영 제한** — 현재 필요한 저장 암호화 범위에서 별도 고객 관리형 키의 운영을 추가하지 않기로 했습니다.

**출처**

- [EKS 기본 암호화](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html)

---

## 8. 관측: Prometheus, Loki, Grafana

**결정 요약**: Prometheus, Loki, Grafana는 EKS 외부 EC2에 배치하고 로그 수집은 Node별 Alloy DaemonSet으로 구성하기로 했습니다.

**이유**

- **대시보드 대기 시간 개선** — CloudWatch를 사용하며 경험한 긴 대기 시간을 개선하기 위해 PLG를 선택했습니다.
- **저장소 연동 부담 축소** — EKS 내부 PLG와 비교해 PVC, CSI, Pod 재배치 시 저장소 연결을 관리하는 범위를 줄이기로 했습니다.
- **실행 기반 분리** — 관측 시스템의 실행 기반을 EKS와 분리하기로 했습니다.
- **수집 설정 중복 축소** — 앱별 전용 수집 요구가 없어 Sidecar 대신 Node별 Alloy를 선택했습니다.

**근거**

- **수집 역할 구분** — Prometheus가 EKS의 메트릭을 직접 수집하고 Alloy는 Node별 로그를 Loki로 전송하도록 정했습니다.
- **개선 효과 검증** — PLG의 조회 성능은 기존 CloudWatch와 비교해 검증하기로 했습니다.

| 대안 | 판단 |
|---|---|
| CloudWatch 유지 | 기존 구성을 활용할 수 있지만 대시보드 대기 시간의 개선 검토가 필요했습니다. |
| EKS 내부 PLG | 자동 복구를 활용할 수 있지만 PVC, CSI와 Pod 재배치 시 저장소 연결을 함께 관리해야 했습니다. |
| 별도 EC2 중앙 PLG | Kubernetes 저장소 연동을 줄이고 실행 기반을 EKS와 분리하기 위해 선택했습니다. |

**트레이드오프**

- **EC2 직접 관리** — 관측 서버의 OS, 도구, 프로세스, 스토리지, 복구는 직접 관리하기로 했습니다.
- **Node별 수집 장애 영향** — Alloy 장애 시 해당 Node의 여러 Pod 수집이 함께 영향을 받는 한계를 감수했습니다.
- **중앙 관측의 장애 영향** — 관측 EC2, AWS 장애에 따른 중앙 관측 중단과 일부 수집 공백, 로그 유실을 감수했습니다.

**출처**

- [Kubernetes 로깅 구조](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Prometheus 수집 설정](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)
- [Alloy 로그 전송](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/)
- [Loki](https://grafana.com/docs/loki/latest/get-started/overview/)

---

## 9. 장애 대응

**결정 요약**: 앱, 시스템 Node, DB의 단일 AZ 위험과 Pod, Node, 배포 실패의 복구 조건을 나눠 검증하기로 했습니다.

**이유**

- **장애 범위 구분** — 개별 Pod 장애와 Node, AZ, DB 장애의 영향 및 복구 조건을 구분하기로 했습니다.

**트레이드오프**

- **단일 AZ 중단 위험** — 앱, DB가 함께 중단될 수 있는 범위를 감수하고 실제 복구 조건을 검증하기로 했습니다.

---

## 10. 비용과 운영 복잡성

**결정 요약**: 처리 용량과 복구 요구를 먼저 설계하고 구현 예산은 별도로 검토하기로 했습니다.

**이유**

- **설계 기준 유지** — 필요한 처리 용량, 복구 요구와 실제 구축 비용을 구분하여 검토하기로 했습니다.

**근거**

- **산정 시간 기준** — 월 730시간 상시 운영을 기준으로 정했습니다.
- **비용 합산 범위** — 클러스터, Node, DB, 스토리지, 전송, 관측 비용을 함께 합산하기로 했습니다.

**트레이드오프**

- **별도 예산 검토** — 일부 자원만으로 전체 운영 비용을 판단하지 않고 운영 항목별 비용을 추가 확인하기로 했습니다.

---

## 11. 검증 계획

**결정 요약**: 부하 시험으로 처리 용량과 확장 동작을 확인하고, 장애 시험으로 복구 시간, 데이터 정합성, 핵심 기능의 이용 가능 여부를 검증하기로 했습니다.

**이유**

- **장애 시 동작 확인** — 정상 요청 처리와 함께 장애 시 핵심 기능과 데이터가 어떻게 복구되는지 확인하기로 했습니다.
