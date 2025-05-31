<html>
<body>
<!--StartFragment--><hr>
<h2>1. 구조 요약</h2>
<pre><code class="language-jsx">GameFlowManager (Singleton, Facade)
├── SceneController (Singleton, Facade)
│
├── StageGameManager (SRP)
│   ├── StageClearCondition (SRP) → 시간, z좌표 판단. 인스펙터에서 설정 가능
│   ├── ISkillDescriptionProvider (SRP) → 스테이지별 스킬 설명 제공
│   ├── CurrentStageSkillInfo (SRP) → UI 접근용 데이터
│   └── StageUIController 호출 → 시간, 스킬 상태, 클리어/오버 UI 갱신
│
├── Skill
│   ├── Core
│   │   ├── ISkill (Strategy, OCP) → 스킬 실행 전략 인터페이스
│   │   └── SkillExecutionContext (DIP) → 컨텍스트 전달 객체
│   │
│   └── StageSkill
│       ├── GlideSkill (Command, OCP) → Stage2 전용 스킬
│       └── TimeStopSkill (Command, OCP) → Stage3 전용 스킬
│
├── PlayerInputReader (SRP)
│
├── PlayerController (SRP, Event Publisher)
│   ├── MovementController (SRP)
│   ├── AttackController (SRP, Event Publisher)
│   │   └── CombatEventChannel.RaiseAttack()
│   ├── AnimationController (SRP)
│   └── SkillController (SRP, Strategy, Event Dispatcher)
│        ├── ISkill.Execute() (Command) → SkillEvent 발행
│        └── PlayerController가 SkillEvent 수신 → 각 하위 컨트롤러로 위임
│
├── EnemyController (SRP, Event Publisher)
│   ├── MovementController (SRP)
│   └── AnimationController (SRP)
│        └── OnCollision → CollisionEventChannel.RaisePlayerHit()
│
├── DialoguePlayer (SRP)
│   ├── DialogueLoader (SRP, Factory Method) → JSON 파싱 및 DialogueData 생성 (Model)
│   ├── DialogueState (SRP, State Pattern) → 대사 큐 및 진행 상태 관리 (Model)
│   └── DialogueUIController (SRP, MVC View) → 화자/텍스트 출력 UI 제어
│
├── CombatEventHandler (Observer, SRP)
│   └── OnAttack 이벤트 수신 → EnemyController.TakeDamage()
│
├── CollisionEventHandler (Observer, SRP)
│   └── OnPlayerHit 이벤트 수신 → PlayerController.ApplySlow()
│
└── CameraController (Singleton, SRP)
    └── PlayerInputReader.LookInput 기반 회전 처리
