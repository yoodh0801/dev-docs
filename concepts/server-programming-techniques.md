[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [디자인 패턴](./design-patterns.md)

---

# 💡 서버 프로그래밍 기법 (Server Programming Techniques)

> **핵심 요약:** 안정적인 서버를 개발하고 운영하기 위해서는 크래시 원인을 사후 추적하는 **덤프 분석**, 동시성 버그를 줄이는 **함수형 사고**, 패킷과 인증을 보호하는 **암호화(Cipher)와 SSL/TLS**, 그리고 변경과 테스트에 강한 **디자인 패턴·TDD·의존성 주입(DI)** 기법을 종합적으로 활용해야 합니다.

* **분류:** Server Engineering / Software Quality / Security
* **관련 키워드:** `#DumpAnalysis` `#PDB` `#WinDbg` `#GDB` `#FunctionalProgramming` `#Cipher` `#SSL` `#TLS` `#DesignPattern` `#TDD` `#DependencyInjection`

---

## 1. 개요 및 등장 배경 (Why)

서버 프로그램은 24시간 365일 실행되며 수만 명의 동시 요청과 악의적인 네트워크 입력을 마주합니다. 단순히 "기능이 동작하는 코드"만으로는 프로덕션 환경에서 살아남을 수 없습니다.

* **장애 추적의 필요성 (`Dump analysis`):** 라이브 서버가 새벽에 비정상 종료(Crash)되었을 때, 재현을 기다릴 수 없으므로 종료 시점의 메모리·스택 스냅샷을 남겨 원인을 규명해야 합니다.
* **동시성 안정성 (`Functional Programming`):** 멀티스레드 환경에서 공유 가변 상태(Mutable State)를 직접 수정하면 추적하기 힘든 버그가 급증하므로, 순수 함수와 불변성을 도입해 부수 효과를 격리할 필요가 있습니다.
* **통신 보안 (`Cipher` → `SSL/TLS`):** 평문 패킷은 스니핑(도청)과 중간자 변조에 무방비하므로 암호화와 인증 프로토콜이 필수입니다.
* **유지보수와 검증 가능성 (`Design Pattern`, `TDD`, `Dependency Injection`):** 거대한 서버 로직을 테스트 가능하고 교체 가능한 모듈로 분리해 기능 추가 시 회귀 버그(Regression)를 막아야 합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 크래시 덤프 분석 (`Dump analysis`)

서버가 예기치 않게 종료(Access Violation, Segmentation Fault, Deadlock 강제 종료 등)될 때 OS나 예외 핸들러가 당시 프로세스 상태를 파일로 저장합니다.

```text
[라이브 서버 크래시 발생]
   │  (Windows: SetUnhandledExceptionFilter + MiniDumpWriteDump → .dmp)
   │  (Linux:   ulimit -c / systemd-coredump → core dump)
   ▼
[Dump 파일 (.dmp / core)] + [빌드 당시 바이너리 (.exe/.so)] + [심볼 파일 (.pdb / DWARF)]
   │
   ▼  (WinDbg / Visual Studio / GDB 로드)
[콜스택(!analyze -v / bt)] → [레지스터·로컬 변수 확인] → [해제된 포인터/락 상태 등 근본 원인 특정]
```

* **심볼 파일의 핵심 역할:** Release 최적화 빌드는 함수 이름과 변수 위치를 제거합니다. 빌드 서버(CI)는 **배포 바이너리와 정확히 매칭되는 `.pdb`(Windows) 또는 Debug Symbol(Linux DWARF)**을 반드시 심볼 서버에 보관해야 덤프 파일에서 소스 코드 라인을 복원할 수 있습니다.

### 2.2 함수형 프로그래밍 (`Functional Programming`)

서버 코드 전체를 순수 함수형 언어로 쓰지 않더라도, 핵심 원칙을 적용해 멀티스레드 안정성을 크게 높일 수 있습니다.

* **순수 함수 (Pure Function):** 같은 입력이면 항상 같은 출력을 반환하고 외부 상태를 변경(Side Effect)하지 않습니다. 데미지 계산, 확률 판정, 패킷 검증 로직을 순수 함수로 분리하면 **락 없이 병렬 실행**이 가능하고 단위 테스트도 쉬워집니다.
* **불변성 (Immutability):** 설정 테이블, 마스터 데이터(아이템·스킬 스펙), 상태 스냅샷을 생성 후 읽기 전용으로 취급하면 여러 워커 스레드가 동기화 비용 없이 안전하게 공유할 수 있습니다.

### 2.3 암호화(`Cipher`)에서 `SSL/TLS`까지

| 암호화 계층 | 대표 알고리즘 | 핵심 역할 |
| :--- | :--- | :--- |
| **대칭키 암호 (`Symmetric`)** | AES-GCM, ChaCha20 | 같은 키로 암·복호화. 매우 빨라 **실제 대량 데이터/패킷 암호화**에 사용 |
| **비대칭키 암호 (`Asymmetric`)** | RSA, ECDHE (타원곡선) | 공개키/개인키 쌍 사용. 느리지만 사전에 키를 공유하지 않고 **대칭키 교환·전자서명** 수행 |
| **해시 / MAC (`Hash / HMAC`)** | SHA-256, HMAC-SHA256 | 단방향 요약으로 **비밀번호 저장(bcrypt/Argon2) 및 메시지 무결성·위변조 검증** |

* **`SSL` → `TLS` 동작 흐름:** 현재는 구형 SSL(v2/v3) 대신 **TLS 1.2 / 1.3**이 표준입니다. 핸드셰이크 단계에서 ① 서버의 X.509 **인증서(CA 서명)**로 신원을 검증하고, ② **비대칭키(ECDHE)**로 안전한 세션 대칭키를 합의한 뒤, ③ 이후 모든 통신은 **고속 대칭키(AES-GCM 등)**와 무결성 태그로 암호화해 주고받습니다.

### 2.4 설계·테스트 기법 (`Design Pattern`, `TDD`, `DI`)

* **`Design Pattern`:** 서버 아키텍처에서는 패킷/몬스터 할당 GC 비용을 없애는 **Object Pool**, 비동기 I/O 이벤트를 디스패치하는 **Reactor / Proactor**, 상태 전이를 분리하는 **State**, 결합도를 낮추는 **Observer / Pub-Sub** 패턴이 핵심입니다([디자인 패턴 정리](./design-patterns.md) 참고).
* **`TDD` (Test-Driven Development):** **Red(실패하는 테스트 작성) → Green(테스트를 통과하는 최소 코드 구현) → Refactor(중복 제거 및 설계 개선)** 사이클을 반복합니다. 전투 공식, 인벤토리 트랜잭션, 매칭 알고리즘처럼 회귀 버그 치명도가 높은 서버 도메인 로직에 효과적입니다.
* **`Dependency Injection` (의존성 주입, DI):** 클래스가 내부에서 `new SqlPlayerRepository()`처럼 구체 구현을 직접 생성하지 않고, 생성자나 메서드를 통해 `IPlayerRepository` **인터페이스를 외부에서 주입**받습니다. 이를 통해 실전에서는 실제 DB를 쓰고, TDD 단위 테스트에서는 가짜 객체(Mock/Fake)를 넣어 1밀리초 만에 검증할 수 있습니다.

---

## 3. 특징 및 비교

### 3.1 대칭키 vs 비대칭키 암호화 (TLS에서의 역할 분담)

| 구분 | 대칭키 (AES, ChaCha20) | 비대칭키 (RSA, ECDHE) |
| :--- | :--- | :--- |
| **키 구조** | 암호화·복호화 키가 동일 | 공개키(Public)와 개인키(Private) 분리 |
| **연산 속도** | 매우 빠름 (하드웨어 가속 지원) | 상대적으로 느림 |
| **TLS 내 역할** | 핸드셰이크 이후 실제 트래픽 암호화 | 서버 인증서 서명 검증 및 세션 키 교환 |

### 3.2 강한 결합 (직접 생성) vs 의존성 주입 (DI)

| 구분 | 직접 의존 (`new Concrete()`) | 의존성 주입 (`DI`) |
| :--- | :--- | :--- |
| **테스트 용이성** | 실제 DB/외부 API 없이 단위 테스트 불가 | In-Memory Fake/Mock 주입으로 초고속 테스트 |
| **교체 유연성** | DB/캐시 변경 시 호출부 코드까지 수정 | 구현체만 교체해 조립(Composition Root) |
| **주의할 점** | 코드가 짧고 단순할 땐 직관적임 | 과도한 추상화 시 호출 추적 난이도 상승 |

---

## 4. 예제 코드

**순수 함수 + DI + TDD 가능한 구조 (C# 서버 서비스 예시)**

```csharp
// 1) 추상 인터페이스 정의 (DIP / DI 기반)
public interface IInventoryRepository
{
    int GetGold(long playerId);
    void SaveGold(long playerId, int newGold);
}

// 2) 순수 함수로 분리된 도메인 규칙 (부수 효과 없음, 동시성 안전)
public static class ShopCalculator
{
    public static (bool Success, int RemainingGold) TryPurchase(int currentGold, int price)
    {
        if (price < 0 || currentGold < price) return (false, currentGold);
        return (true, currentGold - price);
    }
}

// 3) 의존성 주입(DI)을 통해 테스트와 운영 구현체를 교체 가능한 서비스
public class ShopService
{
    private readonly IInventoryRepository _repo;
    public ShopService(IInventoryRepository repo) => _repo = repo;

    public bool BuyItem(long playerId, int itemPrice)
    {
        int gold = _repo.GetGold(playerId);
        var (ok, remaining) = ShopCalculator.TryPurchase(gold, itemPrice);
        if (!ok) return false;

        _repo.SaveGold(playerId, remaining);
        return true;
    }
}
```

**크래시 덤프 분석 기본 명령 (WinDbg / GDB 참고)**

```bash
# [Linux GDB] 코어 덤프와 실행 파일로 크래시 콜스택 확인
gdb ./game_server ./core.12345
(gdb) bt full          # 전체 스레드/현재 스레드 콜스택 및 지역 변수 출력
(gdb) info threads     # 모든 스레드 상태 확인

# [Windows WinDbg] 미니덤프 자동 분석 및 스레드 스택 확인
!analyze -v            # 예외 코드, 문제 모듈, 콜스택 자동 요약
~* k                   # 모든 스레드 콜스택 나열
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **덤프 파일만 있고 PDB(심볼)가 없는 실수:** 배포한 바이너리를 다시 컴파일하면 새 PDB는 타임스탬프/GUID가 달라져 기존 덤프와 매칭되지 않습니다. 반드시 **릴리스 빌드 시 생성된 바이너리와 심볼을 아카이빙**해야 합니다. 또한 미니덤프(`MiniDumpNormal`)에는 힙 메모리가 빠지므로 필요에 따라 힙 포함 옵션(`MiniDumpWithFullMemory` 등)을 구분해 사용해야 합니다.
* **모든 코드를 100% 불변·순수 함수로 만들려는 집착:** 게임 월드의 수만 개 엔티티 좌표를 매 틱마다 깊은 복사(Deep Copy)로 새 객체로 만들면 메모리 할당과 GC 부하로 서버가 멈춥니다. **계산·규칙·읽기 전용 테이블은 불변/순수 함수**로, **고빈도 상태 갱신 루프는 격리된 샤드 내부 가변 상태**로 다루는 균형이 중요합니다.
* **암호화 자체 구현 금지 ("Don't roll your own crypto"):** AES나 TLS를 직접 구현하면 패딩 오라클, 타이밍 공격 등 치명적 허점이 생깁니다. 반드시 검증된 라이브러리(OpenSSL, BoringSSL, .NET `SslStream`)를 사용하고, 인증서 검증을 우회(`ServerCertificateValidationCallback => true`)하는 코드를 운영에 남기지 말아야 합니다.
* **DI 컨테이너 남용과 핫 패스 성능:** ASP.NET이나 Spring의 리플렉션 기반 DI를 매 프레임 수만 번 생성되는 패킷/몬스터 객체에 걸면 성능이 저하됩니다. DI는 **서버 기동 시 서비스·리포지토리 수명의 조립(Composition Root)**에만 사용하고, 고빈도 데이터 객체는 Object Pool로 관리하세요.

---

## 💡 핵심 정리 (Key Takeaways)

1. **`Dump analysis`**는 라이브 서버 장애를 사후 규명하는 최후의 보루이며, **빌드 시점의 정확한 심볼(`.pdb` / DWARF) 보관**이 성패를 가릅니다.
2. **`Functional Programming`**의 순수 함수와 불변성은 멀티스레드 경합과 테스트 복잡도를 획기적으로 줄여 줍니다.
3. **`Cipher → SSL/TLS`**는 비대칭키 키 교환/인증과 대칭키 고속 암호화를 결합해 네트워크 기밀성·무결성을 보장합니다.
4. **`Design Pattern`·`TDD`·`DI`**는 외부 인프라(DB/네트워크)를 추상화해 서버 핵심 로직을 빠르고 안전하게 검증·확장하게 합니다.

---

## 🔗 참고 자료

- [03. 게임 서버 로드맵 정리](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md)
- [디자인 패턴 & SOLID 원칙](./design-patterns.md)
- [Microsoft Learn: WinDbg 및 크래시 덤프 분석](https://learn.microsoft.com/windows-hardware/drivers/debugger/crash-dump-files)
- [GDB 공식 문서 (Debugging Core Files)](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
