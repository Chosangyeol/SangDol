# 아스텔리아 (Astellia)

> 보스 패턴을 읽고 백·헤드 어택과 카운터로 공략하는 **3D 탑뷰 액션 RPG**
>
> 🏆 **대학 졸업작품 전시회 대상 수상**

<!-- 대표 GIF 또는 스크린샷을 넣어 주세요 -->
<!-- ![메인 이미지](Docs/Images/main.gif) -->

| 🎬 플레이 영상 | 🌐 웹에서 플레이 | 💾 PC 버전 다운로드 |
|:---:|:---:|:---:|
| [YouTube](#) | [itch.io (WebGL)](#) | [GitHub Releases](https://github.com/Chosangyeol/SangDol/releases/latest) |

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 장르 | 3D 탑뷰 액션 RPG |
| 엔진 / 언어 | Unity 2022.3 (URP) / C# |
| 개발 기간 | 2026.03 ~ 2026.10 |
| 개발 인원 | 2인 — **조상열 (클라이언트 개발 전체)**, 최원석 (기획 및 리소스) |
| 플랫폼 | PC, WebGL |
| 주요 패키지 | Cinemachine, Timeline, AI Navigation (NavMesh), Input System, Unity Test Framework |

### 담당 업무
기획과 리소스를 제외한 **게임 클라이언트 개발 전체**를 맡았습니다.

- 플레이어 (이동, 전투, 스킬, 버프, 성흔, 인벤토리, 장비)
- 몬스터 AI (FSM)와 보스 패턴 시스템 (일반, 특수, 카운터, 무력화)
- 필드, 던전 섹터 진행, 씬 전환
- NPC 대화, 퀘스트, 상점, 제작, 강화
- 전체 UI, 오브젝트 풀링, 사운드, 옵션
- PC와 WebGL 빌드, 테스트 자동화

<br>

## 🏗 아키텍처

### 씬 구조: 상주 씬 + 콘텐츠 씬 Additive 로딩

```mermaid
flowchart LR
    Title[Title 씬] -->|Additive 로드| Main
    subgraph Persistent[항상 유지]
        Main[Main 씬<br/>Player · UI · Manager]
    end
    Main -->|SceneChanger<br/>비동기 로드/언로드| Field[필드 씬<br/>Map1-Forest]
    Main --> Dungeon[던전 씬<br/>Circus-corridor / Main-Hall]
```

- 플레이어, UI, 매니저를 담은 `Main` 씬은 계속 유지하고, 필드와 던전 씬만 비동기로 교체합니다.
- `SystemBootstrapper`는 `[RuntimeInitializeOnLoadMethod]`를 사용해 **어떤 씬에서 플레이를 시작해도** `Main` 씬을 자동으로 붙입니다. 그래서 개발 중 테스트 씬에서 바로 실행할 수 있습니다.

### 플레이어: 컴포넌트 조합 구조

```mermaid
classDiagram
    class CharacterModel {
        MonoBehaviour
        Update()에서 하위 시스템 갱신
    }
    CharacterModel *-- C_Stat : 스탯·레벨·재화
    CharacterModel *-- C_SkillSystem : 슬롯·쿨다운·입력 버퍼
    CharacterModel *-- C_Buff : 버프·디버프·면역
    CharacterModel *-- C_Stigma : 성흔(특성) 효과
    CharacterModel *-- C_Inventory : 아이템·소비
    CharacterModel *-- C_Equipment : 장비 스탯
    CharacterModel *-- C_Controller : NavMesh 이동
    C_SkillSystem o-- SkillBase
    SkillBase ..> SkillBaseSO : 데이터 참조
```

`CharacterModel`은 기능별로 나눈 **일반 C# 클래스**를 조합해서 사용합니다. 각 기능을 MonoBehaviour로 만들지 않아 실행 순서를 `CharacterModel.Update()` 한 곳에서 제어합니다.

<br>

## ⚙️ 핵심 구현

### 1. 데이터 기반 스킬 시스템 (차징, 퍼펙트 존, 입력 버퍼)
📄 [`SkillBaseSO.cs`](Assets/02.%20Scripts/Character/Skill/SkillBaseSO.cs) · [`SkillBase.cs`](Assets/02.%20Scripts/Character/Skill/SkillBase.cs) · [`C_SkillSystem.cs`](Assets/02.%20Scripts/Character/C_SkillSystem.cs) · [`PlayerAttackContainer.cs`](Assets/02.%20Scripts/Character/PlayerAttackContainer.cs)

- **데이터와 로직 분리**: 쿨타임, 레벨별 계수, 타격 범위 같은 값은 `SkillBaseSO`(ScriptableObject)에 두고, 실제 동작은 `SkillBase`를 상속한 스킬 클래스가 맡습니다. 기획자가 코드 수정 없이 인스펙터에서 밸런스를 조정할 수 있습니다.
- **차징 스킬**: 누른 시간에 따라 단계(`chargeStageTimes`)를 나누고, 단계마다 **데미지 배율과 타격 범위 배율**을 다르게 적용합니다.
- **퍼펙트 존**: 정해진 시간 구간 안에 키를 떼면 강화된 효과를 냅니다. 게이지 UI에도 구간을 표시합니다.
- **타격 판정**: 애니메이션 이벤트 시점에 스킬 데이터의 형태(Sphere/Box)에 따라 `OverlapSphere`나 `OverlapBox`로 판정합니다. 기즈모로 판정 범위를 에디터에서 바로 확인할 수 있습니다.
- **선입력 버퍼**: 다른 동작 중에 누른 스킬 입력을 짧은 시간 동안 저장했다가, 행동이 가능해지는 순간 자동으로 실행합니다. 차징 스킬은 키를 뗀 입력(Release)까지 함께 버퍼링해서 조작감을 개선했습니다.

### 2. 보스 패턴 시스템 (가중치 랜덤, HP 기믹, 백·헤드 어택, 카운터)
📄 [`BossModel.cs`](Assets/02.%20Scripts/Enemy/BossModel.cs) · [`BossPatternBase.cs`](Assets/02.%20Scripts/Enemy/BossPatternBase.cs)

```mermaid
flowchart TD
    U[Update] --> S{HP 기준 도달한<br/>특수 패턴이 있는가?}
    S -->|Yes| SP[특수 패턴 실행<br/>기믹·컷씬]
    S -->|No| R[사거리 안이고 쿨타임이 끝난<br/>일반 패턴 수집]
    R --> W{후보가 있는가?}
    W -->|Yes| P[가중치 랜덤으로 선택 후 실행]
    W -->|No| C[플레이어 추적]
```

- **일반 패턴**: 쿨타임이 끝나고 사거리 안에 있는 패턴만 후보로 모은 뒤, **가중치(weight) 기반 랜덤**으로 고릅니다. 중간 보스는 직전에 쓴 패턴을 후보에서 빼서 같은 공격이 반복되지 않게 했습니다.
- **특수 패턴**: HP 비율(예: 70%, 40%)에 도달하면 한 번만 실행되는 기믹 패턴을 발동합니다.
- **백·헤드 어택**: 보스의 정면 벡터와 플레이어 방향 벡터의 **내적(Dot)** 으로 공격 방향을 판정합니다.
- **카운터 → 무력화**: 보스가 카운터 가능 상태일 때 **정면에서** 카운터 속성 공격을 맞히면, 진행 중인 패턴을 강제로 끊고 다운 상태로 만듭니다.

### 3. 최종 보스 체스 기믹
📄 [`D1_Chess.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/Special5/D1_Chess.cs) · [`D1_Rook.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/Special5/D1_Rook.cs) · [`D1_FinalBoss.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/D1_FinalBoss.cs)

- 8×8 타일 보드를 만들고, 행 단위로 타일을 열면서 룩이 돌진하는 **제한 시간 생존 기믹**입니다.
- Cinemachine Dolly Cart로 연출을 넣고, 기믹이 끝나면 원래 스테이지로 돌아옵니다.

### 4. 몬스터 AI (유한 상태 머신)
📄 [`StateMachine.cs`](Assets/02.%20Scripts/Enemy/AI/StateMachine.cs) · [`Enemy/AI/`](Assets/02.%20Scripts/Enemy/AI)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Patrol
    Patrol --> Chase : 플레이어 감지
    Chase --> Attack : 공격 사거리 진입
    Attack --> AttackDelay
    AttackDelay --> Chase
    Chase --> Return : 추적 범위 이탈
    Return --> Idle
    Chase --> Die
    Attack --> Die
```

- 상태를 `Enter / Update / Exit` 클래스로 분리해서 상태를 추가하거나 바꾸기 쉽게 만들었습니다.
- 공격 상태에서는 목표를 향해 회전을 마친 뒤에 공격 애니메이션을 재생해서, 엉뚱한 방향으로 공격하는 문제를 막았습니다.

### 5. 던전 섹터 진행 시스템
📄 [`SectorController.cs`](Assets/02.%20Scripts/Enemy/Dungeon/SectorController.cs) · [`ISectorCondition.cs`](Assets/02.%20Scripts/Enemy/Dungeon/Sector/ISectorCondition.cs) · [`DungeonManager.cs`](Assets/02.%20Scripts/Enemy/Dungeon/DungeonManager.cs)

- 던전을 여러 **섹터**로 나누고, 각 섹터의 클리어 조건을 `ISectorCondition` 인터페이스로 추상화했습니다.
  - 구현체: 적 처치(`EnemySector`), 상호작용(`InteractSector`), 이동(`MoveSector`), 중간 보스, 최종 보스
- **순차 모드**(조건을 하나씩 진행)와 **동시 모드**(모든 조건 충족)를 지원합니다.
- 섹터를 클리어하면 Timeline 컷씬 → 문 개방 → 다음 섹터 자동 시작으로 이어집니다. 새 섹터는 **씬에서 오브젝트를 조립하는 것만으로** 만들 수 있습니다.

### 6. 오브젝트 풀링 (글로벌/스테이지 풀 분리)
📄 [`PoolManager.cs`](Assets/02.%20Scripts/System/ObjectPooling/PoolManager.cs) · [`Pool.cs`](Assets/02.%20Scripts/System/ObjectPooling/Pool.cs)

- 공용 이펙트처럼 어디서나 쓰는 오브젝트는 **글로벌 풀**에, 특정 스테이지 전용 오브젝트는 **스테이지 풀**에 둡니다. 스테이지를 이동할 때 스테이지 풀만 정리해서 메모리를 관리합니다.
- 풀 목록은 `PoolingListSO`(ScriptableObject)로 관리합니다.
- 각 풀이 자신이 만든 오브젝트(`owned`)와 반환된 오브젝트(`available`)를 `HashSet`으로 추적해서, **같은 오브젝트가 두 번 반환되거나 다른 풀에 잘못 반환되는 문제**를 막았습니다.

### 7. 버프/디버프 시스템
📄 [`C_Buff.cs`](Assets/02.%20Scripts/Character/C_Buff.cs) · [`BuffBase.cs`](Assets/02.%20Scripts/Character/Buff/BuffBase.cs)

- 스탯 증감, 지속 회복, 독, 기절, 혼란, 면역, 무적을 `BuffBase` 상속 구조로 구현했습니다.
- 같은 버프가 다시 걸리면 **스택을 쌓고 지속시간을 갱신**합니다. 면역 상태에서는 디버프 적용을 무시합니다.

### 8. 이벤트 기반 UI 연동 + CSV 데이터 파이프라인
📄 [`GameEvent.cs`](Assets/02.%20Scripts/System/GameEvent.cs) · [`QuestManager.cs`](Assets/02.%20Scripts/System/QuestManager.cs) · [`DialogManager.cs`](Assets/02.%20Scripts/System/DialogManager.cs)

- 몬스터 처치, 아이템 획득, 스탯 변경 같은 사건을 정적 `Action` 이벤트로 알립니다. 퀘스트와 UI는 이 이벤트를 구독해서 **게임 로직과 UI 사이의 직접 참조를 줄였습니다.**
- NPC 대화, 퀘스트, 상점 데이터는 기획자가 엑셀로 작성하고 CSV로 불러오게 해서, 기획과 개발이 따로 작업할 수 있게 했습니다.

<br>

## 🛠 트러블슈팅

<!-- 실제로 겪은 문제를 기준으로 수정·추가해 주세요 -->

### 풀 오브젝트 중복 반환 문제
- **문제**: 같은 이펙트가 여러 경로에서 반환되어 풀에 중복으로 쌓였고, 하나의 오브젝트가 동시에 두 곳에서 사용되는 버그가 있었습니다.
- **해결**: 풀마다 소유 목록과 반환 목록을 `HashSet`으로 관리하고, 소유하지 않았거나 이미 반환된 오브젝트는 다시 받지 않게 했습니다.

### 중간 보스의 같은 패턴 반복
- **문제**: 가중치 랜덤만 사용하니 같은 공격이 연속으로 나와서 전투가 단조로워졌습니다.
- **해결**: 다른 후보가 있으면 직전에 쓴 패턴을 후보에서 빼서, 패턴이 다양하게 나오도록 바꿨습니다.

### 스킬 입력이 씹히는 문제
- **문제**: 공격이나 회피 동작 중에 누른 스킬 입력이 무시되어 조작감이 답답했습니다.
- **해결**: 입력 버퍼를 넣어서, 행동이 가능해지는 순간 저장된 입력을 실행하게 했습니다.

<br>

## ✅ 품질 관리
- Unity Test Framework로 **EditMode/PlayMode 테스트**를 작성했습니다. 플레이어 이동, 풀 소유권, 퀘스트 보상, 보스 상태 전환, 게임 흐름 회귀 테스트 등을 포함합니다. → [`Assets/Tests`](Assets/Tests)
- 에디터 메뉴에서 바로 실행하는 **WebGL 빌드 스크립트**를 만들어 제출용 빌드를 자동화했습니다. → [`WebSubmissionBuild.cs`](Assets/Editor/WebSubmissionBuild.cs)
- 작업 기록은 [`Docs/DevLogs`](Docs/DevLogs)에 남겼습니다.

### 🤖 AI 도구 활용
- 핵심 시스템(플레이어, 스킬, 보스 패턴, 던전, UI)은 직접 설계하고 구현했습니다.
- 마무리 단계(2026.09 ~ 10)에서는 AI 코딩 에이전트(Codex)를 **버그 재현, 회귀 테스트 작성, 빌드 검증**에 활용했습니다. 에이전트의 작업 규칙은 [`AGENTS.md`](AGENTS.md)에 정의하고, 모든 변경은 직접 검토한 뒤 반영했습니다.

<br>

## 📂 폴더 구조

```
Assets/02. Scripts
├── Character     # 플레이어 (모델, 입력, 스탯, 스킬, 버프, 성흔, 인벤토리)
├── Enemy         # 일반 몬스터 FSM, 보스, 던전/섹터
│   ├── AI
│   ├── Boss      # ElderGolem, Dungeon1 (중간 보스, 최종 보스)
│   └── Dungeon
├── Interact      # NPC, 상호작용 오브젝트, 드랍 아이템
├── Items         # 아이템 데이터(SO)와 런타임 인스턴스
├── System        # 풀링, 퀘스트, 대화, 사운드, 씬 전환, 이벤트
└── UI            # 인벤토리, 스킬 트리, 스탯, 퀘스트, 상점, 제작, 강화
```

<br>

## 💭 회고

<!-- 직접 작성해 주세요. 예시: -->
<!-- - 잘한 점: 데이터(SO, CSV)와 로직을 분리해서 기획자와 병렬로 작업할 수 있었다. -->
<!-- - 아쉬운 점: CharacterModel에 전투와 상호작용 로직이 몰려 클래스가 커졌다. 다음에는 전투 처리를 별도 컴포넌트로 분리하겠다. -->
<!-- - 개선할 점: 몬스터 FSM이 상태를 바꿀 때마다 새 상태 객체를 생성한다. 상태 객체를 미리 만들어 재사용하면 GC 부담을 줄일 수 있다. -->