</code></pre>
<h2>2. 사용된 디자인 패턴 및 예시 코드</h2>
<h3>1. SRP (Single Responsibility Principle)</h3>
<p>&lt;aside&gt;
👉</p>
<p>단일 책임 원칙으로 클래스가 오직 하나의 책임 (역할)을 가져야한다. 따라서 클래스는 한 가지의 명확한 기능만을 담당한다.</p>
<p><strong>선정 이유:</strong></p>
<ul>
<li>프로젝트 초기에 <code>ThirdPersonController</code>나 <code>GameManager</code> 가 다양한 책임을 동시에 수행하던 구조는 디버깅 시 영향 범위가 넓고 테스트가 어렵다는 문제가 있었다.</li>
<li>각 클래스에 하나의 책임만을 부여함으로써 기능 단위의 교체·수정이 쉬운 구조를 지향하였고, 특히 입력 처리, 이동, 애니메이션, 공격 등은 각기 별도의 컨트롤러로 나누어 개발하였다.</li>
<li>SRP 적용을 통해 테스트 단위를 최소화하고, 기능 간 의존성을 효과적으로 분리하고자 하였다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p><strong>A. PlayerController.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L13-L38">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/PlayerController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li>
<p><strong>역할</strong>: 외부로부터 입력을 전달받아 하위 컨트롤러로 분배한다. 이 클래스는 <code>MovementController</code>, <code>AttackController</code>, <code>AnimationController</code>, <code>SkillController</code> 등 하위 기능을 조정하지만, 직접 기능을 수행하지 않기 때문에 단일 책임을 갖고 있다.</p>
<p><code>SkillEvent</code>를 수신하여 해당 이벤트를 해석하고 알맞은 하위 컨트롤러로 위임한다.</p>
</li>
</ul>
<blockquote>
<p><strong>B. StageGameManager.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/StageGameManager.cs#L40-L51">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/StageGameManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: 스테이지 내부의 고정 조건을 설정하고 게임 상태(시간, 클리어 조건 등)를 감시하며, UI 갱신 요청을 통합적으로 관리한다.</li>
</ul>
<blockquote>
<p><strong>C. CameraController.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Camera/CameraController.cs#L24-L39">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Camera/CameraController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: 플레이어 추적 기능을 전역적으로 제공하며, 씬 내에 하나만 존재하는 방식으로 구성되었다. 시점 회전 이외에는 다른 역할을 책임지고 있지 않기 때문에 SRP 디자인 패턴을 만족한다.</li>
</ul>
<h3>2. DIP (Dependency Inversion Principle)</h3>
<p>&lt;aside&gt;
👉</p>
<p>의존성 역전 원칙으로 상위 모듈은 하위 모듈에 의존해서는 안된다는 법칙이다. 따라서 상위 계층이 하위 계층으로부터 독립되게 할 수 있다.</p>
<p><strong>선정 이유:</strong></p>
<ul>
<li><code>PlayerController</code> , <code>SkillController</code> 는 <code>ISkill</code> 인터페이스에만 의존하도록 구성되어 있어, 스킬의 세부 구현이 변경되더라도 로직 수정 없이 그대로 동작할 수 있다.</li>
<li>결합도 감소와 의존 방향 역전을 통해 스테이지 구성 및 스킬 시스템을 유연하게 확장하고자 한다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p><strong>A. SkillController.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/Controller/SkillController.cs#L5-L38">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/Controller/SkillController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: <code>ISkill</code> 전략 객체를 실행하여 <code>SkillEvent</code>를 생성한다. 실행된 스킬 효과는 PlayerController를 통해 분배되며, 직접 타 컨트롤러를 호출하지 않는다. 따라서 새로운 스킬을 추가하더라도 SkillController를 수정할 필요가 없다.</li>
</ul>
<blockquote>
<p><strong>B. PlayerController.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L45-L48">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/PlayerController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li>역할: <code>PlayerContoller</code>는 <code>SkillController</code>에게 <code>ISkill</code>만 넘긴다. 따라서 <code>PlayerController</code>는 구현체가 뭔지 알 필요가 없으며 하위 모듈에 의존할 필요도 없다. 이 관계 (<em>PlayerController와 SkillController</em>)에서 둘 다 <code>ISkill</code> 추상 인터페이스만 알고 있다.</li>
</ul>
<blockquote>
<p><strong>UML Diagram — Skill &amp; Player Control의 상호작용</strong></p>
</blockquote>
<p><img src="attachment:b578e7a0-1d44-4e7e-9d5f-2967450fc22f:Screenshot_2025-05-24_at_1.37.14_PM.png" alt="Screenshot 2025-05-24 at 1.37.14 PM.png"></p>
<h3>3. OCP (Open-Closed Principle) with Strategy</h3>
<p>&lt;aside&gt;
👉</p>
<p>소프트웨어 요소는 확장시 열려 있어야 하며, 변경시 닫혀 있어야 한다. 즉, 기존 코드를 변경하지 않더라도 새로운 기능을 확장하는 것이 가능해야 한다. 따라서 인터페이스나 추상 클래스를 사용해 기본 동작을 정의하고, 구체 구현을 외부에서 주입하거나 교체할 수 있게 설계해야 한다.</p>
<p><strong>선정 이유:</strong></p>
<ul>
<li>스킬 동작은 스테이지에 따라 달라질 수 있는 유연한 행동이다. 이들을 조건문이 아닌 객체 단위로 분리함으로써 기존 로직을 수정하지 않고 새로운 전략을 도입할 수 있도록 설계해야 했다.</li>
<li><code>ISkill</code> 인터페이스와 이를 구현하는 <code>GlideSkill</code>, <code>TimeStopSkill</code> 등은 런타임에서 주입되며, <code>SkillController</code>는 이 전략들을 실행만 담당한다. 이를 통해 필요 시 새 스킬을 쉽게 도입할 수 있을 것으로 기대된다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p><strong>A. ISkill.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Skill/ISkill.cs">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Skill/ISkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<blockquote>
<p><strong>B. GlideSkill/TimeStopSkill.cs</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/GlideSkill.cs#L4-L11">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/Skill/StageSkill/GlideSkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/TimeStopSkill.cs#L5-L12">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/Skill/StageSkill/TimeStopSkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li>역할: <code>ISkill</code>은 기능을 정의하는 추상 규약으로, <code>GlideSkill</code> 혹은 <code>TimeStopSkill</code>은 그 규약을 따르는 독립적인 확장 구현체로 어떤 스킬이든 <code>Iskill</code> 인터페이스만 구현하면 상위 계층의 <code>SkillController</code>에서는 무조건 <code>.Execute(context)</code>만 호출한다.</li>
</ul>
<h3>4. Singleton</h3>
<p>&lt;aside&gt;
👉</p>
<p>클래스의 인스턴스를 오직 하나만 생성하도록 보장하고 전역적으로 접근할 수 있는 단일 진입점을 제공하는 패턴이다. 게임의 전역 상태를 관리하는데 필요로 하는 디자인 패턴이며 씬(scene)이 바뀌어도 유지되어야 하는 게임 내 시스템을 관리하는 데 필수 요소이다.
<strong>선정 이유:</strong></p>
<ul>
<li><code>GameFlowManager</code>, <code>SceneController</code>, <code>CameraController</code>와 같은 클래스는 게임 전체에서 하나의 흐름과 상태를 관리하기 위해 단일 인스턴스로 유지될 필요가 있다. 이들은 서로 다른 UI나 Stage에서 접근되며, 각기 다른 로직 간에 상태 일관성을 유지하는 것이 중요한 요소이다.</li>
<li>따라서 명시적으로 인스턴스를 제한하고, 전역에서 통일된 인터페이스로 접근할 수 있도록 Singleton 패턴을 적용함으로써 상태 일관성을 유지하고자 하였다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p><strong>A. GameFlowManager</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L9-L19">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/GameFlowManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: 스테이지 흐름 초기화, 클리어 판정 이후 처리, 게임 결과 저장, 씬 전환 요청 등을 수행하는 상위 조율자이다. 외부 시스템과 내부 컴포넌트 간의 중재자 역할을 하며, 흐름 제어 외의 책임을 갖지 않도록 설계되었다.</li>
</ul>
<blockquote>
<p><strong>B. SceneController</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/SceneController.cs#L11-L21">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/SceneController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: <code>Loadscene()</code>을 통해 전역에서 씬 전환과 대화 ID 전달 등을 캡슐화하며, 외부에서는 간단한 API로 접근 가능하게 구성되었다. 씬 로딩 로직을 통합하여 반복 코드 제거 및 전역 상태 유지에 기여한다.</li>
</ul>
<blockquote>
<p><strong>UML Diagram — Singleton을 통한 전역적인 시스템 상태 관리</strong></p>
</blockquote>
<p><img src="attachment:d6fc8ba4-059f-4641-98ca-1d82eec2a0ad:Screenshot_2025-05-24_at_9.32.04_PM.png" alt="Screenshot 2025-05-24 at 9.32.04 PM.png"></p>
<h3>5. Facade</h3>
<p>&lt;aside&gt;
👉</p>
<p>복잡한 서브시스템에 대한 단순한 인터페이스를 제공하는 디자인 패턴으로 복잡한 로직을 모르더라도 객체만을 통해 필요한 작업을 쉽게 처리할 수 있는 장점이 있다.
<strong>선정 이유:</strong></p>
<ul>
<li>게임 흐름 제어와 씬 전환에 관련된 로직이 여러 컴포넌트에 흩어져 있어, 기능 확장이나 유지보수 시 진입 지점이 불명확하고 로직 변경이 어려웠다. 이러한 문제를 해결하기 위해 Facade 패턴을 도입하였다.</li>
<li><code>GameFlowManager</code>는 복잡한 내부 흐름을 단순한 메서드 호출로 추상화하여, 외부 컴포넌트가 로직을 신경 쓰지 않고도 핵심 동작을 유발할 수 있게 하고자 하였다.</li>
<li>UI 버튼 및 게임 이벤트 핸들링에 있어 단일 진입점을 제공하는 구조는 향후 확장 및 변경에도 유연하게 대응할 수 있는 기반이 된다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p>A. <strong>GameFlowManager</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L21-L25">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/GameFlowManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: 외부에서는 <code>GameFlowManager.Instance.StartNewGame()</code> 으로 손쉽게 접근 가능하지만 내부에는 저장 데이터 초기화, 대화 아이디 저장, 다음 씬 이름 저장 등 복잡한 서브시스템을 캡슐화 하여 단일 메서드로 감쌌다.</li>
</ul>
<h3>6. Observer</h3>
<p>&lt;aside&gt;
👉</p>
<p>어떠한 객체의 상태 변화가 생겼을 때 그것을 수신(subscribe)하고 있는 다른 객체들에게 자동으로 알리는 디자인 패턴이다. 대표적으로 이벤트 발행자와 수신자로 이루어져있다.
<strong>선정 이유:</strong></p>
<ul>
<li>공격, 충돌 등 게임 내 이벤트가 발생할 때 직접적인 컴포넌트 참조를 통해 처리를 수행하면, 오브젝트 간 결합도가 높아지고 순환적인 의존성도 발생할 수 있다.</li>
<li><code>CombatEventChannel</code>과 <code>CollisionEventChannel</code>을 통해 이벤트를 발행하고, <code>CombatEventHandler</code>, <code>CollisionEventHandler</code>가 이를 수신하는 구조를 통해 객체 간 결합을 제거하고 이벤트 흐름을 명확하게 분리하고자 하였다.</li>
<li>이벤트 기반 시스템을 미리 구축해둠으로써 추후 새로운 반응 로직을 추가할 때 기존 코드 수정 없이 대응할 수 있는 확장성을 확보하였다.
&lt;/aside&gt;</li>
</ul>
<blockquote>
<p><strong>A. CombatEventHandler</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CombatEvent/CombatEventHandler.cs#L7-L17">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/CombatEvent/CombatEventHandler.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: <code>CombatEventChannel</code>로부터 공격 이벤트를 수신하고, 대상에 대해 데미지를 적용한다. <code>OnEnable()</code>에서 구독하고 <code>OnDisable()</code>에서 구독 해제하는 구조로 Attack 이벤트가 발생했을 때 <code>HandleAttack</code>이 실행된다. 여기서 Channel은 발행자와 수신자의 중간자 역할을 한다.</li>
</ul>
<blockquote>
<p><strong>B. CollisionEventHandler</strong></p>
</blockquote>
<p><a href="https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CollisionEvent/CollisionEventHandler.cs#L7-L17">team-project-for-2025-spring-swpp-team-09/Assets/Scripts/CollisionEvent/CollisionEventHandler.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09</a></p>
<ul>
<li><strong>역할</strong>: <code>CollisionEventChannel</code>로부터 충돌 이벤트를 수신하고, 해당 충돌체가 플레이어인 경우 감속 효과를 적용한다. <code>EnemyController</code>로부터 발행한 이벤트 (플레이어 충돌)가 Channel을 통해 수신되면 <code>HandlePlayerHit</code>이 실행된다. 여기서도 Channel은 발행자와 수신자의 중간자 역할을 한다.</li>
</ul>
<blockquote>
<p>UML Diagram — Observer (Event)를 통한 Enemy와 Player간의 상호작용</p>
</blockquote>
<p><img src="attachment:0e0ef454-83cb-4604-b087-a3e3ab2d8fb0:Screenshot_2025-05-24_at_1.36.47_PM.png" alt="Screenshot 2025-05-24 at 1.36.47 PM.png"></p>
<h2>3. Design Pattern 적용 — 기존 vs 수정 사항</h2>
<h2>1. GameFlowManager 도입에 따른 게임 흐름 제어 통합</h2>
<h3>기존 문제점</h3>
<p><code>StartMenuUI</code>, <code>GameManager</code> 등 여러 컴포넌트에서 게임 흐름을 직접 제어하고 있었으며, 게임 시작, 이어하기, 스테이지 입장 및 클리어, 종료 등의 로직이 분산되어 있어 관리가 어렵고 코드 중복이 발생하고 있었다.</p>
<h3>수정 사항</h3>
<p>전역 게임 흐름을 단일 진입점에서 통제할 수 있도록 <code>GameFlowManager</code>를 도입하였고, 씬 전환 책임은 <code>SceneController</code>에 위임하였다. 이에 따라 게임의 주요 단계(새 게임, 이어하기, 스테이지 입장 및 클리어 등)는 <code>GameFlowManager</code>를 통해 일관되게 처리되도록 하였다.</p>
<hr>
<h2>2. Scene 전환 책임의 중앙화</h2>
<h3>기존 문제점</h3>
<p><code>StartMenuUI</code>, <code>StageSelectUI</code> 등에서 직접 <code>SceneManager.LoadScene()</code>을 호출하여 씬 전환 로직이 UI 레이어에 분산되어 있었고, 흐름 추적과 유지보수가 어려웠다.</p>
<h3>수정 사항</h3>
<p><code>SceneController</code>를 도입하여 씬 전환 책임을 단일 클래스로 집중시켰다. 이후 모든 씬 전환은 <code>SceneController</code>의 API를 통해 이루어지며, <code>GameFlowManager</code>는 게임 흐름에 따라 <code>SceneController</code>에 씬 전환을 지시하도록 구성하였다.</p>
<hr>
<h2>3. GameManager 구조 일반화 및 클리어 조건 전략 분리</h2>
<h3>기존 문제점</h3>
<p><code>GameManager</code>에 스테이지 1 전용 클리어 조건과 UI 처리, 게임 승리 판단 로직이 하드코딩되어 있어, 스테이지가 추가될 때마다 수정이 필요하고 재사용성이 낮았다.</p>
<h3>수정 사항</h3>
<p>공통적으로 사용할 수 있는 <code>StageGameManager</code> 클래스를 도입하였고, 스테이지별 클리어 조건은 <code>StageClearCondition</code> 객체로 외부 주입되도록 변경하였다. 클리어 판단 후에는 <code>GameFlowManager</code>에 결과를 전달하며, UI 갱신은 <code>StageUIController</code>가 담당하도록 분리할 예정이다.</p>
<hr>
<h2>4. 스토리 컷씬 시스템 구조화</h2>
<h3>기존 문제점</h3>
<p><code>CutscenePlayer</code>, <code>StorySceneLoader</code> 등의 구성 요소가 임시적으로 구현되어 있었고, 대사 출력과 씬 전환이 혼합되어 있어 단일 책임 원칙(SRP)을 위배하고 있었다.</p>
<h3>수정 사항</h3>
<p><code>DialoguePlayer</code>를 중심으로 컨트롤러, 모델, 뷰를 분리하여 구조화하였다. 모델은 <code>DialogueData</code>, <code>DialogueLine</code>, <code>DialogueLoader</code>, <code>DialogueState</code>로 구성하였고, 뷰는 <code>DialogueUIController</code>로 분리하였다. 씬 전환은 <code>SceneController.LoadDialogueThenScene()</code>을 통해 일관되게 처리하며, <code>StorySceneLoader</code>는 제거하였다.</p>
<hr>
<h2>5. ThirdPersonController 분리 및 모듈화</h2>
<h3>기존 문제점</h3>
<p><code>ThirdPersonController</code>에 이동, 회전, 점프, 공격, 카메라 제어 등 모든 로직이 집중되어 있어 코드가 복잡하고 유지보수가 어려웠으며, <code>StarterAssetsInputs</code>에 의존하고 있었다.</p>
<h3>수정 사항</h3>
<p><code>PlayerController</code>를 중심으로 각 기능을 모듈화하고, 입력 처리와 기능 실행을 분리하였다. <code>MovementController</code>, <code>AnimationController</code>, <code>AttackController</code> 등으로 세분화하여 단일 책임 원칙을 적용하였으며, 카메라 제어는 <code>CameraController</code>로 분리하였다. 입력 처리는 <code>PlayerInputReader</code>를 통해 통합하였고, 전투 및 충돌 이벤트는 <code>CombatEventChannel</code>과 <code>CombatEventHandler</code> ,  <code>CollisionEventChannel</code> 과  <code>CollisionEventHandler</code>를 통해 간접적으로 처리하도록 개선하였다.</p>
<hr>
<h2>주요 변경 요약</h2>

