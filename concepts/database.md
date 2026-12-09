[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [직렬화](./serialization.md)

---

# 💡 게임 서버 데이터베이스 (RDBMS · NoSQL · 캐싱 아키텍처)

> **핵심 요약:** 게임 서버의 데이터베이스 아키텍처는 **RDBMS**의 강력한 데이터 정합성(ACID), **NoSQL(Key-Value / Document)**의 초저지연·수평 확장성, 그리고 **커넥션 풀링과 Write-Back 캐싱**을 결합해 대규모 동시 접속 환경의 성능과 안정성을 동시에 확보하는 데 목적이 있습니다.

* **분류:** Backend / Database / Game Server Architecture
* **관련 키워드:** `#Database` `#RDBMS` `#NoSQL` `#ORM` `#DAL` `#Redis` `#MongoDB` `#ACID` `#BASE` `#WriteBack` `#ConnectionPooling`

---

## 1. 개요 및 등장 배경 (Why)

게임 서버는 메모리 위에서 수천~수만 명의 실시간 상태를 고속으로 처리하지만, 서버가 재시작되거나 장애가 발생해도 **캐릭터 정보, 인벤토리, 유료 재화, 전적** 등은 사라지지 않고 영구 저장(Persistence)되어야 합니다.

* **인메모리 vs 디스크 I/O 속도 격차:** 게임 루프는 밀리초($\text{ms}$) 단위로 응답해야 하지만, 디스크 기반 데이터베이스 쿼리는 네트워크 왕복과 디스크 쓰기 때문에 수 $\text{ms}$ ~ 수십 $\text{ms}$가 걸립니다.
* **단일 DB의 한계:** 결제·재화처럼 절대 틀려서는 안 되는 데이터는 **RDBMS**가 적합하지만, 실시간 랭킹·세션·대용량 비정형 로그까지 모두 RDBMS에 넣으면 락(Lock) 경합과 스키마 변경 부담으로 병목이 발생합니다.
* **해결 방향:** 데이터 성격에 따라 **RDBMS**와 **NoSQL**을 혼합(Polyglot Persistence)하고, **DAL/ORM**으로 접근 계층을 추상화하며, **Connection Pooling**과 **Write-Back 캐싱**으로 DB 부하를 최소화합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 데이터 접근 계층 (`DAL`)과 `ORM`

게임 서버의 비즈니스 로직(전투, 상점, 퀘스트)이 DB 벤더나 SQL 문자열에 직접 묶이지 않도록 중간 계층을 둡니다.

```text
[게임 비즈니스 로직] ──▶ [DAL (Data Access Layer)] ──▶ [ORM 또는 Raw SQL / SP] ──▶ [DB Driver / Pool] ──▶ [Database]
```

* **`DAL` (Data Access Layer):** 데이터 저장소에 접근하는 로직을 캡슐화한 계층입니다. 상위 로직은 `SavePlayer(player)` 같은 인터페이스만 호출하며, 내부 구현이 MySQL이든 Redis든 분리할 수 있습니다.
* **`ORM` (Object-Relational Mapping):** 객체 지향 언어의 클래스(예: `Player`, `Item`)와 RDBMS 테이블을 자동으로 매핑해 주는 도구입니다(예: C# `Entity Framework Core` / `Dapper`, Java `JPA/Hibernate`).
  * 생산성과 타입 안정성이 높지만, 대량 업데이트·복잡한 조인이 잦은 게임 서버에서는 **Stored Procedure(저장 프로시저)**나 경량 매퍼(`Dapper` 등)와 혼용하는 경우가 많습니다.

### 2.2 커넥션 풀링 (Connection Pooling)

매 요청마다 DB에 TCP 연결을 맺고 인증(Handshake)한 뒤 끊는 비용은 매우 큽니다.

1. 서버 시작 시 DB와 미리 일정 개수의 연결(Connection)을 맺어 **커넥션 풀(Pool)**에 보관합니다.
2. 쿼리가 필요할 때 새 연결을 생성하지 않고 풀에서 유휴 커넥션을 **대여(Borrow)**합니다.
3. 쿼리 완료 후 연결을 닫지 않고 풀에 **반납(Return)**하여 재사용합니다.
4. 게임 서버에서는 네트워크/게임 로직 스레드가 DB 응답을 기다리며 멈추지 않도록, 별도의 **비동기 DB 워커 스레드 풀**을 두어 작업을 위임합니다.

### 2.3 게임 서버의 캐싱 전략과 Write-Back (Write-Behind)

게임 플레이 중 골드 획득이나 경험치 증가가 매 초마다 일어날 때마다 RDBMS에 `UPDATE`를 날리면 DB가 버티지 못합니다. 이를 해결하기 위해 **Write-Back 캐싱**을 주로 사용합니다.

```text
[클라이언트] ─▶ [게임 서버 메모리 / Redis]  (즉시 갱신 & Dirty Flag 표시)
                       │
                       │ (일정 주기 또는 비동기 큐로 묶어서 배치 반영)
                       ▼
                  [RDBMS (영속 저장)]
```

* **Look-Aside (Cache-Aside):** 조회 시 캐시(`Redis`/`Memcached`)를 먼저 확인하고, 없으면(Cache Miss) DB에서 읽어 캐시에 채웁니다.
* **Write-Through:** 데이터 변경 시 캐시와 DB를 동시에 동기적으로 갱신합니다. 일관성은 높지만 쓰기 지연이 큽니다.
* **Write-Back (Write-Behind):** 변경 사항을 인메모리 캐시(게임 서버 내부 또는 `Redis`)에만 먼저 반영하고 **Dirty Flag**를 세운 뒤, 백그라운드 워커가 주기적으로(예: 10초~수 분마다) 또는 로그아웃 시점에 RDBMS로 모아서(`Batch`) 반영합니다. 게임 서버의 쓰기 부하를 획기적으로 줄여줍니다.

### 2.4 주요 RDBMS 및 NoSQL 분류

#### RDBMS (관계형 데이터베이스)
정형화된 스키마(테이블·행·열)와 SQL을 사용하며, 외래 키와 트랜잭션으로 무결성을 보장합니다.
* **`MS-SQL Server`:** Windows/.NET 기반 국내 게임 서버(C++, C#)에서 전통적으로 많이 채택되며, T-SQL과 강력한 Stored Procedure·프로파일링 도구를 제공합니다.
* **`MySQL` / `MariaDB`:** 오픈소스 대표 RDBMS로 읽기/쓰기 성능과 생태계가 뛰어나 글로벌 게임 서버에서 널리 쓰입니다. `MariaDB`는 MySQL에서 파생된 오픈소스 포크입니다.
* **`AuroraDB` (Amazon Aurora):** AWS가 클라우드 환경에 맞게 MySQL/PostgreSQL 호환으로 재설계한 관리형 DB로, 스토리지 자동 확장과 고성능 복제(Read Replica)를 제공합니다.
* **`PostgreSQL`:** 표준 SQL 준수도가 높고 JSONB·지리 정보·복잡한 쿼리 최적화에 강점을 가진 오픈소스 RDBMS입니다.
* **`SQLite`:** 별도 서버 프로세스 없이 단일 파일로 동작하는 경량 임베디드 DB로, 클라이언트 로컬 저장, 툴/테스트, 소규모 서버 프로토타입에 적합합니다.

#### NoSQL (비관계형 데이터베이스)
고정 스키마 제약을 줄이고 수평 확장(Scale-out)과 고속 읽기/쓰기에 최적화되어 있습니다.
* **`Key-Value` 스토어:** 단순 키-값 쌍으로 $O(1)$에 가까운 초고속 조회를 제공합니다.
  * **`Redis`:** 인메모리 기반이며 String, Hash, List, Set, **Sorted Set(실시간 랭킹)** 등 풍부한 자료구조와 Pub/Sub, RDB/AOF 영속성 옵션을 제공합니다.
  * **`Memcached`:** 순수 인메모리 분산 캐시로, 구조가 단순하고 멀티스레드 기반 단순 문자열/객체 캐싱에 빠르지만 영속성이나 복합 자료구조는 지원하지 않습니다.
* **`Document` 스토어:** JSON/BSON 형태의 문서 단위로 데이터를 저장해 스키마가 자주 바뀌는 콘텐츠에 유연합니다.
  * **`MongoDB`:** BSON 문서 기반의 대표 NoSQL로, 로그·채팅·유연한 인벤토리/아이템 속성·운영 데이터 저장에 자주 사용됩니다.
  * **`DynamoDB`:** AWS의 완전 관리형 서버리스 Key-Value/Document DB로, 트래픽 급증 시에도 일관된 한 자릿수 밀리초 지연 시간과 자동 확장을 제공합니다.
  * **`CouchBase`:** 내장 메모리 캐시 계층과 JSON 문서 저장소를 결합해, 초저지연 읽기와 유연한 문서 쿼리(SQL++ / N1QL)를 함께 지원하는 분산 NoSQL입니다.

---

## 3. 특징 및 비교

### 3.1 `ACID` vs `BASE`

| 구분 | `ACID` (RDBMS 중심) | `BASE` (분산 NoSQL 중심) |
| :--- | :--- | :--- |
| **핵심 철학** | 강력한 일관성(Consistency)과 무결성 최우선 | 고가용성(Availability)과 수평 확장성 최우선 |
| **구성 요소** | **A**tomicity(원자성), **C**onsistency(일관성), **I**solation(고립성), **D**urability(지속성) | **B**asically **A**vailable(기본 가용성), **S**oft state(유연한 상태), **E**ventual consistency(최종 일관성) |
| **장점** | 부분 실패 없는 안전한 거래(유료 결제, 아이템 거래) 보장 | 노드 장애나 대규모 트래픽에서도 멈추지 않고 빠른 응답 유지 |
| **단점** | 분산 환경에서 수평 확장과 쓰기 처리량 확보가 어려움 | 복제 지연 동안 일시적으로 구버전 데이터가 조회될 수 있음 |
| **게임 적용** | 유료 재화, 경매장 거래, 길드 창고, 계정 정보 | 실시간 랭킹, 접속 세션, 매칭 큐, 전투/행동 로그 |

### 3.2 `RDBMS` vs `NoSQL` (`Key-Value` · `Document`)

| 구분 | `RDBMS` (`MS-SQL`, `MySQL`, `MariaDB`, `AuroraDB`, `PostgreSQL`, `SQLite`) | `Key-Value` (`Redis`, `Memcached`) | `Document` (`MongoDB`, `DynamoDB`, `CouchBase`) |
| :--- | :--- | :--- | :--- |
| **데이터 모델** | 정규화된 테이블 (행/열) | `Key` → `Value` (또는 자료구조) | JSON / BSON 문서 |
| **스키마** | 엄격한 사전 정의 (Schema-on-Write) | 스키마 없음 | 유연한 동적 스키마 (Schema-less) |
| **확장 방식** | 주로 수직 확장(Scale-up) + 읽기 복제/샤딩 | 메모리 기반 수평 분산(Cluster/Sharding) | 샤딩 기반 수평 확장(Scale-out) 용이 |
| **주 사용처** | 핵심 영구 데이터, 트랜잭션 연산 | 세션, 캐시, 랭킹 보드, 쿨타임/락 | 게임 로그, 가변 아이템 메타, 프로필 |

---

## 4. 예제 코드

게임 서버에서 `DAL` 인터페이스와 `Redis` 캐싱 + `RDBMS` 트랜잭션/Write-Back 흐름을 단순화한 예제입니다.

```sql
-- RDBMS (MySQL / MS-SQL 등): 유료 재화 차감 시 음수 방지와 원자적 갱신
START TRANSACTION;

UPDATE player_wallet
SET gem = gem - 100
WHERE player_id = 1001 AND gem >= 100;

-- 영향 받은 행(Affected Rows)이 1건일 때만 아이템 지급 기록
INSERT INTO purchase_history (player_id, item_id, cost_gem)
VALUES (1001, 5002, 100);

COMMIT;
```

```csharp
// C# 스타일의 DAL + Write-Back 캐싱 개념 예제
public interface IPlayerDal
{
    Task<PlayerData?> LoadAsync(long playerId);
    Task FlushDirtyBatchAsync(IEnumerable<PlayerData> dirtyPlayers);
}

public class PlayerCacheService
{
    private readonly IPlayerDal _dal;
    private readonly Dictionary<long, PlayerData> _cache = new();
    private readonly HashSet<long> _dirtyIds = new();

    public PlayerCacheService(IPlayerDal dal) => _dal = dal;

    // 1. 인게임에서는 메모리/Redis에만 즉시 반영 (초저지연)
    public void AddGold(long playerId, long amount)
    {
        if (_cache.TryGetValue(playerId, out var player))
        {
            player.Gold += amount;
            _dirtyIds.Add(playerId); // Write-Back 대상 표시
        }
    }

    // 2. 백그라운드 타이머가 주기적으로 RDBMS에 일괄 반영
    public async Task FlushAsync()
    {
        if (_dirtyIds.Count == 0) return;

        var batch = _dirtyIds.Select(id => _cache[id]).ToList();
        _dirtyIds.Clear();
        await _dal.FlushDirtyBatchAsync(batch);
    }
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **게임 루프 스레드에서 동기 DB 호출 금지:** 네트워크 패킷 처리 스레드나 월드 틱(Tick) 스레드에서 DB 쿼리를 동기(`Blocking`)로 기다리면 전체 유저가 렉에 걸립니다. 반드시 비동기 I/O나 전용 DB 스레드 풀로 분리해야 합니다.
* **Write-Back 캐싱의 데이터 유실 위험:** 아직 RDBMS에 플러시되지 않은 상태에서 게임 서버 프로세스가 크래시되면 최근 변경분(예: 몇 분간의 골드/경험치)이 유실될 수 있습니다. 중요 재화(결제, 거래)는 **즉시 RDBMS 트랜잭션**으로 처리하고, 일반 진행도는 주기적 플러시 + `Redis AOF` 또는 Graceful Shutdown 시 전체 Flush를 구현해야 합니다.
* **`ORM`의 N+1 문제와 락 경합:** ORM으로 유저 목록을 조회한 뒤 각 유저의 인벤토리를 지연 로딩(Lazy Loading)하면 쿼리가 수백 번 발생합니다. 또한 트랜잭션 범위를 길게 잡으면 데드락(Deadlock)이 급증하므로 트랜잭션은 최대한 짧게 유지해야 합니다.
* **`Redis`는 싱글 스레드 명령 실행 모델:** `Redis`에서 `KEYS *`나 원소가 수십만 개인 `HGETALL` 같은 $O(N)$ 명령을 실행하면 그 시간 동안 모든 게임 서버의 Redis 요청이 블로킹됩니다. 대신 `SCAN`이나 크기 제한 페이징을 사용해야 합니다.
* **`Memcached` vs `Redis` 혼동:** `Memcached`는 순수 휘발성 캐시이므로 재시작 시 데이터가 모두 사라집니다. 세션 외에 복구가 필요한 랭킹·상태 데이터에는 영속성(RDB/AOF)과 자료구조를 갖춘 `Redis`를 선택하는 것이 일반적입니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 게임 서버는 **RDBMS**(`MS-SQL Server`, `MySQL`, `MariaDB`, `AuroraDB`, `PostgreSQL`, `SQLite`)의 **ACID 정합성**과 **NoSQL**(`Redis`, `Memcached`, `MongoDB`, `DynamoDB`, `CouchBase`)의 **BASE·확장성·초저지연**을 목적에 맞게 조합해 사용합니다.
2. **`DAL`**로 데이터 접근 로직을 캡슐화하고, 필요에 따라 **`ORM`**이나 저장 프로시저를 선택하며, **Connection Pooling**으로 DB 연결 생성 비용을 제거합니다.
3. 빈번한 게임 상태 변경은 **Write-Back 캐싱**으로 인메모리/캐시에서 즉시 처리하고 비동기 배치로 영속화하되, 유료 재화나 거래처럼 유실이 절대 허용되지 않는 작업은 **RDBMS 트랜잭션**으로 즉시 확정합니다.

---

## 🔗 참고 자료

* [MySQL 공식 문서](https://dev.mysql.com/doc/)
* [PostgreSQL 공식 문서](https://www.postgresql.org/docs/)
* [Redis 공식 문서](https://redis.io/docs/latest/)
* [MongoDB 공식 문서](https://www.mongodb.com/docs/)
* [Amazon Aurora & DynamoDB 문서](https://docs.aws.amazon.com/)
