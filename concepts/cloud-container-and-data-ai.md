[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [웹·RPC·메시지 큐](./web-rpc-message-queue.md)

---

# 💡 클라우드 · 데이터 클러스터링 · 컨테이너 · AI 인프라

> **핵심 요약:** 현대 게임 서버 인프라는 **클라우드(`AWS` · `Azure` · `GCP` · `Serverless`)**의 탄력적 자원, **컨테이너(`Docker` · `Windows Container` · `Docker Compose` · `Kubernetes`)**의 일관된 배포·오케스트레이션, **데이터 클러스터링(`Apache Spark`)**과 **AI(`TensorFlow` · `PyTorch` · `Cloud ML`)**를 통한 데이터 기반 운영을 결합해 대규모 서비스를 안정적으로 확장합니다.

* **분류:** Cloud / DevOps / Container / Data & AI
* **관련 키워드:** `#Cloud` `#AWS` `#Azure` `#GCP` `#Serverless` `#ApacheSpark` `#Docker` `#WindowsContainer` `#DockerCompose` `#Kubernetes` `#TensorFlow` `#PyTorch` `#CloudML`

---

## 1. 개요 및 등장 배경 (Why)

온라인 게임은 출시일이나 대형 업데이트 직후 동시 접속자가 평소의 수십 배로 치솟았다가 빠르게 안정화되는 극심한 트래픽 변동을 겪습니다.

* **온프레미스(물리 서버)의 한계:** 최대 트래픽 기준으로 물리 장비를 미리 사두면 평상시 막대한 유휴 비용이 발생하고, 반대로 적게 사두면 서버 마비 시 즉각 증설이 불가능합니다.
* **환경 불일치와 배포 복잡성:** "개발자 PC에서는 잘 되는데 운영 서버 라이브러리 버전이 달라서 죽는" 문제를 없애기 위해 실행 환경 전체를 패키징하는 **컨테이너**가 표준이 되었습니다.
* **데이터·AI 기반 운영:** 수백만 플레이어가 남기는 로그를 실시간/배치로 집계해 경제 밸런스 붕괴를 막고(`Apache Spark`), 오토/핵 유저 탐지 및 개인화 추천(`Deep Learning`, `Cloud ML`)에 AI를 도입하고 있습니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 클라우드 (`Cloud`) 및 서버리스 (`Serverless`)

물리 데이터센터를 직접 구축하지 않고 인터넷을 통해 컴퓨팅·스토리지·네트워크 자원을 필요한 만큼 임대합니다.

* **3대 퍼블릭 클라우드:**
  * **`Amazon Web Service` (AWS):** 가장 방대한 생태계와 글로벌 리전(EC2, EKS, Aurora, DynamoDB, GameLift 등)을 보유해 글로벌 게임 서비스에서 가장 높은 점유율을 보입니다.
  * **`Microsoft Azure`:** Windows Server, MS-SQL, .NET/C# 스택 및 Xbox/PlayFab 생태계와의 결합이 뛰어나며 엔터프라이즈 통합에 강점이 있습니다.
  * **`Google Cloud Platform` (GCP):** Google의 글로벌 전용 네트워크 백본과 GKE(Kubernetes 원조), BigQuery 기반 대규모 데이터 분석·인프라 효율이 강점입니다.
* **`Serverless` (서버리스, 예: AWS Lambda / Azure Functions / Cloud Functions):** 개발자가 서버 인스턴스 OS나 스케일링을 관리하지 않고 **함수 단위 코드**만 배포하면 이벤트 발생 시 자동으로 실행되고 실행 시간만큼만 과금됩니다(결제 웹훅, 이미지 썸네일, 주기적 배치 작업 등에 적합).

### 2.2 컨테이너 (`Container`)와 오케스트레이션

가상머신(VM)이 하드웨어를 에뮬레이션하여 게스트 OS 전체를 띄우는 것과 달리, **컨테이너**는 호스트 OS 커널을 공유하면서 프로세스·네트워크·파일시스템만 격리(`namespace`, `cgroups`)하므로 초 단위로 가볍게 기동됩니다.

```text
[Docker Compose (단일 호스트 개발/테스트)]
  └─ docker-compose.yml ──▶ [Game Server Container] + [Redis Container] + [MySQL Container]

[Kubernetes (다중 노드 클러스터 운영)]
  [Control Plane (API Server, Scheduler, Controller)]
         │
         ├──▶ [Worker Node 1] : Pod(Game Server) + Pod(Redis)
         └──▶ [Worker Node 2] : Pod(Game Server) + HPA(부하 기반 Pod 자동 증설)
```

* **`Docker`:** 애플리케이션과 의존성 라이브러리를 **이미지(Image)**로 빌드하고 격리된 **컨테이너(Container)**로 실행하는 표준 플랫폼입니다.
* **`Windows Container`:** Linux 커널 기반의 일반 Docker 컨테이너와 달리 **Windows 커널** 위에서 동작하며, Windows 전용 C++ 서버(IOCP 기반), `.NET Framework` 레거시 게임 서버, MS-SQL 등을 컨테이너화할 때 사용합니다.
* **`Docker Compose`:** 여러 컨테이너(예: 게임 서버 + Redis + DB + Kafka)의 네트워크·볼륨·환경 변수를 단일 YAML 파일로 정의해 로컬 개발 환경에서 한 번에 띄우는 도구입니다.
* **`Kubernetes` (K8s):** 수십~수천 대의 서버(Node) 위에서 수많은 컨테이너(`Pod`)의 **자동 배포, 장애 자가 복구(Self-healing), 서비스 디스커버리, 롤링 업데이트, 오토스케일링(HPA)**을 총괄하는 컨테이너 오케스트레이션 표준입니다.

### 2.3 데이터 클러스터링 (`Data Clustering`) — `Apache Spark`

단일 DB 서버로는 수 테라바이트($\text{TB}$) 단위의 게임 전투·경제 로그를 집계할 수 없습니다.

* **`Apache Spark`:** 데이터를 여러 클러스터 노드의 **메모리(RDD / DataFrame)**에 분산 적재해 병렬 처리하는 통합 분석 엔진입니다.
  * **Driver**가 작업을 DAG(방향성 비순환 그래프)로 쪼개 **Cluster Manager**를 통해 여러 **Executor** 노드에 분배합니다.
  * 디스크 중심이던 초기 Hadoop MapReduce보다 최대 수십 배 빠르게 로그 ETL, 유저 이탈 예측 피처 추출, DAU/매출 집계를 수행합니다.

### 2.4 AI 및 머신러닝 (`Deep Learning` · `Cloud ML`)

* **`Deep Learning` 프레임워크:**
  * **`TensorFlow`:** Google이 개발한 딥러닝 프레임워크로, 정적 그래프·프로덕션 서빙(`TF Serving`) 및 모바일/엣지 배포 생태계가 성숙합니다.
  * **`PyTorch`:** Meta가 주도하는 딥러닝 프레임워크로, Python 직관성과 동적 계산 그래프(Define-by-Run) 덕분에 연구 및 최신 AI/LLM 모델 개발에서 사실상 표준으로 자리 잡았습니다.
* **`Cloud ML` (클라우드 머신러닝 플랫폼):** GPU 인프라 구축과 MLOps 파이프라인을 직접 관리하지 않고 모델 학습·튜닝·API 배포를 자동화하는 관리형 서비스입니다.
  * **`Amazon ML` (현재 AWS SageMaker 중심으로 발전):** AWS S3 데이터와 연동해 모델 학습·호스팅·추론 엔드포인트를 빠르게 구축합니다.
  * **`Azure ML`:** 데이터 준비부터 AutoML, 모델 레지스트리, 배포 모니터링까지 엔드투엔드 MLOps 워크플로우를 제공합니다.
* **게임 적용 사례:** 비정상 행동(핵/작업장 봇) 탐지, 승률 기반 정교한 매치메이킹, 상점 개인화 추천, NPC 행동 모델링.

---

## 3. 특징 및 비교

### 3.1 가상머신(VM) vs 컨테이너(`Docker` / `Windows Container`)

| 구분 | 가상머신 (VM) | 컨테이너 (`Docker` / `Windows Container`) |
| :--- | :--- | :--- |
| **격리 수준** | 하이퍼바이저 위에서 게스트 OS 전체 실행 | 호스트 OS 커널 공유, 프로세스·파일시스템 격리 |
| **용량 및 부팅 속도** | GB 단위 이미지 / 분 단위 부팅 | MB 단위 레이어 이미지 / 초 단위 기동 |
| **OS 제약** | 호스트와 다른 OS도 실행 가능 | 호스트 커널과 일치 필요 (`Windows Container`는 Windows 호스트 필요) |

### 3.2 `Docker Compose` vs `Kubernetes` vs `Serverless`

| 구분 | `Docker Compose` | `Kubernetes` | `Serverless` (FaaS) |
| :--- | :--- | :--- | :--- |
| **운영 범위** | 단일 호스트 (로컬 개발·테스트) | 다중 서버 클러스터 (프로덕션) | 서버/클러스터 추상화 (함수 단위) |
| **확장성** | 수동 (`--scale`) | 자동 (HPA, Cluster Autoscaler) | 이벤트 요청량에 따라 완전 자동 확장 |
| **주 사용처** | 로컬 통합 개발 환경 구성 | API 서버, 매칭 서버, 데디케이티드 서버(Agones 등) | 결제 콜백, 일회성 배치, 경량 웹 API |

### 3.3 `TensorFlow` vs `PyTorch` vs `Cloud ML`

| 구분 | `TensorFlow` | `PyTorch` | `Cloud ML` (`Amazon ML` / `Azure ML`) |
| :--- | :--- | :--- | :--- |
| **역할** | 오픈소스 딥러닝 프레임워크 | 오픈소스 딥러닝 프레임워크 | 관리형 학습·배포(MLOps) 플랫폼 |
| **특징** | 정적 그래프 최적화, 서빙·모바일 강점 | 동적 그래프, Python 친화적 디버깅·연구 표준 | 인프라·GPU 클러스터 관리 자동화, AutoML 지원 |

---

## 4. 예제 코드

게임 서버 이미지를 정의하는 `Dockerfile`과 로컬 통합 실행을 위한 `docker-compose.yml`, 그리고 `Kubernetes` 배포 매니페스트의 최소 구조입니다.

```dockerfile
# Dockerfile: 게임 API/로비 서버 컨테이너 패키징 예시
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY ./publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "GameLobbyServer.dll"]
```

```yaml
# docker-compose.yml: 로컬 개발 시 게임 서버 + Redis 동시 실행
services:
  lobby-server:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

```yaml
# k8s-deployment.yaml: Kubernetes Pod 3개 유지 및 롤링 업데이트 설정
apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-lobby-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: game-lobby
  template:
    metadata:
      labels:
        app: game-lobby
    spec:
      containers:
        - name: game-lobby
          image: myregistry/game-lobby:1.0.0
          ports:
            - containerPort: 8080
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **Stateful 게임 서버를 일반 웹처럼 오토스케일링할 때의 위험:** 로그인·상점 API(Stateless)는 `Kubernetes`가 언제든 Pod를 죽이고 새로 띄워도 무방하지만, 플레이어가 실시간으로 접속해 있는 존/배틀 서버(Stateful)를 부하 감소 이유로 그냥 종료하면 전투 중 강제 퇴장당합니다. 따라서 유저가 모두 나갈 때까지 종료를 유예하는 **Graceful Drain**이나 게임 서버 전용 오케스트레이터(예: `Agones`)를 사용해야 합니다.
* **`Windows Container`의 호환성 제약:** Linux 컨테이너가 가볍고 K8s 생태계 지원이 가장 넓지만, Windows 전용 API(`IOCP` 등)로 작성된 레거시 C++ 게임 서버는 Linux에서 바로 돌지 않으므로 `Windows Container`(Windows 노드 풀 필요)를 쓰거나 크로스 플랫폼/Linux 포팅을 고려해야 합니다.
* **`Serverless`의 콜드 스타트(Cold Start)와 실행 제한:** 함수가 오랫동안 호출되지 않다가 처음 실행될 때 지연(Cold Start)이 발생할 수 있으며, 최대 실행 시간 제한(예: 15분)과 지속 TCP 연결 불가 특성 때문에 상시 연결형 인게임 서버에는 적합하지 않습니다.
* **`Apache Spark`의 셔플(Shuffle) 병목:** `groupBy`, `join` 같은 연산 시 네트워크를 통해 노드 간 대량 데이터가 이동(Shuffle)하면 메모리 부족(OOM)과 속도 저하가 발생하므로 파티션 키 설계와 필터링 선행이 중요합니다.
* **실시간 게임 루프 내 직접 AI 추론 주의:** `PyTorch`/`TensorFlow` 무거운 모델을 게임 서버의 메인 틱 스레드에서 직접 추론하면 프레임 드랍이 발생하므로, 비동기 별도 AI 추론 서버(gRPC/REST)로 분리해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **`AWS`**, **`Microsoft Azure`**, **`GCP`**와 **`Serverless`**는 트래픽 변동이 큰 게임 서비스에 탄력적인 확장성과 글로벌 인프라를 제공합니다.
2. **`Docker`**·**`Windows Container`**·**`Docker Compose`**로 실행 환경을 표준화하고, **`Kubernetes`**로 대규모 컨테이너 클러스터의 배포·복구·확장을 자동화합니다.
3. **`Apache Spark`**는 대규모 게임 로그의 분산 분석을 담당하며, **`TensorFlow`**·**`PyTorch`** 및 **`Cloud ML`**(`Amazon ML`, `Azure ML`)은 치팅 탐지·매치메이킹·추천 같은 지능형 게임 운영을 가능하게 합니다.

---

## 🔗 참고 자료

* [Docker 공식 문서](https://docs.docker.com/) · [Microsoft Windows Containers 문서](https://learn.microsoft.com/en-us/virtualization/windowscontainers/)
* [Kubernetes 공식 문서](https://kubernetes.io/docs/home/)
* [Apache Spark 공식 문서](https://spark.apache.org/docs/latest/)
* [TensorFlow 공식 문서](https://www.tensorflow.org/) · [PyTorch 공식 문서](https://pytorch.org/)