항목 | 기존 | 개선
-- | -- | --
씬 전환 처리 | UI가 직접 SceneManager.LoadScene() 호출 | SceneController로 일원화, GameFlowManager를 통해 간접 호출
GameManager 구조 | 스테이지별 개별 스크립트, 클리어 조건 하드코딩 | StageGameManager + StageClearCondition 필드 주입
스토리 씬 시스템 | StorySceneLoader 사용 | SceneController로 통합, StorySceneLoader 삭제
게임 흐름 제어 | 흩어져 있음 | GameFlowManager 추가 → 전체 흐름 중앙 통제
플레이어 컨트롤 | ThirdPersonController에 모든 로직 집중 | PlayerController 중심 + 하위 컨트롤러 (Movement, Animation, Attack)로 분리
카메라 제어 | ThirdPersonController 내부에서 처리 | CameraController로 분리하여 독립 제어
입력 처리 | Starter Assets의 PlayerInput 사용 | PlayerInputReader로 별도 구성 → 입력 로직과 기능 분리
이벤트 처리 | 직접 호출 방식 | CombatEventChannel , CollisionEventChannel 도입으로 Event 기반 공격/충돌 처리


<!-- notionvc: 359df1f6-fb79-40cd-b9b9-02ea20de46b7 --><!--EndFragment-->
</body>
</html>---

