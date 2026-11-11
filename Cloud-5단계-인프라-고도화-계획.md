# v3 인프라 고도화 계획

> 기준일: 2026-11-02
>
> 기준 설계: [v3 AWS, EKS 인프라 설계](Cloud-5단계-인프라-설계)

현재 설계의 적용 결과와 운영 데이터를 바탕으로 검토할 변경을 정리합니다. 각 항목의 현재 구성은 기준 설계서를 따르며, 변경 방향과 적용 조건은 이 문서에서 관리합니다. GCP 재해복구는 [별도 후속 설계](Cloud-5단계-GCP-재해복구-설계-초안)에서 다룹니다.

## 목차

- [1. 실행 단위 분리와 CronJob 전환](#1-실행-단위-분리와-cronjob-전환)
- [2. 자원, 확장 정책 개선](#2-자원-확장-정책-개선)
- [3. Redis 자원 자동화와 확장](#3-redis-자원-자동화와-확장)
- [4. Pod 네트워크 개선](#4-pod-네트워크-개선)
- [5. 배포, IaC 개선](#5-배포-iac-개선)
- [6. 데이터 계층의 Kubernetes 운영](#6-데이터-계층의-kubernetes-운영)
- [7. 환경, 권한 격리 강화](#7-환경-권한-격리-강화)
- [8. 관측 시스템 가용성 개선](#8-관측-시스템-가용성-개선)
- [9. Kafka Streams 활용](#9-kafka-streams-활용)
- [10. Kafka 고가용성과 Kubernetes 운영](#10-kafka-고가용성과-kubernetes-운영)
- [11. 시스템용 Node 복구 자동화](#11-시스템용-node-복구-자동화)
- [12. Service Mesh 도입 검토](#12-service-mesh-도입-검토)
- [13. 내부 통신 암호화](#13-내부-통신-암호화)

## 1. 실행 단위 분리와 CronJob 전환

기준: [애플리케이션 배포 단위](Cloud-5단계-인프라-설계#42-애플리케이션-배포-단위)

현재 API, 알림 Consumer, AI 결과 Consumer, 정기 Batch는 같은 BE 프로세스, Pod, Deployment에서 실행하도록 설계했습니다. AI 작업 Consumer는 별도 AI API Pod에서 실행합니다. 08시 정기 알림과 03시 보관 정리는 Spring 스케줄러와 ShedLock을 사용합니다.

| 변경 방향 | 적용 조건, 검증 |
|---|---|
| 기능별 API, Consumer, Batch의 독립 배포 | 배포 일정, 자원, 확장 정책을 분리할 필요가 확인되면 실행 단위와 의존성을 구분합니다. |
| 정기 Batch를 Kubernetes CronJob으로 전환 | Batch를 독립 실행할 명령, 이미지를 준비한 뒤 스케줄, 시간대, 재시도, 중복 실행, 멱등성을 검증합니다. |

CronJob 자체가 실행의 정확히 한 번을 보장하지 않으므로 기존 중복 방지와 재처리 방식을 함께 검토합니다. 애플리케이션 실행 구조의 변경은 BE 팀과 진행합니다.

참고: [Kubernetes CronJob과 실행 제약](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).

## 2. 자원, 확장 정책 개선

기준: [Pod requests, limits](Cloud-5단계-인프라-설계#51-pod-requests-limits), [HPA와 Replica](Cloud-5단계-인프라-설계#53-fe-be-hpa와-replica), [Karpenter 확장, 정리](Cloud-5단계-인프라-설계#54-karpenter-node-확장-정리)

| 현재 구성 | 변경 방향 | 적용 조건, 검증 |
|---|---|---|
| 초기 requests, limits와 HPA 정책 | 실측 기반 자원, 확장 속도 정밀 조정 | 평시, Spike, 기동, Batch 구간의 CPU, 메모리, 응답 지연, OOM, DB 연결과 배포 여유를 함께 측정합니다. |
| CPU 기반 HPA | RPS 지표 추가 | CPU, RPS, 응답 지연의 관계를 확인하고 DB, 외부 API 병목에서 Pod 증가가 하위 시스템의 부하를 악화시키지 않는지 검증합니다. |
| FE, 통합 BE의 앱 NodePool 공유 | 용도별 NodePool 분리 | 앱, 소비 작업의 자원 경합이나 서로 다른 배치, 정비 요구가 확인되면 검토합니다. |
| 빈 Node만 5분 후 정리, 자발적 교체 한 대씩 | 정리 정책 비교, 조정 | 빈 Node 정리와 저활용 Node 통합의 실행 시간, 재확장 지연, 교체 횟수, Pod 대기, 작업 재실행을 비교합니다. |

## 3. Redis 자원 자동화와 확장

기준: [Redis 운영](Cloud-5단계-인프라-설계#55-redis-운영)

현재 Redis는 환경별 단일 Replica StatefulSet과 전용 PVC를 사용하고, AOF로 서비스 상태를 복원합니다. requests, limits를 고정값으로 관리하며 필요 시 수동 조정합니다. 아래 자동화와 확장은 초기 구축에 포함하지 않습니다.

### 3.1 VPA InPlace 도입

수동 자원 조정의 빈도와 운영 부담이 커지면 VPA를 통한 수직 확장을 검토합니다.

| 검토 항목 | 적용 조건, 검증 |
|---|---|
| 실행 중 증설 | VPA의 `InPlace` 모드로 Pod 재생성 없이 자원을 조정하는 동작을 검증합니다. |
| 지원 조건 | VPA 1.7.0에서 도입된 알파 기능의 지원 여부와 Kubernetes, VPA 버전, 기능 활성화를 확인합니다. |
| 자원 허용 범위 | OS, Kubernetes, 공통 Pod 자원을 제외한 단일 Node의 배치 가능 용량과 Redis의 처리 성능을 기준으로 상한을 정합니다. |
| 컨테이너 재시작 정책 | CPU, 메모리의 `resizePolicy.restartPolicy: NotRequired`를 검증합니다. |
| 증설 실패 | 재생성으로 전환하는 `InPlaceOrRecreate` 대신, 증설이 불가능하면 보류, 알림하는 방식을 검토합니다. |
| Redis 설정 연동 | `maxmemory`는 VPA가 자동 변경하지 않으므로 메모리 limit과의 여유, 허용 상한, 축소 여부와 변경 연동을 검증합니다. |

### 3.2 다른 Pod의 자원 회수 자동화

VPA 도입 후 같은 Node의 다른 Pod 때문에 증설이 보류되는 경우, 낮은 우선순위 Pod를 다른 Node로 이동하는 자동화를 검토합니다.

```mermaid
flowchart TB
    recommend["VPA 증설 권고"] --> free{"Node 여유 자원 충분?"}
    free -->|"충분"| resize["Redis In-place resize"]
    free -->|"부족"| reclaim{"Pod 이동으로 확보 가능?"}
    reclaim -->|"불가"| hold["퇴거, 증설 보류, 알림"]
    reclaim -->|"가능"| guard{"이동, 서비스 보호 조건 충족?"}
    guard -->|"미충족"| hold
    guard -->|"충족"| relocate["낮은 우선순위 Pod 순차 이동"]
    relocate --> reserve["재유입 방지, 여유 자원 확인"]
    reserve --> resize
```

1. `PriorityClass`로 Redis보다 우선순위가 낮고 중단, 재배치를 허용한 워크로드를 선정합니다.
2. 대체 Node의 수용 용량, FE, BE 최소 운영 Replica와 PodDisruptionBudget을 확인한 뒤 순차 이동하고, 재생성된 Pod가 Redis Node로 돌아오지 않도록 배치를 제어합니다.

Kubernetes 기본 선점만으로 실행 중 증설과 자원 회수가 연결되지는 않으므로 별도 자동화의 필요성과 서비스 영향을 검증합니다.

### 3.3 단일 Node 용량 한계 이후 확장

| 한계, 요구 | 변경 방향 | 필요한 구성, 검증 |
|---|---|---|
| 다른 Pod를 이동해도 Node의 물리 용량 부족 | 더 큰 Node로 이전 또는 Replica 동기화 후 Primary 전환 | 볼륨 재연결, 메모리 상태의 동기화, 연결 전환, 중단과 데이터 유실 영향을 검증합니다. |
| 수직 확장 후에도 읽기 성능 부족 | 다른 Node의 읽기 Replica를 HPA로 확장 | Primary VPA를 도입한 경우의 연계, 읽기 부하에 따른 Replica 증감, 복제 연결 자동화, BE 읽기, 쓰기 경로 분리와 복제 지연을 검토합니다. |
| 저장 용량, Primary 쓰기 처리량 부족 | Redis Cluster 샤딩 | 데이터 분산, 클라이언트 호환성과 장애 복구를 검증합니다. 읽기 Replica만으로 이 한계를 해결하지는 못합니다. |

참고: [VPA InPlace](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/features.md#eviction-free-in-place-updates-inplace), [컨테이너 resize 정책](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/#container-resize-policies), [Redis 메모리 상한](https://redis.io/docs/latest/develop/reference/eviction/), [Redis 복제](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/).

## 4. Pod 네트워크 개선

기준: [VPC와 네트워크](Cloud-5단계-인프라-설계#24-vpc와-네트워크)

현재 Amazon VPC CNI를 사용합니다. 통신 정책, 관측, IP 관리 요구가 늘어나면 Calico, Cilium과의 조합 또는 교체를 검토합니다. 필요한 기능과 기존 VPC CNI, AWS 연동의 호환성을 기준으로 비교합니다.

## 5. 배포, IaC 개선

기준: [CloudFormation](Cloud-5단계-인프라-설계#61-iac-aws-cloudformation), [Helm, Argo CD와 Blue/Green](Cloud-5단계-인프라-설계#63-cd-helm-argo-cd와-bluegreen)

### 5.1 IaC 전환

| 현재 구성 | 변경 방향 | 적용 조건, 검증 |
|---|---|---|
| AWS CloudFormation | Terraform 전환 | State 관리, 기존 자원 이관을 검증하고, CloudFormation, Terraform, Karpenter, Load Balancer Controller의 관리 대상이 중복되지 않도록 구분합니다. |

### 5.2 Kafka Consumer의 Blue/Green 전환

Kafka 최초 도입 이후 BE, AI API의 버전을 교체할 때 적용할 작업 전환 절차와 자동화를 구성합니다. 최초 연동에 필요한 offset 커밋, Pod 재시작 후 미완료 작업 복구와 중복 반영 방지는 기준 설계의 범위로 유지합니다.

| 검토 항목 | 변경 방향, 검증 |
|---|---|
| Consumer 전환 | HTTP 트래픽 전환과 Consumer 시작, 종료 순서를 구분하고, 신, 구 버전의 동시 소비 허용 여부를 정합니다. |
| 요청 접수 유지 | Kafka를 하나로 유지하면서 새 요청은 계속 저장하고, Consumer 교체 중 대기한 작업을 새 버전에서 이어 처리하는 방식을 검토합니다. 기존 메시지를 새 버전이 처리할 수 있는지 확인합니다. |
| 메시지 호환성 | BE, AI API의 요청, 완료 이벤트를 신, 구 버전이 처리할 수 있는지 검증합니다. 호환되지 않는 변경은 단계별 배포 또는 버전별 토픽 분리를 검토합니다. |
| 종료, 롤백 | 처리 중인 작업의 완료, offset 커밋과 담당 해제를 확인합니다. HTTP를 이전 버전으로 돌려도 이미 처리한 업무와 발행한 이벤트는 되돌아가지 않으므로 남은 작업의 처리 방식을 함께 정합니다. |

배포마다 Kafka 클러스터를 추가하거나 신규 작업 접수를 중단하는 방식은 확정하지 않습니다. 전환 중 처리 지연, 중복 실행, 작업 누락과 기존 버전 복귀 가능 여부를 검증한 뒤 절차를 정합니다. Consumer 제어와 메시지 계약 변경은 BE, AI 팀과 진행합니다.

참고: [Kafka Consumer의 offset, Consumer Group](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html), [메시지 스키마 호환성](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html).

## 6. 데이터 계층의 Kubernetes 운영

기준: [데이터 배치](Cloud-5단계-인프라-설계#25-데이터-배치)

현재 MySQL과 AI용 PostgreSQL은 환경별 DB용 EC2에서 별도 엔진으로 함께 운영하도록 설계했습니다. MySQL의 Operator 기반 운영을 검토할 때 Node 장애의 볼륨 분리, 재연결, 스토리지 배치와 복제, 장애조치, MySQL 메모리 설정을 함께 검증합니다. 이전 작업과 데이터 복구 절차를 확보한 뒤 전환 여부를 판단합니다.

## 7. 환경, 권한 격리 강화

기준: [Namespace 구성](Cloud-5단계-인프라-설계#41-namespace-구성), [운영 책임과 접근 권한](Cloud-5단계-인프라-설계#71-운영-책임과-접근-권한)

현재는 클러스터를 공유하고 Namespace, RBAC로 관리 범위를 구분합니다. 강한 환경 격리나 서로 다른 정비 정책이 필요해지면 클러스터 분리를 검토합니다.

dev의 Deployment 수정 권한으로 다른 트랙의 Secret을 참조할 수 있는 제약에 대해서는 워크로드 참조 제한이나 Namespace 분리를 검토합니다. 기존 배포, 접근 권한에 미치는 영향과 추가 운영 비용을 확인합니다.

## 8. 관측 시스템 가용성 개선

기준: [Prometheus, Loki, Grafana 관측](Cloud-5단계-인프라-설계#8-관측-prometheus-loki-grafana)

현재는 별도 EC2의 PLG와 Node별 Alloy로 수집하며 수집 공백, 일부 로그 유실을 감수합니다. 공백, 유실, 복구 시간이 운영 요구를 충족하지 못하면 수집, 저장, 조회 계층의 이중화를 검토합니다. 중복 수집 방지와 추가 자원, 저장 비용을 함께 검증합니다.

## 9. Kafka Streams 활용

기준: [Kafka 연동](Cloud-5단계-인프라-설계#45-kafka-연동)

현재 Kafka의 도입 범위는 이벤트, 작업의 보관, 분배입니다. 발행, 소비와 누락, 중복, 순서 제어를 검증한 뒤 다음 기능의 활용을 검토합니다.

- 요리 완료 이벤트로 사용자별, 기간별 완료 횟수를 집계합니다.
- AI 요청, 완료 이벤트를 작업 ID로 결합하여 처리 시간과 평균을 갱신합니다.

참고: [Kafka Streams](https://kafka.apache.org/documentation/streams/).

## 10. Kafka 고가용성과 Kubernetes 운영

기준: [Kafka 연동](Cloud-5단계-인프라-설계#45-kafka-연동)

현재 Kafka는 Strimzi로 환경별 클러스터를 분리하고, dev는 Broker, Controller 겸용 Pod 1개와 gp3 PVC 10Gi, 업무 메시지 30일 보관 정책으로 먼저 구축합니다. stage, prod는 장애 대응이 가능한 다중 구성을 별도로 설계합니다. stage, prod의 최초 장애 대응 구성은 기준 설계의 범위로 두고, 아래 항목은 구축 이후의 개선으로 구분합니다.

| 현재 한계 | 변경 방향 | 적용 조건, 검증 |
|---|---|---|
| dev의 단일 Broker 장애 시 이용 중단 | dev 다중 구성 전환 | 개발 연동의 허용 중단 시간이 짧아지면 Broker, Controller 수와 메시지 복제, Node 배치를 재검토합니다. |
| 다중 Broker의 배치, 자원 불균형 | 재분배와 정비 자동화 | 운영 데이터를 기준으로 Cruise Control 등의 필요성을 확인하고 파티션 이동, Node 정비 중의 처리 지연과 복제 상태를 검증합니다. |

Strimzi와 Kafka 버전 변경, 저장소 확장과 배치 변경은 기존 데이터 보존과 Consumer 연결, 복제 상태를 확인한 뒤 적용합니다.

참고: [Kafka KRaft](https://kafka.apache.org/42/operations/kraft/), [Strimzi](https://strimzi.io/).

## 11. 시스템용 Node 복구 자동화

기준: [Worker Node 운영 구조](Cloud-5단계-인프라-설계#32-worker-node-운영-구조), [시스템용, 앱 Node 배치](Cloud-5단계-인프라-설계#52-시스템용-앱-node-배치)

현재 Karpenter, Argo CD, Sealed Secrets Controller, Strimzi Cluster Operator는 ASG 없이 시스템용 EC2 한 대에서 실행하며, Node 장애 시 Cloud 팀이 수동으로 복구, 교체합니다.

| 현재 구성 | 변경 방향 | 적용 조건, 검증 |
|---|---|---|
| 시스템용 EC2 한 대 상시 운영, 수동 복구 | 고정 대수 ASG로 EC2 한 대 유지와 비정상 인스턴스 교체 자동화 | 복구 시간이 운영 요구를 충족하지 못하면 검토합니다. 검증한 AMI, 초기화, 클러스터 등록과 라벨, taint 적용을 자동화하고, EC2 상태 검사와 Kubernetes Node 장애의 감지 범위를 구분하여 검증합니다. |

ASG는 시스템용 EC2의 유지, 교체를 담당하고 앱 Node는 계속 Karpenter가 ASG 없이 공급하도록 관리 범위를 구분합니다.

## 12. Service Mesh 도입 검토

기준: [VPC와 네트워크](Cloud-5단계-인프라-설계#24-vpc와-네트워크)

현재는 Amazon VPC CNI의 NetworkPolicy와 보안그룹으로 필요한 통신을 제어합니다. 추가적인 서비스 간 통신 기능을 공통 계층에서 관리할 필요가 아직 크지 않아, Service Mesh의 자원과 운영 부담을 추가하지 않기로 했습니다. [Service Mesh 미도입 근거](Cloud-5단계-인프라-설계-의사결정-근거#service-mesh-미도입)

서비스 간 통신 관계가 복잡해지고 인증서, 접근 정책, 요청 제어의 개별 관리 부담이 커지면 Istio, Linkerd의 도입을 검토합니다. MSA 여부나 서비스 수만으로 도입을 결정하지 않고, 공통 관리 효과와 프록시의 자원 사용량, 운영 부담을 비교합니다. NetworkPolicy와의 역할 구분, Kafka와 DB 등 Mesh 외부 통신의 보안 범위를 확인한 뒤 구현체와 적용 범위를 정합니다.

mTLS가 필요한 구간이 생기더라도 Service Mesh 도입이 반드시 필요한 것은 아니므로, 애플리케이션이나 프록시에서 직접 구성하는 방식도 함께 검토합니다.

## 13. 내부 통신 암호화

기준: [HTTPS, 인증서](Cloud-5단계-인프라-설계#443-https-인증서), [Kafka 연동](Cloud-5단계-인프라-설계#45-kafka-연동), [Redis 운영](Cloud-5단계-인프라-설계#55-redis-운영)

현재 ALB 이후 앱 구간은 HTTP, Kafka의 클라이언트 연결은 dev, stage, prod 모두 PLAINTEXT를 사용하고, 접근은 사설 경로와 SG, NetworkPolicy로 제한합니다. Strimzi의 내부 연결은 지원 기본 구성을 사용합니다. 사용자 HTTPS, 외부 API HTTPS와 Secret 저장 암호화는 기존 설계를 유지합니다.

통신 보안 요구가 확대되면 Kafka의 TLS와 접속 인증, Redis와 DB의 TLS, 내부 HTTP 구간의 HTTPS 또는 mTLS 적용을 검토합니다. 적용 구간, 인증서 발급과 갱신, 신뢰 관계, 클라이언트 설정과 전환 중 연결 영향을 함께 확인합니다. 내부 통신 암호화와 Service Mesh 도입 여부는 구분하여 판단합니다.
