<div align="center">

<img src=".github/images/astella_poster.png" alt="Astella 포스터" width="420"/>

# Astella

**보스 패턴을 읽고 백·헤드 어택과 카운터로 공략하는 3D 탑뷰 액션 RPG**

🏆 **제19회 배재대학교 게임공학과 졸업작품 전시회 대상** (2026.10.28)

[💾 PC 버전 다운로드 (GitHub Releases)](https://github.com/Chosangyeol/SangDol/releases/latest)

</div>

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 장르 | 3D 탑뷰 액션 RPG (쿼터뷰, 마우스 클릭 이동) |
| 엔진 / 언어 | Unity 2022.3.62f3 (URP) / C# |
| 개발 기간 | 2026.03 ~ 2026.10 (약 8개월) |
| 개발 인원 | 2인 — **조상열 (클라이언트 개발 전체)**, 최원석 (기획 및 리소스) |
| 플랫폼 | Windows PC (WebGL 빌드 지원) |
| 주요 패키지 | Cinemachine, Timeline, AI Navigation (NavMesh), Input System, Unity Test Framework |
| 규모 | 게임 스크립트 약 200개 (약 22,000줄), 자동화 테스트 217개 |

### 담당 업무
기획과 리소스를 제외한 **게임 클라이언트 개발 전체**를 맡았습니다.

- **플레이어**: 클릭 이동, 4타 기본 공격, 스킬 6종, 아이덴티티(각성), 버프/디버프, 성흔(특성), 인벤토리, 장비
- **전투 AI**: 일반 몬스터 FSM, 보스 패턴 시스템(일반/특수/카운터/무력화), 보스 3종
- **콘텐츠 흐름**: 필드, 던전 섹터 진행, 컷씬(Timeline), 씬 전환
- **NPC 시스템**: 대화, 퀘스트, 상점, 제작, 장비 강화
- **UI**: 인벤토리, 스킬 트리, 스탯, 퀘스트 트래커, 보스 HP, 툴팁, 옵션 등
- **공통 시스템**: 오브젝트 풀링, 사운드, 옵션 저장
- **빌드와 검증**: PC/WebGL 빌드, EditMode/PlayMode 테스트

<br>

## 🎮 게임 소개

숲 필드에서 성장한 뒤, 서커스 던전을 돌파해 최종 보스 **광대(Jester)** 를 쓰러뜨리는 것이 목표입니다.

| 보스 | 위치 | 특징 |
|---|---|---|
| 엘더 골렘 | 숲 필드 (필드 보스) | 공격을 받으면 전투를 시작하는 필드 보스. 바위 창, 투석 등 경고 장판이 있는 범위 패턴 |
| 박쥐 | 서커스 던전 (중간 보스) | 같은 패턴이 연속으로 나오지 않는 패턴 순환 |
| 광대 (Jester) | 서커스 던전 (최종 보스) | HP 구간마다 특수 기믹(야바위, 체스 등)과 컷씬 연출 |

### 조작법

| 키 | 동작 |
|---|---|
| 마우스 우클릭 | 이동 |
| 마우스 좌클릭 | 기본 공격 (4타 콤보) |
| Q / W / E / R / V | 스킬 슬롯 (스킬 트리에서 자유롭게 배치) |
| Space | 이동기 (회피) |
| Z | 아이덴티티 (게이지가 가득 차면 사용) |
| 1 ~ 4 | 소비 아이템 |
| G | 상호작용 (NPC, 포털, 오브젝트) |
| I / K / L / P | 인벤토리 / 스킬 트리 / 퀘스트 / 스탯 |
| ESC | 옵션 |

### 스킬

| 스킬 | 쿨타임 | 특징 |
|---|---|---|
| 진격 : 용조 | 6초 | 지정한 방향으로 돌진하며 공격 |
| 흑룡강림 | 10초 | 도약한 뒤 내려찍는 범위 공격 |
| 화룡신권 | 16초 | **차징 스킬**: 누른 시간에 따라 3단계로 데미지와 범위 증가 |
| 단죄의 선풍 | 22초 | **차징 + 퍼펙트 존**: 2.0 ~ 2.4초 사이에 떼면 강화 공격 |
| 이동기 | 8초 | 회피 |
| 아덴 (아이덴티티) | 30초 | 게이지를 모두 소모해 5초 동안 각성. 연타 후 마무리 일격 |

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
    Main --> Dungeon[던전 씬<br/>Circus-corridor / Circus-Main-Hall]
```

- 플레이어, UI, 매니저를 담은 `Main` 씬은 계속 유지하고, 필드와 던전 씬만 비동기로 교체합니다. 씬을 이동해도 플레이어 상태와 UI를 다시 만들 필요가 없습니다.
- `SystemBootstrapper`는 `[RuntimeInitializeOnLoadMethod]`를 사용해 **어떤 씬에서 플레이를 시작해도** `Main` 씬을 자동으로 붙입니다. 그래서 개발 중에도 테스트 씬에서 바로 실행할 수 있습니다.

### 플레이어: 기능별 하위 시스템 조합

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

`CharacterModel`은 기능별로 나눈 **일반 C# 클래스**를 조합해서 사용합니다. 각 기능을 MonoBehaviour로 만들지 않아서, 갱신 순서를 `CharacterModel.Update()` 한 곳에서 제어할 수 있습니다.

<br>

## ⚙️ 핵심 구현

### 1. 데이터 기반 스킬 시스템 (차징, 퍼펙트 존, 입력 버퍼)
📄 [`SkillBaseSO.cs`](Assets/02.%20Scripts/Character/Skill/SkillBaseSO.cs) · [`SkillBase.cs`](Assets/02.%20Scripts/Character/Skill/SkillBase.cs) · [`C_SkillSystem.cs`](Assets/02.%20Scripts/Character/C_SkillSystem.cs) · [`PlayerAttackContainer.cs`](Assets/02.%20Scripts/Character/PlayerAttackContainer.cs)

- **데이터와 로직 분리**: 쿨타임, 레벨별 데미지 계수, 타격 범위 같은 값은 `SkillBaseSO`(ScriptableObject)에 두고, 실제 동작은 `SkillBase`를 상속한 스킬 클래스가 맡습니다. 기획자가 코드를 고치지 않고 인스펙터에서 밸런스를 조정할 수 있습니다.
- **차징 스킬**: 누른 시간을 단계(`chargeStageTimes`)로 나누고, 단계마다 **데미지 배율과 타격 범위 배율**을 다르게 적용합니다. 예를 들어 화룡신권은 0초, 1초, 2초를 기준으로 3단계입니다.
- **퍼펙트 존**: 정해진 시간 구간 안에 키를 떼면 강화된 효과를 냅니다. 단죄의 선풍은 2.0 ~ 2.4초 구간이며, 차징 게이지 UI에 구간을 표시합니다.
- **타격 판정**: 애니메이션 이벤트 시점에 스킬 데이터의 형태(Sphere/Box)에 따라 `OverlapSphere`나 `OverlapBox`로 판정합니다. 차징 단계 배율도 판정 크기에 반영되고, 기즈모로 에디터에서 범위를 바로 확인할 수 있습니다.
- **선입력 버퍼**: 다른 동작 중에 누른 스킬 입력을 짧은 시간 동안 저장했다가, 행동이 가능해지는 순간 실행합니다. 차징 스킬은 키를 뗀 입력(Release)까지 함께 버퍼링합니다.

```csharp
// C_SkillSystem.UseSkill() — 행동 불가 상태라면 입력을 버리지 않고 버퍼에 저장
if (!_model.canSkill || !_model.canMove)
{
    if (targetSkill != null && targetSkill.canUse)
    {
        bufferedSkill = targetSkill;
        bufferedSlot = slot;
        bufferedTarget = targetPos;
        bufferRemaining = InputBufferDuration;
    }
    return;
}
```

### 2. 보스 패턴 시스템 (가중치 랜덤, HP 기믹, 백·헤드 어택, 카운터)
📄 [`BossModel.cs`](Assets/02.%20Scripts/Enemy/BossModel.cs) · [`BossPatternBase.cs`](Assets/02.%20Scripts/Enemy/Boss/BossPatternBase.cs)

```mermaid
flowchart TD
    U[Update] --> S{HP 기준에 도달한<br/>특수 패턴이 있는가?}
    S -->|Yes| SP[특수 패턴 실행<br/>기믹·컷씬]
    S -->|No| R[사거리 안이고 쿨타임이 끝난<br/>일반 패턴 수집]
    R --> W{후보가 있는가?}
    W -->|Yes| P[가중치 랜덤으로 선택 후 실행]
    W -->|No| C[플레이어 추적]
```

- **일반 패턴**: 쿨타임이 끝나고 사거리 안에 있는 패턴만 후보로 모은 뒤, **가중치(weight) 기반 랜덤**으로 고릅니다. 패턴마다 쿨타임, 가중치, 사거리를 따로 정할 수 있어서 보스마다 다른 리듬을 만들 수 있습니다.
- **특수 패턴**: HP 비율에 도달하면 한 번만 실행되는 기믹 패턴을 발동합니다. 실행 중에는 일반 패턴 선택을 멈춥니다.
- **백·헤드 어택**: 보스의 정면 벡터와 보스→플레이어 방향 벡터의 **내적(Dot)** 으로 공격 방향을 판정합니다. 0.6보다 크면 헤드, -0.6보다 작으면 백입니다.
- **카운터 → 무력화**: 보스가 카운터 가능 상태일 때 머리 위에 이펙트를 띄우고, 이때 **정면에서** 카운터 속성 공격(기본 공격, 아이덴티티)을 맞히면 진행 중인 패턴을 강제로 끊고 4초 동안 다운시킵니다.

```csharp
public int CheckAttackDir()
{
    Vector3 dir = (Target.transform.position - transform.position).normalized;
    float dot = Vector3.Dot(transform.forward, dir);
    if (dot > 0.6f)  return 1; // 헤드
    if (dot < -0.6f) return 2; // 백
    return 0;
}
```

### 3. 최종 보스 체스 기믹
📄 [`D1_Chess.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/Special5/D1_Chess.cs) · [`D1_Rook.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/Special5/D1_Rook.cs) · [`D1_FinalBoss.cs`](Assets/02.%20Scripts/Enemy/Boss/Dungeon1/Final/D1_FinalBoss.cs)

최종 보스의 HP가 일정 비율 아래로 내려가면 8×8 체스판 위에서 진행되는 기믹이 시작됩니다.

1. 무적 상태의 킹이 체스판에 내려오고, 카메라가 체스판 시점으로 전환됩니다.
2. 한 줄씩 길이 열리고, 8칸 중 **무작위 1칸만 비운 채** 룩이 떨어져 돌진합니다. 플레이어는 빈 칸을 찾아 피해야 합니다.
3. 지나온 줄에는 비숍 공격이 이어져서 뒤에 머무를 수 없습니다.
4. 마지막 줄에 나오는 **카운터 가능한 룩**을 카운터로 막으면 킹의 무적이 풀립니다.
5. 제한 시간 안에 킹을 처치하지 못하면 큰 피해를 받습니다.

코루틴으로 단계별 연출과 타이밍을 순서대로 제어했습니다.

### 4. 몬스터 AI (유한 상태 머신)
📄 [`StateMachine.cs`](Assets/02.%20Scripts/Enemy/AI/StateMachine.cs) · [`EnemyModel.cs`](Assets/02.%20Scripts/Enemy/EnemyModel.cs) · [`Enemy/AI/`](Assets/02.%20Scripts/Enemy/AI)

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

- 상태를 `Enter / Update / Exit`를 가진 클래스로 분리해서, 상태를 추가하거나 바꿀 때 다른 상태 코드를 건드리지 않도록 했습니다.
- 공격 상태에서는 목표를 향해 회전을 마친 뒤(5도 이내)에 공격 애니메이션을 재생해서, 엉뚱한 방향으로 공격하는 문제를 막았습니다.
- 추적 범위를 벗어나면 원래 위치로 돌아가서(Return), 몬스터가 맵 전체로 끌려다니지 않게 했습니다.

### 5. 던전 섹터 진행 시스템
📄 [`SectorController.cs`](Assets/02.%20Scripts/Enemy/Dungeon/SectorController.cs) · [`ISectorCondition.cs`](Assets/02.%20Scripts/Enemy/Dungeon/Sector/ISectorCondition.cs) · [`DungeonManager.cs`](Assets/02.%20Scripts/Enemy/Dungeon/DungeonManager.cs)

- 던전을 여러 **섹터**로 나누고, 각 섹터의 클리어 조건을 `ISectorCondition` 인터페이스로 추상화했습니다.
  - 구현체: 적 처치(`EnemySector`), 상호작용(`InteractSector`), 지점 이동(`MoveSector`), 중간 보스(`MiddleBossSector`), 최종 보스(`FinalBossSector`)
- **순차 모드**(조건을 하나씩 진행)와 **동시 모드**(모든 조건을 충족해야 클리어)를 지원합니다.
- 섹터를 클리어하면 Timeline 컷씬 → 문 개방 → 다음 섹터 자동 시작으로 이어집니다. 새 섹터는 **씬에 오브젝트를 배치하고 연결하는 것만으로** 만들 수 있습니다.
- 현재 목표와 진행도(`GetProgressString`)를 퀘스트 트래커 위 던전 목표 UI에 표시합니다.

```csharp
public interface ISectorCondition
{
    string SectorGoal { get; }
    string GetProgressString();
    bool IsSatisfied { get; }
    void OnConditionStart();
}
```

### 6. 오브젝트 풀링 (글로벌/스테이지 풀 분리)
📄 [`PoolManager.cs`](Assets/02.%20Scripts/System/ObjectPooling/PoolManager.cs) · [`Pool.cs`](Assets/02.%20Scripts/System/ObjectPooling/Pool.cs)

- 공용 이펙트처럼 어디서나 쓰는 오브젝트는 **글로벌 풀**에, 특정 스테이지에서만 쓰는 오브젝트는 **스테이지 풀**에 둡니다. 스테이지를 이동할 때 스테이지 풀만 정리해서 메모리를 관리합니다.
- 풀 목록은 `PoolingListSO`(ScriptableObject)로 관리해서, 스테이지마다 미리 만들어 둘 오브젝트와 개수를 데이터로 정합니다.
- 각 풀이 자신이 만든 오브젝트(`owned`)와 반환된 오브젝트(`available`)를 `HashSet`으로 추적해서, **같은 오브젝트가 두 번 반환되거나 다른 풀에 잘못 반환되는 문제**를 막았습니다.

### 7. 버프/디버프 시스템
📄 [`C_Buff.cs`](Assets/02.%20Scripts/Character/C_Buff.cs) · [`BuffBase.cs`](Assets/02.%20Scripts/Character/Buff/BuffBase.cs)

- 스탯 증감, 지속 회복, 독, 기절, 혼란, 면역, 무적, 아이덴티티를 `BuffBase` 상속 구조로 구현했습니다. 새 효과는 `OnEnable / OnDisable`만 구현하면 추가할 수 있습니다.
- 같은 버프가 다시 걸리면 **스택을 쌓고 지속시간을 갱신**합니다. 면역 상태에서는 디버프를 무시합니다.
- 버프 정보(아이콘, 설명, 최대 스택)는 `BuffSO`로 관리하고, 버프 목록 UI와 툴팁에 표시합니다.

### 8. 이벤트 기반 UI 연동 + CSV 데이터 파이프라인
📄 [`GameEvent.cs`](Assets/02.%20Scripts/System/GameEvent.cs) · [`QuestManager.cs`](Assets/02.%20Scripts/System/QuestManager.cs) · [`DialogManager.cs`](Assets/02.%20Scripts/System/DialogManager.cs)

- 몬스터 처치, 아이템 획득, NPC 대화, 스탯 변경 같은 사건을 정적 `Action` 이벤트로 알립니다. 퀘스트와 UI는 이 이벤트를 구독해서 **게임 로직과 UI 사이의 직접 참조를 줄였습니다.**
- NPC 대화, 퀘스트, 상점 데이터는 기획자가 엑셀로 작성하고 CSV로 불러오게 해서, 기획과 개발이 따로 작업할 수 있게 했습니다.
- 아이템 데이터는 에디터 메뉴에서 CSV를 읽어 ScriptableObject를 자동으로 만들거나 갱신합니다.

<br>

## 🛠 트러블슈팅

### 풀 오브젝트 중복 반환 문제
- **문제**: 같은 이펙트가 여러 경로(지속시간 종료, 스테이지 정리 등)에서 반환되어 풀에 중복으로 쌓였고, 하나의 오브젝트가 동시에 두 곳에서 사용되는 버그가 생겼습니다.
- **원인**: 풀이 `Stack`만 사용해서, 이미 반환된 오브젝트인지 다른 풀의 오브젝트인지 구분하지 못했습니다.
- **해결**: 풀마다 소유 목록(`owned`)과 반환 목록(`available`)을 `HashSet`으로 관리하고, 소유하지 않았거나 이미 반환된 오브젝트는 받지 않게 했습니다. 이 동작은 풀 소유권 테스트로 검증했습니다.

### 중간 보스의 같은 패턴 반복
- **문제**: 가중치 랜덤만 사용하니 같은 공격이 연속으로 나와서 전투가 단조로워졌습니다.
- **해결**: 다른 후보가 있으면 직전에 쓴 패턴을 후보에서 빼서, 패턴이 다양하게 나오도록 바꿨습니다.

### 스킬 입력이 씹히는 문제
- **문제**: 공격이나 회피 동작 중에 누른 스킬 입력이 무시되어 조작감이 답답했습니다.
- **해결**: 입력 버퍼를 넣어서, 행동이 가능해지는 순간 저장된 입력을 실행하게 했습니다. 차징 스킬은 버퍼에 있는 동안 키를 떼도 그 입력까지 이어서 처리합니다.

<br>

## ✅ 품질 관리
- Unity Test Framework로 **EditMode 테스트 118개, PlayMode 테스트 99개**를 작성했습니다. 플레이어 이동, 풀 소유권, 퀘스트 보상, 스킬 쿨다운, 보스 상태 전환, 게임 흐름 회귀 테스트 등을 포함합니다. → [`Assets/Tests`](Assets/Tests)
- 에디터 메뉴에서 바로 실행하는 **WebGL 빌드 스크립트**를 만들어 제출용 빌드를 자동화했습니다. → [`WebSubmissionBuild.cs`](Assets/Editor/WebSubmissionBuild.cs)

### 🤖 AI 도구 활용
- 핵심 시스템(플레이어, 스킬, 보스 패턴, 던전, UI)은 직접 설계하고 구현했습니다.
- 마무리 단계(2026.09 ~ 10)에는 AI 코딩 에이전트(Codex)를 **버그 재현, 회귀 테스트 작성, 빌드 검증**에 활용했습니다. 에이전트의 작업 규칙은 [`AGENTS.md`](AGENTS.md)에 정의했고, 모든 변경은 직접 검토한 뒤 반영했습니다.

<br>

## 💾 실행 방법
1. [Releases](https://github.com/Chosangyeol/SangDol/releases/latest)에서 `Astella.zip`을 내려받습니다.
2. 압축을 모두 풀고 실행 파일(`.exe`)을 실행합니다. 같은 폴더의 `_Data` 폴더와 `UnityPlayer.dll`이 함께 있어야 실행됩니다.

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
- **잘한 점**: 스킬, 아이템, 풀 목록, 대화, 퀘스트 데이터를 ScriptableObject와 CSV로 분리해서, 기획자가 코드 수정 없이 밸런스와 콘텐츠를 조정할 수 있었습니다. 2인 팀에서 기획과 개발을 동시에 진행할 수 있었던 핵심이었습니다.
- **아쉬운 점**: `CharacterModel`에 전투, 상호작용, 이펙트 처리가 몰려 클래스가 커졌습니다. 다음에는 전투 처리와 상호작용을 별도 컴포넌트로 분리하겠습니다.
- **개선할 점**: 몬스터 FSM이 상태를 바꿀 때마다 새 상태 객체를 생성합니다. 상태 객체를 미리 만들어 재사용하면 GC 부담을 줄일 수 있습니다.