## 1. 구조 요약

```jsx
GameFlowManager (Singleton, Facade)
├── SceneController (Singleton, Facade)
│
├── StageGameManager (SRP)
│   ├── StageClearCondition (SRP) → 시간, z좌표 판단. 인스펙터에서 설정 가능
│   ├── ISkillDescriptionProvider (SRP) → 스테이지별 스킬 설명 제공
│   ├── CurrentStageSkillInfo (SRP) → UI 접근용 데이터
│   └── StageUIController 호출 → 시간, 스킬 상태, 클리어/오버 UI 갱신
│
├── Skill
│   ├── Core
│   │   ├── ISkill (Strategy, OCP) → 스킬 실행 전략 인터페이스
│   │   └── SkillExecutionContext (DIP) → 컨텍스트 전달 객체
│   │
│   └── StageSkill
│       ├── GlideSkill (Command, OCP) → Stage2 전용 스킬
│       └── TimeStopSkill (Command, OCP) → Stage3 전용 스킬
│
├── PlayerInputReader (SRP)
│
├── PlayerController (SRP, Event Publisher)
│   ├── MovementController (SRP)
│   ├── AttackController (SRP, Event Publisher)
│   │   └── CombatEventChannel.RaiseAttack()
│   ├── AnimationController (SRP)
│   └── SkillController (SRP, Strategy, Event Dispatcher)
│        ├── ISkill.Execute() (Command) → SkillEvent 발행
│        └── PlayerController가 SkillEvent 수신 → 각 하위 컨트롤러로 위임
│
├── EnemyController (SRP, Event Publisher)
│   ├── MovementController (SRP)
│   └── AnimationController (SRP)
│        └── OnCollision → CollisionEventChannel.RaisePlayerHit()
│
├── DialoguePlayer (SRP)
│   ├── DialogueLoader (SRP, Factory Method) → JSON 파싱 및 DialogueData 생성 (Model)
│   ├── DialogueState (SRP, State Pattern) → 대사 큐 및 진행 상태 관리 (Model)
│   └── DialogueUIController (SRP, MVC View) → 화자/텍스트 출력 UI 제어
│
├── CombatEventHandler (Observer, SRP)
│   └── OnAttack 이벤트 수신 → EnemyController.TakeDamage()
│
├── CollisionEventHandler (Observer, SRP)
│   └── OnPlayerHit 이벤트 수신 → PlayerController.ApplySlow()
│
└── CameraController (Singleton, SRP)
    └── PlayerInputReader.LookInput 기반 회전 처리
```

## 2. 사용된 디자인 패턴 및 예시 코드

### 1. SRP (Single Responsibility Principle)

<aside>
👉

단일 책임 원칙으로 클래스가 오직 하나의 책임 (역할)을 가져야한다. 따라서 클래스는 한 가지의 명확한 기능만을 담당한다. 

**선정 이유:**

- 프로젝트 초기에 `ThirdPersonController`나 `GameManager` 가 다양한 책임을 동시에 수행하던 구조는 디버깅 시 영향 범위가 넓고 테스트가 어렵다는 문제가 있었다.
- 각 클래스에 하나의 책임만을 부여함으로써 기능 단위의 교체·수정이 쉬운 구조를 지향하였고, 특히 입력 처리, 이동, 애니메이션, 공격 등은 각기 별도의 컨트롤러로 나누어 개발하였다.
- SRP 적용을 통해 테스트 단위를 최소화하고, 기능 간 의존성을 효과적으로 분리하고자 하였다.
</aside>

> **A. PlayerController.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/PlayerController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L13-L38)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L13-L38)

- **역할**: 외부로부터 입력을 전달받아 하위 컨트롤러로 분배한다. 이 클래스는 `MovementController`, `AttackController`, `AnimationController`, `SkillController` 등 하위 기능을 조정하지만, 직접 기능을 수행하지 않기 때문에 단일 책임을 갖고 있다.
    
    `SkillEvent`를 수신하여 해당 이벤트를 해석하고 알맞은 하위 컨트롤러로 위임한다.
    

> **B. StageGameManager.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/StageGameManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/StageGameManager.cs#L40-L51)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/StageGameManager.cs#L40-L51)

- **역할**: 스테이지 내부의 고정 조건을 설정하고 게임 상태(시간, 클리어 조건 등)를 감시하며, UI 갱신 요청을 통합적으로 관리한다.

> **C. CameraController.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Camera/CameraController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Camera/CameraController.cs#L24-L39)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Camera/CameraController.cs#L24-L39)

- **역할**: 플레이어 추적 기능을 전역적으로 제공하며, 씬 내에 하나만 존재하는 방식으로 구성되었다. 시점 회전 이외에는 다른 역할을 책임지고 있지 않기 때문에 SRP 디자인 패턴을 만족한다.

### 2. DIP (Dependency Inversion Principle)

<aside>
👉

의존성 역전 원칙으로 상위 모듈은 하위 모듈에 의존해서는 안된다는 법칙이다. 따라서 상위 계층이 하위 계층으로부터 독립되게 할 수 있다.

**선정 이유:**

- `PlayerController` , `SkillController` 는 `ISkill` 인터페이스에만 의존하도록 구성되어 있어, 스킬의 세부 구현이 변경되더라도 로직 수정 없이 그대로 동작할 수 있다.
- 결합도 감소와 의존 방향 역전을 통해 스테이지 구성 및 스킬 시스템을 유연하게 확장하고자 한다.
</aside>

> **A. SkillController.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/Controller/SkillController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/Controller/SkillController.cs#L5-L38)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/Controller/SkillController.cs#L5-L38)

- **역할**: `ISkill` 전략 객체를 실행하여 `SkillEvent`를 생성한다. 실행된 스킬 효과는 PlayerController를 통해 분배되며, 직접 타 컨트롤러를 호출하지 않는다. 따라서 새로운 스킬을 추가하더라도 SkillController를 수정할 필요가 없다.

> **B. PlayerController.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Player/PlayerController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L45-L48)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Player/PlayerController.cs#L45-L48)

- 역할: `PlayerContoller`는 `SkillController`에게 `ISkill`만 넘긴다. 따라서 `PlayerController`는 구현체가 뭔지 알 필요가 없으며 하위 모듈에 의존할 필요도 없다. 이 관계 (*PlayerController와 SkillController*)에서 둘 다 `ISkill` 추상 인터페이스만 알고 있다.

> **UML Diagram — Skill & Player Control의 상호작용**
> 

![Screenshot 2025-05-24 at 1.37.14 PM.png](attachment:b578e7a0-1d44-4e7e-9d5f-2967450fc22f:Screenshot_2025-05-24_at_1.37.14_PM.png)

### 3. OCP (Open-Closed Principle) with Strategy

<aside>
👉

소프트웨어 요소는 확장시 열려 있어야 하며, 변경시 닫혀 있어야 한다. 즉, 기존 코드를 변경하지 않더라도 새로운 기능을 확장하는 것이 가능해야 한다. 따라서 인터페이스나 추상 클래스를 사용해 기본 동작을 정의하고, 구체 구현을 외부에서 주입하거나 교체할 수 있게 설계해야 한다.

**선정 이유:**

- 스킬 동작은 스테이지에 따라 달라질 수 있는 유연한 행동이다. 이들을 조건문이 아닌 객체 단위로 분리함으로써 기존 로직을 수정하지 않고 새로운 전략을 도입할 수 있도록 설계해야 했다.
- `ISkill` 인터페이스와 이를 구현하는 `GlideSkill`, `TimeStopSkill` 등은 런타임에서 주입되며, `SkillController`는 이 전략들을 실행만 담당한다. 이를 통해 필요 시 새 스킬을 쉽게 도입할 수 있을 것으로 기대된다.
</aside>

> **A. ISkill.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Skill/ISkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Skill/ISkill.cs)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Skill/ISkill.cs)

> **B. GlideSkill/TimeStopSkill.cs**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/Skill/StageSkill/GlideSkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/GlideSkill.cs#L4-L11)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/GlideSkill.cs#L4-L11)

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/Stage/Skill/StageSkill/TimeStopSkill.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/TimeStopSkill.cs#L5-L12)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/Stage/Skill/StageSkill/TimeStopSkill.cs#L5-L12)

- 역할: `ISkill`은 기능을 정의하는 추상 규약으로, `GlideSkill` 혹은 `TimeStopSkill`은 그 규약을 따르는 독립적인 확장 구현체로 어떤 스킬이든 `Iskill` 인터페이스만 구현하면 상위 계층의 `SkillController`에서는 무조건 `.Execute(context)`만 호출한다.

### 4. Singleton

<aside>
👉

클래스의 인스턴스를 오직 하나만 생성하도록 보장하고 전역적으로 접근할 수 있는 단일 진입점을 제공하는 패턴이다. 게임의 전역 상태를 관리하는데 필요로 하는 디자인 패턴이며 씬(scene)이 바뀌어도 유지되어야 하는 게임 내 시스템을 관리하는 데 필수 요소이다.
**선정 이유:**

- `GameFlowManager`, `SceneController`, `CameraController`와 같은 클래스는 게임 전체에서 하나의 흐름과 상태를 관리하기 위해 단일 인스턴스로 유지될 필요가 있다. 이들은 서로 다른 UI나 Stage에서 접근되며, 각기 다른 로직 간에 상태 일관성을 유지하는 것이 중요한 요소이다.
- 따라서 명시적으로 인스턴스를 제한하고, 전역에서 통일된 인터페이스로 접근할 수 있도록 Singleton 패턴을 적용함으로써 상태 일관성을 유지하고자 하였다.
</aside>

> **A. GameFlowManager**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/GameFlowManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L9-L19)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L9-L19)

- **역할**: 스테이지 흐름 초기화, 클리어 판정 이후 처리, 게임 결과 저장, 씬 전환 요청 등을 수행하는 상위 조율자이다. 외부 시스템과 내부 컴포넌트 간의 중재자 역할을 하며, 흐름 제어 외의 책임을 갖지 않도록 설계되었다.

> **B. SceneController**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/SceneController.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/SceneController.cs#L11-L21)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/SceneController.cs#L11-L21)

- **역할**: `Loadscene()`을 통해 전역에서 씬 전환과 대화 ID 전달 등을 캡슐화하며, 외부에서는 간단한 API로 접근 가능하게 구성되었다. 씬 로딩 로직을 통합하여 반복 코드 제거 및 전역 상태 유지에 기여한다.

> **UML Diagram — Singleton을 통한 전역적인 시스템 상태 관리**
> 

![Screenshot 2025-05-24 at 9.32.04 PM.png](attachment:d6fc8ba4-059f-4641-98ca-1d82eec2a0ad:Screenshot_2025-05-24_at_9.32.04_PM.png)

### 5. Facade

<aside>
👉

복잡한 서브시스템에 대한 단순한 인터페이스를 제공하는 디자인 패턴으로 복잡한 로직을 모르더라도 객체만을 통해 필요한 작업을 쉽게 처리할 수 있는 장점이 있다.
**선정 이유:**

- 게임 흐름 제어와 씬 전환에 관련된 로직이 여러 컴포넌트에 흩어져 있어, 기능 확장이나 유지보수 시 진입 지점이 불명확하고 로직 변경이 어려웠다. 이러한 문제를 해결하기 위해 Facade 패턴을 도입하였다.
- `GameFlowManager`는 복잡한 내부 흐름을 단순한 메서드 호출로 추상화하여, 외부 컴포넌트가 로직을 신경 쓰지 않고도 핵심 동작을 유발할 수 있게 하고자 하였다.
- UI 버튼 및 게임 이벤트 핸들링에 있어 단일 진입점을 제공하는 구조는 향후 확장 및 변경에도 유연하게 대응할 수 있는 기반이 된다.
</aside>

> A. **GameFlowManager**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/GameFlowManager.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L21-L25)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/GameFlowManager.cs#L21-L25)

- **역할**: 외부에서는 `GameFlowManager.Instance.StartNewGame()` 으로 손쉽게 접근 가능하지만 내부에는 저장 데이터 초기화, 대화 아이디 저장, 다음 씬 이름 저장 등 복잡한 서브시스템을 캡슐화 하여 단일 메서드로 감쌌다.

### 6. Observer

<aside>
👉

어떠한 객체의 상태 변화가 생겼을 때 그것을 수신(subscribe)하고 있는 다른 객체들에게 자동으로 알리는 디자인 패턴이다. 대표적으로 이벤트 발행자와 수신자로 이루어져있다.
**선정 이유:**

- 공격, 충돌 등 게임 내 이벤트가 발생할 때 직접적인 컴포넌트 참조를 통해 처리를 수행하면, 오브젝트 간 결합도가 높아지고 순환적인 의존성도 발생할 수 있다.
- `CombatEventChannel`과 `CollisionEventChannel`을 통해 이벤트를 발행하고, `CombatEventHandler`, `CollisionEventHandler`가 이를 수신하는 구조를 통해 객체 간 결합을 제거하고 이벤트 흐름을 명확하게 분리하고자 하였다.
- 이벤트 기반 시스템을 미리 구축해둠으로써 추후 새로운 반응 로직을 추가할 때 기존 코드 수정 없이 대응할 수 있는 확장성을 확보하였다.
</aside>

> **A. CombatEventHandler**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/CombatEvent/CombatEventHandler.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CombatEvent/CombatEventHandler.cs#L7-L17)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CombatEvent/CombatEventHandler.cs#L7-L17)

- **역할**: `CombatEventChannel`로부터 공격 이벤트를 수신하고, 대상에 대해 데미지를 적용한다. `OnEnable()`에서 구독하고 `OnDisable()`에서 구독 해제하는 구조로 Attack 이벤트가 발생했을 때 `HandleAttack`이 실행된다. 여기서 Channel은 발행자와 수신자의 중간자 역할을 한다.

> **B. CollisionEventHandler**
> 

[[team-project-for-2025-spring-swpp-team-09/Assets/Scripts/CollisionEvent/CollisionEventHandler.cs at feature/skill-controller · SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CollisionEvent/CollisionEventHandler.cs#L7-L17)](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-09/blob/feature/skill-controller/Assets/Scripts/CollisionEvent/CollisionEventHandler.cs#L7-L17)

- **역할**: `CollisionEventChannel`로부터 충돌 이벤트를 수신하고, 해당 충돌체가 플레이어인 경우 감속 효과를 적용한다. `EnemyController`로부터 발행한 이벤트 (플레이어 충돌)가 Channel을 통해 수신되면 `HandlePlayerHit`이 실행된다. 여기서도 Channel은 발행자와 수신자의 중간자 역할을 한다.

> UML Diagram — Observer (Event)를 통한 Enemy와 Player간의 상호작용
> 

![Screenshot 2025-05-24 at 1.36.47 PM.png](attachment:0e0ef454-83cb-4604-b087-a3e3ab2d8fb0:Screenshot_2025-05-24_at_1.36.47_PM.png)

## 3. Design Pattern 적용 — 기존 vs 수정 사항

## 1. GameFlowManager 도입에 따른 게임 흐름 제어 통합

### 기존 문제점

`StartMenuUI`, `GameManager` 등 여러 컴포넌트에서 게임 흐름을 직접 제어하고 있었으며, 게임 시작, 이어하기, 스테이지 입장 및 클리어, 종료 등의 로직이 분산되어 있어 관리가 어렵고 코드 중복이 발생하고 있었다.

### 수정 사항

전역 게임 흐름을 단일 진입점에서 통제할 수 있도록 `GameFlowManager`를 도입하였고, 씬 전환 책임은 `SceneController`에 위임하였다. 이에 따라 게임의 주요 단계(새 게임, 이어하기, 스테이지 입장 및 클리어 등)는 `GameFlowManager`를 통해 일관되게 처리되도록 하였다.

---

## 2. Scene 전환 책임의 중앙화

### 기존 문제점

`StartMenuUI`, `StageSelectUI` 등에서 직접 `SceneManager.LoadScene()`을 호출하여 씬 전환 로직이 UI 레이어에 분산되어 있었고, 흐름 추적과 유지보수가 어려웠다.

### 수정 사항

`SceneController`를 도입하여 씬 전환 책임을 단일 클래스로 집중시켰다. 이후 모든 씬 전환은 `SceneController`의 API를 통해 이루어지며, `GameFlowManager`는 게임 흐름에 따라 `SceneController`에 씬 전환을 지시하도록 구성하였다.

---

## 3. GameManager 구조 일반화 및 클리어 조건 전략 분리

### 기존 문제점

`GameManager`에 스테이지 1 전용 클리어 조건과 UI 처리, 게임 승리 판단 로직이 하드코딩되어 있어, 스테이지가 추가될 때마다 수정이 필요하고 재사용성이 낮았다.

### 수정 사항

공통적으로 사용할 수 있는 `StageGameManager` 클래스를 도입하였고, 스테이지별 클리어 조건은 `StageClearCondition` 객체로 외부 주입되도록 변경하였다. 클리어 판단 후에는 `GameFlowManager`에 결과를 전달하며, UI 갱신은 `StageUIController`가 담당하도록 분리할 예정이다.

---

## 4. 스토리 컷씬 시스템 구조화

### 기존 문제점

`CutscenePlayer`, `StorySceneLoader` 등의 구성 요소가 임시적으로 구현되어 있었고, 대사 출력과 씬 전환이 혼합되어 있어 단일 책임 원칙(SRP)을 위배하고 있었다.

### 수정 사항

`DialoguePlayer`를 중심으로 컨트롤러, 모델, 뷰를 분리하여 구조화하였다. 모델은 `DialogueData`, `DialogueLine`, `DialogueLoader`, `DialogueState`로 구성하였고, 뷰는 `DialogueUIController`로 분리하였다. 씬 전환은 `SceneController.LoadDialogueThenScene()`을 통해 일관되게 처리하며, `StorySceneLoader`는 제거하였다.

---

## 5. ThirdPersonController 분리 및 모듈화

### 기존 문제점

`ThirdPersonController`에 이동, 회전, 점프, 공격, 카메라 제어 등 모든 로직이 집중되어 있어 코드가 복잡하고 유지보수가 어려웠으며, `StarterAssetsInputs`에 의존하고 있었다.

### 수정 사항

`PlayerController`를 중심으로 각 기능을 모듈화하고, 입력 처리와 기능 실행을 분리하였다. `MovementController`, `AnimationController`, `AttackController` 등으로 세분화하여 단일 책임 원칙을 적용하였으며, 카메라 제어는 `CameraController`로 분리하였다. 입력 처리는 `PlayerInputReader`를 통해 통합하였고, 전투 및 충돌 이벤트는 `CombatEventChannel`과 `CombatEventHandler` ,  `CollisionEventChannel` 과  `CollisionEventHandler`를 통해 간접적으로 처리하도록 개선하였다.

---

## 주요 변경 요약

| 항목 | 기존 | 개선 |
| --- | --- | --- |
| 씬 전환 처리 | UI가 직접 `SceneManager.LoadScene()` 호출 | `SceneController`로 일원화, `GameFlowManager`를 통해 간접 호출 |
| GameManager 구조 | 스테이지별 개별 스크립트, 클리어 조건 하드코딩 | `StageGameManager` + `StageClearCondition` 필드 주입 |
| 스토리 씬 시스템 | `StorySceneLoader` 사용 | `SceneController`로 통합, `StorySceneLoader` 삭제 |
| 게임 흐름 제어 | 흩어져 있음 | `GameFlowManager` 추가 → 전체 흐름 중앙 통제 |
| 플레이어 컨트롤 | ThirdPersonController에 모든 로직 집중 | PlayerController 중심 + 하위 컨트롤러 (`Movement`, `Animation`, `Attack`)로 분리 |
| 카메라 제어 | ThirdPersonController 내부에서 처리 | `CameraController`로 분리하여 독립 제어 |
| 입력 처리 | Starter Assets의 PlayerInput 사용 | `PlayerInputReader`로 별도 구성 → 입력 로직과 기능 분리 |
| 이벤트 처리 | 직접 호출 방식 | `CombatEventChannel` , `CollisionEventChannel` 도입으로 Event 기반 공격/충돌 처리 |