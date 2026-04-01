# Kiến trúc tích hợp crewAI + Superpowers + Claude Code cho hệ multi-agent coding local

## 1. Bài toán và mục tiêu kiến trúc

Tài liệu này mô tả một kiến trúc có thể triển khai được để kết hợp `crewAI`, `Superpowers` và `Claude Code` thành một hệ `multi-agent coding automation` chạy local bằng `Docker Compose`.

Mục tiêu của kiến trúc:

- cho phép developer gửi coding request từ CLI, webhook hoặc API.
- để `crewAI` đóng vai trò `orchestration layer`: chia task, điều phối agent, theo dõi trạng thái workflow.
- để `Superpowers` đóng vai trò `method/skill layer`: áp quy trình kỷ luật lên coding agent thay vì để agent sinh code ad-hoc.
- để `Claude Code` đóng vai trò `coding executor`: sửa code, tạo patch, chạy test, phân tích review.
- để hệ vừa có thể tương tác với developer, vừa không bị dừng ngầm, vừa có khả năng tiếp tục an toàn nếu không nhận được phản hồi đúng hạn.
- đảm bảo kiến trúc đủ đơn giản để chạy local, nhưng đủ rõ ràng để nâng cấp thành production-inspired PoC.

Giả định kiến trúc trong tài liệu:

- `Docker Compose` là baseline deployment cho local.
- `SuperPower` trong yêu cầu được hiểu là `Superpowers` plugin/framework cho Claude Code từ `obra/superpowers`.
- `Claude Code` được dùng như execution runtime có interface rõ ràng, không được giả định là open-source engine có thể self-host toàn bộ.
- source code cần xử lý sẽ được mount vào container để giữ vòng lặp code-test-review ở local.
- `policy-engine` được mô tả mặc định như một logical subsystem thuộc `orchestrator`, không bắt buộc là container riêng trong Compose baseline.

## 2. Phân tích kiến trúc crewAI

### Bài toán kiến trúc

`crewAI` giải quyết bài toán orchestration cho `multi-agent workflow`. Khi một hệ coding automation bắt đầu có planner, coder, reviewer, integrator, test runner và nhiều bước kiểm soát, vấn đề không còn là “một agent trả lời hay không” mà là:

- ai giữ trách nhiệm cho từng bước.
- trạng thái workflow nằm ở đâu.
- điều kiện chuyển bước được mô hình hóa như thế nào.
- khi một bước fail hoặc cần human gate thì hệ phản ứng ra sao.
- khi nào một ambiguity chỉ block một lane và khi nào phải block toàn bộ job.

Nếu thiếu một lớp orchestration rõ ràng, hệ sẽ nhanh chóng biến thành nhiều prompt rời rạc, khó debug, khó retry và khó lặp lại quy trình giữa các task giống nhau.

### Mô hình kiến trúc cốt lõi

Về mặt kiến trúc, `crewAI` tách vấn đề thành hai trục chính:

- `Crews`: mô hình collaboration giữa các agent theo role và responsibility.
- `Flows`: mô hình control flow có state, event và persistence.

Đây là một tách biệt kiến trúc rất quan trọng. `Crews` trả lời câu hỏi “thành phần tư duy nào tham gia xử lý task”, còn `Flows` trả lời câu hỏi “workflow nào đang chạy, state hiện tại là gì, bước nào đến tiếp theo”. Nhờ vậy hệ có thể vừa có nhiều agent, vừa giữ được deterministic control cho pipeline.

### Các primitive chính

Các building blocks quan trọng của `crewAI` trong góc nhìn kiến trúc là:

- `Agent`: đơn vị thực thi có role, goal, memory và tools.
- `Task`: mô tả công việc cần hoàn thành, output mong đợi và ràng buộc.
- `Tool`: interface để agent gọi hành động ngoài LLM, như search, repo read, external API.
- `Crew`: tập hợp agents và task execution strategy cho collaboration.
- `Flow`: state machine hoặc workflow graph định nghĩa thứ tự bước và state transitions.
- `State/Persistence`: nơi lưu tiến trình workflow, dữ liệu trung gian, retry context và identity của từng run.

Khi ghép với nhau, các primitive này cho phép hệ thống mở rộng theo chiều ngang mà không đánh đổi khả năng kiểm soát. Một team có thể thêm reviewer mới, thay planner mới hoặc thêm compliance gate mà không phải viết lại toàn bộ workflow từ đầu.

### Giải pháp cho orchestration và stateful workflow

Điểm mạnh kiến trúc của `crewAI` không chỉ là có nhiều agents mà là khả năng giữ `stateful workflow`. Trong bối cảnh coding automation, điều này giải quyết một số vấn đề cốt lõi:

- `task routing`: planner tạo subtask nào sẽ được coder hay reviewer xử lý.
- `handoff`: output của coder có thể trở thành input có cấu trúc cho reviewer.
- `retry/recovery`: nếu test fail hoặc tool fail, flow có thể quay lại bước trước với state đã biết.
- `human gate`: có thể chèn approval ở giữa luồng mà không làm vỡ cấu trúc hệ.
- `lane isolation`: một lane có thể bị block mà không kéo dừng toàn feature.
- `observability`: vì workflow có state và identity, việc debug “hệ đã đi qua những bước nào” trở nên khả thi.

Tradeoff của hướng này là hệ orchestration sẽ phức tạp hơn một agent đơn lẻ. Bạn phải thiết kế state, event, timeout và failure policy rõ ràng. Tuy nhiên, đổi lại bạn nhận được khả năng lặp lại và vận hành đáng tin cậy hơn, nhất là khi hệ bắt đầu xử lý nhiều loại coding jobs.

```mermaid
flowchart TD
    R[Incoming Request] --> F[Flow Controller]
    F --> S[(Workflow State / Persistence)]
    F --> T1[Task: Plan]
    T1 --> C[Crew]
    C --> A1[Planner Agent]
    C --> A2[Coder Agent]
    C --> A3[Reviewer Agent]
    A1 --> TO[Tools]
    A2 --> TO
    A3 --> TO
    A1 --> T2[Task: Execute]
    T2 --> F
    F --> T3[Task: Review]
    T3 --> C
    F --> G{Human Gate?}
    G -->|Yes| H[Approval Step]
    G -->|No| O[Final Output]
    H --> O
```

### Openness và interface tích hợp

`crewAI` phù hợp để xem là một framework mở cho bài toán orchestration. Tài liệu và repository chính thức mô tả đây là framework open-source, và cách tổ chức `Agents`, `Tasks`, `Tools`, `Crews`, `Flows` cho phép hệ thống khác gắn vào tương đối trực tiếp.

Các interface tích hợp quan trọng của `crewAI` gồm:

- Python framework API để định nghĩa `Agent`, `Task`, `Crew`, `Flow`.
- tool abstraction để gắn custom tools, external APIs, repo utilities.
- `Flow state` và persistence để quản lý workflow state, retry và recovery.
- memory integration để chia sẻ context giữa các bước trong flow.
- khả năng đóng vai trò control plane ở trên các execution runtime khác, miễn là runtime đó được wrap bởi tool hoặc adapter phù hợp.

### Giới hạn và hệ quả khi dùng trong blueprint này

`crewAI` không phải coding runtime. Nó không nên gánh trực tiếp trách nhiệm sửa file hay thao tác repo nếu đã có một execution runtime chuyên dụng tốt hơn. Vì vậy trong blueprint này, `crewAI` là `control plane` và là orchestrator chính. Nó điều phối planner, reviewer, integrator, lane state, pause/resume, fallback policy và các gate quanh execution, còn phần thao tác trên codebase được giao xuống `Claude Code runner`.

## 3. Phân tích kiến trúc Superpowers

### Bài toán kiến trúc

`Superpowers` nhắm tới một lớp vấn đề khác với `crewAI`: làm sao để coding agent làm việc có quy trình, có kỷ luật kỹ thuật và có các bước kiểm soát chất lượng ngay từ đầu. Nếu không có lớp này, agent có xu hướng nhảy vào viết code quá sớm, thiếu spec refinement, thiếu TDD, thiếu review và thiếu phân tách giữa brainstorming, planning và implementation.

Nói cách khác, `Superpowers` giải bài toán `behavioral architecture` cho coding agent. Nó không điều phối nhiều service, mà điều phối cách một coding runtime suy nghĩ và hành động theo quy trình có chủ đích.

### Mô hình plugin và skills architecture

Về mặt kiến trúc, `Superpowers` là một `plugin/skills framework` cho Claude Code, không phải một orchestration server độc lập. Kiến trúc của nó xoay quanh các khối:

- `skills library`: mã hóa các phương pháp làm việc như brainstorming, plan writing, TDD, code review.
- `commands`: cho phép người dùng hoặc orchestrator kích hoạt một mode làm việc rõ ràng.
- `hooks`: chèn luật hoặc automation vào các thời điểm cụ thể của session.
- `session behavior`: nạp context, luật và thói quen vận hành ngay từ khi bắt đầu hoặc tiếp tục session.
- `prompt/context shaping`: uốn cách agent nhìn nhận task và tổ chức output.

Điểm mấu chốt là `Superpowers` không tạo thêm một “bộ não thứ hai” tách rời khỏi Claude Code. Nó thay đổi cách Claude Code vận hành bằng cách cài thêm process discipline vào runtime sẵn có.

### Commands, skills, hooks và session behavior

Bốn cơ chế này giải quyết các lớp vấn đề khác nhau:

- `commands` phù hợp với explicit mode switching, ví dụ chuyển sang plan-first hoặc review-first.
- `skills` phù hợp với reusable engineering techniques, ví dụ TDD hay decomposition.
- `hooks` phù hợp với deterministic enforcement, ví dụ chặn edit khi chưa có plan hoặc inject context trước tool call.
- `session behavior` phù hợp để giữ continuity giữa nhiều lần làm việc trong cùng một repo hoặc cùng một task family.

Kiến trúc này rất hữu ích vì nó biến “best practices” thành runtime behavior thay vì chỉ là lời nhắc trong prompt. Khi team muốn AI làm việc giống một kỹ sư có kỷ luật, đây là lớp phù hợp nhất để áp quy trình.
### Giải pháp để áp process lên agent behavior

Điểm mạnh của `Superpowers` là đưa process vào đúng nơi: ngay trên execution runtime. Điều đó giải quyết các vấn đề rất thực tế:

- tránh để agent đi thẳng vào implementation trước khi làm rõ problem framing.
- giảm số lần clarification không cần thiết bằng cách ép agent tìm convention/pattern trước.
- chuẩn hóa đầu ra giữa các task tương tự.
- tạo một lớp discipline tái sử dụng được giữa nhiều project và nhiều session.
- bổ sung `guardrails` mềm trước khi phải đẩy mọi thứ vào control plane.

Tradeoff là `Superpowers` không phải orchestration fabric. Nó mạnh ở method và process, nhưng không thay thế nhu cầu có một orchestrator giữ workflow state cấp hệ thống. Vì vậy nếu dùng trong hệ lớn, nó nên được gắn vào runtime và chỉ expose phần policy cần thiết ra ngoài.

```mermaid
flowchart LR
    U[User / Orchestrator Intent] --> CMD[Slash Commands]
    U --> SK[Auto-selected Skills]
    U --> HOOK[Hooks / Session Start]
    CMD --> CC[Claude Code Runtime]
    SK --> CC
    HOOK --> CC
    LIB[Skills Library] --> SK
    CTX[Prompt / Context Shaping] --> CC
    CC --> DISC[Execution Discipline<br/>plan, TDD, review, batching]
    DISC --> WS[Workspace Actions]
```

### Openness và interface tích hợp

Theo repository chính thức, `Superpowers` là một plugin/framework open-source theo giấy phép MIT. Điều này cho phép team hiểu cách nó tổ chức `skills`, `commands`, `hooks` và tùy biến để phù hợp với quy trình nội bộ.

`Superpowers` cung cấp các interface tích hợp theo kiểu plugin hơn là theo kiểu microservice:

- Claude Code plugin system.
- slash commands để kích hoạt workflow có chủ đích.
- skills tự động được chọn khi task phù hợp.
- hooks và session-level behavior để inject context hoặc chặn workflow lệch chuẩn.
- khả năng được bọc thêm bằng một `adapter/wrapper` nếu cần expose ra orchestrator bên ngoài.

### Giới hạn và hệ quả khi dùng trong blueprint này

`Superpowers` không nên bị mô tả như một `tool gateway` nguyên bản hay một runtime server native. Nó là `method layer`, không phải `runtime fabric`. Vì vậy trong blueprint này, ta dùng `Superpowers` như lớp skill/method gắn vào `Claude Code runner`, và nếu `crewAI` cần điều khiển nó một cách có cấu trúc thì ta dựng thêm `superpowers-adapter` hoặc `superpowers-wrapper` để bridge giữa orchestration layer và plugin behavior. Tuy nhiên, `superpowers-adapter` chỉ nên truyền workflow mode và prompt/policy hints, không nên tự mình quyết định `hard stop` hay `fallback policy` ở cấp hệ thống.

## 4. Phân tích kiến trúc Claude Code

### Bài toán kiến trúc

`Claude Code` nhắm tới bài toán coding agent chạy trong terminal và workspace thật: đọc file, sửa file, chạy lệnh, thao tác repo, gọi tools và làm việc trực tiếp trong môi trường phát triển. Nó giải quyết khoảng trống giữa một LLM chat thuần túy và một coding runtime có thể thực thi hành động trên codebase.

Bài toán kiến trúc ở đây không chỉ là “mô hình đủ thông minh” mà là “runtime có thể hành động trong môi trường thật nhưng vẫn giữ được policy boundary”. Đây là điểm khác biệt giữa một AI chat và một coding system dùng được trong workflow kỹ thuật.

### Terminal-native runtime architecture

Giải pháp kiến trúc của `Claude Code` là một `terminal-native coding agent` với nhiều lớp tích hợp trong cùng runtime:

- built-in tools để đọc, sửa, tìm kiếm và thao tác môi trường.
- permission model để kiểm soát hành động có rủi ro.
- project settings và user settings để áp policy theo project hoặc theo user.
- extensibility qua `MCP` và `hooks` để gắn thêm tools, prompts, workflow controls.
- khả năng làm việc như một coding runtime tương tác hoặc như một execution component trong hệ lớn hơn.

Điểm mạnh ở đây là Claude Code đã giải bài toán “agent thao tác được với workspace thật” và “agent có policy boundary”, nên hệ tích hợp không cần tự xây lại từ đầu phần runtime coding.

### Tools, permissions, settings, MCP và hooks

Năm lớp này phối hợp để tạo nên một runtime khá hoàn chỉnh:

- `built-in tools` xử lý các thao tác file, shell, search và inspection.
- `permission model` tạo safety boundary trước các hành động nhạy cảm.
- `settings/policies` cho phép áp luật ở cấp user, project hoặc enterprise.
- `MCP` mở rộng runtime bằng external tools và data sources mà không phải hard-code mọi thứ vào core runtime.
- `hooks` cho phép deterministic automation và policy enforcement ở các thời điểm như trước tool call, sau tool call hoặc khi session bắt đầu.

Kiến trúc này cân bằng được hai nhu cầu thường xung đột nhau: một mặt runtime phải linh hoạt để làm việc như kỹ sư thật, mặt khác nó phải đủ kiểm soát để không trở thành một shell agent vô kỷ luật.

### Giải pháp cho workspace interaction và policy enforcement

`Claude Code` giải bài toán tương tác workspace theo cách rất thực dụng:

- runtime chạy sát môi trường làm việc của developer.
- context đến từ repo thật, file thật, command thật.
- mọi hành động có thể đi qua permission hoặc hook-based enforcement.
- tool layer có thể được mở rộng qua MCP thay vì nhồi tất cả vào một core monolith.
- khi thiếu phản hồi từ developer, runtime vẫn có thể tiếp tục trong vùng được phép nếu orchestrator gửi xuống `workflow policy` và `assumption policy` rõ ràng.

Tradeoff của cách này là bạn phụ thuộc vào runtime và access model của nhà cung cấp. Bù lại, bạn nhận được một execution environment có khả năng làm việc thực tế ngay lập tức, thay vì phải tự xây cả lớp sandbox, tooling và policy engine từ đầu.

```mermaid
flowchart LR
    U[User / Orchestrator] --> CCR[Claude Code Runtime]
    CFG[Settings / Policies] --> CCR
    PM[Permission Model] --> CCR
    HK[Hooks] --> CCR
    MCP[MCP Servers] --> CCR
    BT[Built-in Tools] --> CCR
    CCR --> WS[Workspace / Repo]
    CCR --> SH[Shell / Commands]
    CCR --> ART[Artifacts / Results]
```

### Openness, access model và self-host limitations

`Claude Code` không nên được mô tả là open-source core runtime theo nghĩa có thể tự host toàn bộ engine. Theo tài liệu chính thức, đây là sản phẩm của Anthropic với các lựa chọn xác thực và routing riêng. Nó có nhiều interface tích hợp mạnh, nhưng core runtime không được thiết kế như một open-source embeddable engine mà bạn có thể fork và tự vận hành toàn bộ theo cách của riêng mình.

Các ràng buộc quan trọng gồm:

- cần account hợp lệ và access path hợp lệ.
- có thể dùng qua Anthropic Console hoặc các tuyến enterprise như Amazon Bedrock hay Google Vertex AI.
- chính sách permission, settings và hooks cần được hiểu như extension points của một product runtime, không phải API của một framework lõi mở.

### Interface tích hợp

Các interface tích hợp quan trọng của `Claude Code` gồm:

- `MCP client` để kết nối external tools và data sources.
- `claude mcp serve` để expose chính Claude Code như một `MCP server` cho ứng dụng khác.
- `hooks` ở các sự kiện như `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `SessionStart`, `SubagentStop`.
- settings files cấp user, project, local project và policy-managed environments.
- CLI-based automation để khởi chạy và cấu hình runtime.

### Giới hạn và hệ quả khi dùng trong blueprint này

Trong blueprint này, `Claude Code` nên được dùng như `execution plane` có interface rõ ràng, không được giả định là một embeddable open-source engine. Điều này dẫn tới hai hệ quả thiết kế:

- orchestration nên gọi vào `Claude Code runner` qua contract ổn định thay vì can thiệp sâu vào internals của runtime.
- các policy nâng cao nên tận dụng `MCP`, `hooks`, settings và `Superpowers` plugin thay vì cố “bẻ” Claude Code thành một framework lõi mở.

## 5. Nguyên tắc ghép ba thành phần

Ghép ba thành phần này theo đúng vai trò sẽ giảm chồng lấp trách nhiệm:

- `crewAI` là `control plane`: phân rã task, điều phối agent, giữ workflow state, đặt review gate.
- `Claude Code` là `execution plane`: thực thi coding actions trên repo và môi trường local.
- `Superpowers` là `method/skill layer`: ép workflow của Claude Code đi qua brainstorming, planning, TDD, review và execution discipline.

Lợi ích của cách ghép này:

- orchestration không bị trộn vào coding runtime.
- execution runtime không phải gánh luôn logic workflow cấp hệ thống.
- skill layer không bị nhầm thành infrastructure runtime.
- mỗi thành phần có thể thay thế độc lập hơn khi cần đổi công cụ.

Tại sao adapter là cần thiết:

- `crewAI` cần một interface ổn định để chọn workflow mode hoặc policy, trong khi `Superpowers` native hơn ở dạng plugin behavior.
- `Superpowers` nên ở gần `Claude Code runner`, nhưng orchestration layer vẫn cần cách kích hoạt nó có cấu trúc.
- `superpowers-adapter` vì thế là `integration wrapper`, không phải một thực thể kiến trúc gốc của `Superpowers`.

Vai trò anti-stall theo từng lớp:

- `crewAI` giữ workflow state, lane status, pause/resume, fallback transitions và deadline-based resume.
- `Claude Code runner` tiếp tục thực thi trong vùng được phép, sinh patch, test result, assumptions log và fallback notes.
- `Superpowers` hỗ trợ process discipline để agent không hỏi tràn lan và không triển khai vô kỷ luật khi thiếu thông tin.
- `superpowers-adapter` chỉ truyền workflow mode và policy hints, không tự quyết hard-stop policy một mình.

Ghi chú: các nhận định về `openness` và `integration interfaces` trong tài liệu này được hiểu theo tài liệu hoặc repository chính thức tại thời điểm viết.

## 6. Kiến trúc vận hành chống dừng và tiếp tục an toàn

Một hệ đa agent tự trị không nên rơi vào mô hình nhị phân `running/paused`. Thay vào đó, hệ cần một lớp vận hành cho phép:

- tiếp tục hỏi developer khi cần.
- chờ phản hồi trong thời gian xác định.
- tự tiếp tục bằng `safe assumption` nếu ambiguity đủ thấp hoặc đủ reversible.
- chỉ `hard-stop` với rủi ro không thể đảo ngược.
- luôn phát tín hiệu trạng thái để người vận hành biết job đang chạy, đang hold, đang fallback hay đang block.

### Nguyên tắc anti-stall cốt lõi

- tách `soft block` và `hard block`.
- chặn theo `lane`, không chặn toàn job nếu ambiguity chỉ ảnh hưởng một nhánh.
- mọi điểm chờ phải có `timebox`, `escalation` và `fallback action`.
- mọi assumption phải có nguồn suy luận, risk level, trạng thái và bị giới hạn bởi `assumption budget`.
- trạng thái chờ và fallback phải quan sát được qua `heartbeat`, `deadline_at`, `block_reason_code` và `open assumptions`.
- `Completed with Open Assumptions` là trạng thái kỹ thuật hợp lệ nhưng chưa phải merge-ready mặc định.

### Phân loại ambiguity theo rủi ro

- ambiguity thấp: không hỏi, tiếp tục theo convention gần nhất, ghi assumption nếu cần.
- ambiguity trung bình: hỏi 1 lần, chờ ngắn, quá hạn thì fallback bằng giả định an toàn.
- ambiguity cao nhưng reversible: block lane phụ thuộc, để các lane khác tiếp tục.
- ambiguity cao và irreversible: `Hard Blocked`, bắt buộc chờ approval/human decision.

### Clarification policy và assumption policy

Clarification policy quyết định khi nào hỏi, hỏi ai, chờ bao lâu và hết hạn thì làm gì. Assumption policy quyết định khi nào hệ được phép tiếp tục bằng giả định tốt nhất. Trong blueprint này:

- `Balanced mode` là mặc định.
- clarification budget mặc định cho task bình thường là 1 lần ở ambiguity mức trung bình.
- assumption budget mặc định cho task bình thường là vài assumption mức thấp và tối đa 1 assumption mức trung bình.
- `zero-assumption zones`: security, billing, destructive DB changes, production-sensitive actions.
### State model anti-stall

```mermaid
stateDiagram-v2
    [*] --> Running

    Running --> NeedsClarification: ambiguity_detected
    NeedsClarification --> Running: resolved_immediately
    NeedsClarification --> SoftBlocked: more_info_needed
    NeedsClarification --> HardBlocked: irreversible_high_risk

    SoftBlocked --> TimeboxedHold: ask_and_wait
    SoftBlocked --> FallbackRunning: safe_assumption_allowed
    SoftBlocked --> LaneBlocked: dependency_is_lane_scoped

    TimeboxedHold --> Running: reply_received
    TimeboxedHold --> FallbackRunning: timeout_with_fallback
    TimeboxedHold --> LaneBlocked: timeout_block_lane
    TimeboxedHold --> HardBlocked: timeout_no_safe_path

    FallbackRunning --> Running: continue_next_step
    FallbackRunning --> CompletedWithOpenAssumptions: task_done_with_assumptions

    LaneBlocked --> Running: dependency_resolved
    LaneBlocked --> CompletedWithOpenAssumptions: partial_done_other_lanes_complete

    Running --> Completed: done_no_open_assumptions
    Running --> CompletedWithOpenAssumptions: done_with_open_assumptions

    HardBlocked --> Running: human_approved_resume
    HardBlocked --> [*]: cancelled
    Completed --> [*]
    CompletedWithOpenAssumptions --> [*]
```

### Sequence flow anti-stall

```mermaid
sequenceDiagram
    participant Orch as Orchestrator
    participant Agent as Planner/Coder/Reviewer
    participant Policy as Policy Engine
    participant Notify as Notification Channel
    participant Dev as Developer

    Orch->>Agent: Execute current step
    Agent->>Policy: Ambiguity detected
    Policy-->>Agent: Risk = Medium, hold = 30m, fallback = allowed
    Agent->>Notify: Send clarification request
    Notify->>Dev: Ask for clarification

    alt Developer replies before deadline
        Dev-->>Notify: Clarification response
        Notify-->>Orch: Resume with answer
        Orch->>Agent: Continue with clarification
    else No reply before deadline
        Policy-->>Orch: Apply fallback action
        Orch->>Agent: Continue under safe assumption
        Agent-->>Orch: Mark open assumption and fallback note
    else Irreversible high-risk detected
        Policy-->>Orch: Hard block
        Orch->>Notify: Escalate approval request
    end
```

### Observability chống dừng ngầm

Để hệ không “đứng ngầm”, mỗi job cần có:

- `heartbeat` định kỳ theo `job_id` và `task_id`.
- `status` chuẩn như `Timeboxed Hold`, `Lane Blocked`, `Fallback Running`.
- `block_reason_code` chuẩn như `INFO_REQUESTED`, `TIMEBOXED_HOLD`, `LANE_BLOCKED_SCHEMA_PENDING`, `HARD_BLOCK_SECURITY_APPROVAL`.
- `deadline_at` cho mọi hold.
- `open_assumption_count`, `current_lane`, `current_step`.
- reminder và escalation timer.

### Lane-based execution và completed-with-open-assumptions

Blueprint này coi `lane` là khái niệm workflow-level, không phải 1:1 với container hay agent. Khi một lane bị block, các lane còn lại vẫn có thể tiếp tục nếu độc lập. Nếu hệ hoàn tất kỹ thuật với một số assumption mở hoặc một số lane dùng mock/stub, trạng thái cuối nên là `Completed with Open Assumptions` thay vì `Completed`.

## 7. Kiến trúc logic theo layer

### Interface Layer

- CLI command cho developer.
- webhook trigger từ issue tracker hoặc internal automation.
- HTTP API để submit `coding job`.
- developer feedback channel cho clarification, approval và resume.

### Orchestration Layer

- `crew manager`: nhận request và khởi tạo workflow.
- `planner agent`: phân tích mục tiêu, chia subtask và lanes, đặt success criteria.
- `reviewer agent`: đánh giá diff, test result, risk, policy violation.
- `integrator agent`: tổng hợp kết quả, lane status, assumptions và artifacts.
- `clarification manager`: quản lý hold, deadline, escalation, reminder và resume.
- `policy-engine`: logical subsystem trong orchestrator để phân loại risk, clarification policy, assumption policy và mode profile.

### Method và Capability Layer

- `superpowers-adapter`: wrapper do kiến trúc này tự dựng để expose `Superpowers` behavior cho orchestrator.
- `Superpowers` skills và commands: áp workflow discipline lên Claude Code runner.
- `repo tools`: search file, đọc file, diff inspection.
- `test runners`: unit test, lint, type check.
- `artifact store`: lưu patch, logs, report, assumptions log, blocked lane report, hold records.
- `notification capability`: gửi clarification request, reminder, escalation và digest.

### Execution Layer

- `Claude Code runner` nhận execution request từ orchestrator.
- trong runner có `Superpowers` plugin được cài sẵn để áp workflow discipline.
- runner tiếp tục thực thi trong vùng cho phép của `workflow policy`, `clarification policy` và `assumption policy`.
- workspace local được mount vào `/workspace/target-repo`.
- kết quả được ghi vào `/artifacts`.

### Persistence và Observability Layer

- `Redis` để làm queue nhẹ, cache task state và lock.
- `SQLite` hoặc `Postgres` nhẹ để lưu task metadata, prompt history, execution log, hold records, assumption records.
- event log tập trung theo `task_id`.
- heartbeat định kỳ chứa `status`, `current_step`, `current_lane`, `open_assumption_count`, `block_reason_code`, `deadline_at`.
- dashboard hoặc digest để tránh silent stall.

## 8. System context và container topology

```mermaid
flowchart LR
    U[Developer / CLI / Webhook] --> O[orchestrator<br/>crewAI app + policy engine]
    O --> SA[superpowers-adapter<br/>wrapper for skills and prompts]
    O --> C[claude-code-runner<br/>coding executor]
    O --> N[notification channel]
    O --> R[(redis)]
    O --> D[(sqlite or postgres)]
    SA --> C
    C --> SP[Superpowers plugin<br/>skills + commands + hooks]
    C --> W[(mounted repo workspace)]
    C --> A[(artifacts volume)]
    O --> HB[heartbeat / event stream]
    SA --> T[repo tools / policy adapters / prompt templates]
```

Ý nghĩa của topology:

- `orchestrator` là entrypoint điều phối và mặc định cũng là nơi chứa `policy-engine` như logical subsystem.
- `superpowers-adapter` không phải là sản phẩm `Superpowers` nguyên bản, mà là lớp wrapper do kiến trúc này dựng thêm để expose skill behavior theo contract ổn định.
- `claude-code-runner` là execution runtime chính và là nơi `Superpowers` được cài như plugin.
- `notification channel` là capability/logical channel, không bắt buộc thành service riêng trong Compose baseline.
- `redis` hỗ trợ queue, retry, lock.
- `sqlite/postgres` lưu metadata, hold records, assumption records và execution history.

## 9. Luồng xử lý chính

Pipeline chuẩn cho một coding request:

1. Developer gửi request qua CLI hoặc API.
2. `orchestrator` tạo `task_id`, lưu metadata và gọi `planner agent`.
3. `planner agent` phân rã subtasks, lanes và execution policy.
4. `crewAI orchestrator` gọi `superpowers-adapter` để chọn workflow mode, skills hoặc prompt discipline phù hợp.
5. `orchestrator` gửi execution request sang `Claude Code runner` kèm policy, constraints và artifacts path.
6. Nếu phát hiện ambiguity, `policy-engine` phân loại risk rồi chọn một trong các nhánh: `Needs Clarification`, `Timeboxed Hold`, `Fallback Running`, `Lane Blocked`, hoặc `Hard Blocked`.
7. `Claude Code runner` dùng `Superpowers` plugin, `MCP`, `hooks` và tools theo policy để tạo patch, chạy test, sinh review notes và assumptions/fallback artifacts.
8. `reviewer agent` đọc patch, test result, risk notes, lane status và assumptions.
9. `integrator agent` tổng hợp kết quả và trả report cuối cùng với `merge_readiness` rõ ràng.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Orch as Orchestrator (crewAI)
    participant Policy as Policy Engine
    participant Plan as Planner Agent
    participant SA as Superpowers Adapter
    participant CC as Claude Code Runner
    participant SP as Superpowers Plugin
    participant Rev as Reviewer Agent
    participant Int as Integrator Agent
    participant Noti as Notification Channel

    Dev->>Orch: Submit coding request
    Orch->>Plan: Create plan and lanes
    Plan-->>Orch: Task graph + constraints
    Orch->>SA: Resolve workflow mode and skill policy
    SA-->>Orch: Skill selection + prompt wrapper
    Orch->>CC: Execute coding task with policy
    CC->>SP: Load skills, commands, hooks
    SP-->>CC: Workflow discipline and context
    CC->>Policy: Ambiguity or risk detected

    alt Medium ambiguity
        Policy-->>Orch: Timeboxed hold + fallback allowed
        Orch->>Noti: Request clarification
        Noti-->>Dev: Clarification request
        alt Reply in time
            Dev-->>Noti: Clarification response
            Noti-->>Orch: Resume with answer
            Orch->>CC: Continue with clarification
        else No reply before deadline
            Policy-->>Orch: Continue with safe assumption
            Orch->>CC: Fallback running
            CC-->>Orch: Patch + open assumptions + fallback note
        end
    else High reversible ambiguity
        Policy-->>Orch: Block affected lane only
        Orch-->>Int: Mark lane blocked, continue others
    else High irreversible risk
        Policy-->>Orch: Hard block and escalate
        Orch->>Noti: Approval request
    end

    Orch->>Rev: Review patch and risks
    Rev-->>Orch: Approval or requested changes
    Orch->>Int: Consolidate artifacts
    Int-->>Dev: Final patch/report/run summary
```

## 10. Agent interaction graph

```mermaid
flowchart TD
    M[crew manager] --> P[planner agent]
    P --> PE[policy engine]
    P --> SA[superpowers-adapter]
    P --> CG[coder agent via Claude Code]
    P --> RG[reviewer agent]
    SA --> CG
    CG --> SCP[Superpowers plugin]
    CG --> PE
    RG --> PE
    PE --> N[notification / developer feedback]
    RG --> IG[integrator agent]
    CG --> IG
    IG --> OUT[patch + report + lane status + assumptions]
```

Nguyên tắc giao tiếp:

- planner không sửa code, chỉ chia task, lane và đặt constraint.
- `policy-engine` là nơi phân loại risk, clarification budget, assumption budget và reason code.
- `superpowers-adapter` chỉ bridge method layer, không thay vai trò coding runtime hay policy engine.
- coder agent được toàn quyền trong sandbox của repo mount nhưng chỉ trong vùng policy cho phép.
- reviewer agent đọc artifact, lane status, assumptions và risk flags, không sửa code trực tiếp trong flow cơ bản.
- integrator agent tổng hợp patch, report, open assumptions, blocked lanes và next action.
## 11. Containerization Blueprint

### Service set tối thiểu

- `orchestrator`: Python app chạy `crewAI`, chứa luôn `policy-engine` và `clarification manager` như logical subsystems, expose API/CLI entrypoint.
- `superpowers-adapter`: service HTTP nhỏ hoặc local wrapper process để map workflow intent thành skill/prompt policy cho `Claude Code runner`.
- `claude-code-runner`: service worker nhận execution request, thao tác trên mounted repo và có `Superpowers` plugin được cài sẵn.
- `redis`: queue, cache, coordination.
- `sqlite` hoặc `postgres`: metadata store. Trong PoC local, có thể ưu tiên `sqlite` để giảm số container; trong tài liệu này vẫn mô tả cả hai lựa chọn, nhưng Compose baseline sẽ để `postgres` để rõ ràng hơn về contract client-server.

### Docker Compose baseline

```yaml
services:
  orchestrator:
    build: ./orchestrator
    env_file: .env
    depends_on:
      - redis
      - postgres
      - superpowers-adapter
      - claude-code-runner
    volumes:
      - ./workspace:/workspace
      - ./artifacts:/artifacts
    ports:
      - "8080:8080"
    networks:
      - agent-net

  superpowers-adapter:
    build: ./superpowers-adapter
    env_file: .env
    volumes:
      - ./workspace:/workspace:ro
      - ./artifacts:/artifacts
    ports:
      - "8090:8090"
    networks:
      - agent-net

  claude-code-runner:
    build: ./claude-code-runner
    env_file: .env
    volumes:
      - ./workspace:/workspace
      - ./artifacts:/artifacts
    working_dir: /workspace/target-repo
    networks:
      - agent-net

  redis:
    image: redis:7-alpine
    networks:
      - agent-net

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: agentdb
      POSTGRES_USER: agent
      POSTGRES_PASSWORD: agent
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - agent-net

networks:
  agent-net:

volumes:
  pgdata:
```

### Mapping volume và network

- `./workspace/target-repo`: repo cần cho agents sửa.
- `./artifacts`: patch, logs, review report, test report, assumptions log, blocked lane report.
- `agent-net`: private network giữa services.

### Deployment decision

- `policy-engine` mặc định là logical subsystem trong `orchestrator`, không bắt buộc là service riêng.
- `notification channel` là logical capability, có thể map sang email, chat, webhook hoặc dashboard event stream sau này.
- `orchestrator` gọi `superpowers-adapter` để lấy skill policy và prompt wrapper.
- `orchestrator` gọi `claude-code-runner` cho code execution thực tế.
- `claude-code-runner` nên bị giới hạn network outbound nếu local environment cho phép.
- `Superpowers` không được mô tả là một runtime server native; nó được inject vào runner qua plugin mechanism.

## 12. Contract / Interface

Trong kiến trúc này cần phân biệt hai loại interface:

- `native interface`: interface mà sản phẩm/framework gốc cung cấp.
- `integration wrapper`: interface mà hệ của ta tự dựng để nối các thành phần với nhau.

### Native interfaces của từng thành phần

- `crewAI`: Python API cho Agents, Tasks, Crews, Flows, state và tools.
- `Superpowers`: plugin commands, skills, hooks, session behaviors bên trong Claude Code.
- `Claude Code`: CLI, settings files, `MCP client`, `claude mcp serve`, hooks.

### Integration wrapper trong blueprint này

- `superpowers-adapter`: contract ổn định để `crewAI orchestrator` chọn workflow mode và prompt discipline.
- `claude-code-runner API`: contract ổn định để gửi execution request, constraints và đường dẫn artifacts.
- `policy-engine API`: contract nội bộ hoặc service-local contract để resolve risk class, clarification policy, assumption policy và next action.

### Vocabulary trạng thái chuẩn

- `Needs Clarification`
- `Soft Blocked`
- `Timeboxed Hold`
- `Fallback Running`
- `Lane Blocked`
- `Hard Blocked`
- `Completed with Open Assumptions`

### Reason code chuẩn

- `INFO_REQUESTED`
- `SOFT_BLOCK_ASSUMING`
- `TIMEBOXED_HOLD`
- `LANE_BLOCKED_SCHEMA_PENDING`
- `HARD_BLOCK_PROD_ACTION`
- `HARD_BLOCK_SECURITY_APPROVAL`

### Clarification policy

- ambiguity thấp: không hỏi, tự tiếp tục theo convention gần nhất.
- ambiguity trung bình: hỏi 1 lần, hold ngắn, quá hạn thì fallback nếu policy cho phép.
- ambiguity cao reversible: block lane bị phụ thuộc, không block toàn job.
- ambiguity cao irreversible: hard stop và escalate.

### Mode profiles

- `conservative`: hỏi sớm hơn, chờ lâu hơn, ít assumption hơn, chỉ fallback trong vùng thật sự an toàn.
- `balanced`: mặc định cho local blueprint, ambiguity nhẹ tự xử, ambiguity trung bình hỏi 1 lần rồi fallback nếu cần.
- `expedition`: ưu tiên không dừng, assumption được phép nhiều hơn nhưng vẫn hard-stop với destructive/prod-sensitive actions.

### Task message schema

```json
{
  "task_id": "task-20260402-001",
  "goal": "Refactor authentication module and add tests",
  "repo_path": "/workspace/target-repo",
  "constraints": {
    "branch": "local-working-copy",
    "max_iterations": 5,
    "allow_destructive_git": false,
    "required_checks": ["unit-test", "lint"]
  },
  "artifacts": {
    "output_dir": "/artifacts/task-20260402-001"
  }
}
```

### Workflow policy contract giữa orchestrator và superpowers-adapter

```json
{
  "task_id": "task-20260402-001",
  "goal": "Refactor authentication module and add tests",
  "requested_mode": "plan_then_execute",
  "constraints": {
    "must_use_tdd": true,
    "require_review_gate": true,
    "allow_parallel_subagents": false
  },
  "caller": "planner-agent"
}
```

### Policy resolution record

```json
{
  "task_id": "task-20260402-001",
  "status": "timeboxed_hold",
  "lane": "api",
  "risk_class": "medium",
  "clarification_budget_remaining": 1,
  "assumption_budget_remaining": 2,
  "block_reason_code": "TIMEBOXED_HOLD",
  "deadline_at": "2026-04-02T15:30:00+07:00",
  "mode_profile": "balanced"
}
```

### Heartbeat schema

```json
{
  "job_id": "JOB-001",
  "task_id": "task-20260402-001",
  "status": "fallback_running",
  "current_step": "implement_api",
  "current_lane": "api",
  "open_assumption_count": 1,
  "block_reason_code": "SOFT_BLOCK_ASSUMING",
  "deadline_at": "2026-04-02T15:30:00+07:00"
}
```

### Assumption record

```json
{
  "assumption_id": "ASM-014",
  "task_id": "task-20260402-001",
  "summary": "Use existing customer_id naming convention from billing module",
  "risk_level": "low",
  "source": "existing_module_pattern",
  "status": "open"
}
```

### Hold record

```json
{
  "hold_id": "HOLD-009",
  "task_id": "task-20260402-001",
  "requested_from": "developer_owner",
  "reason": "Need field mapping confirmation",
  "created_at": "2026-04-02T15:00:00+07:00",
  "deadline_at": "2026-04-02T15:30:00+07:00",
  "fallback_action": "continue_using_existing_mapping_pattern",
  "escalation_action": "notify_team_lead"
}
```

### Execution contract giữa orchestrator và Claude Code runner

```json
{
  "task_id": "task-20260402-001",
  "execution_mode": "code_change",
  "prompt": "Implement requested change and run required checks",
  "repo_path": "/workspace/target-repo",
  "artifacts_dir": "/artifacts/task-20260402-001",
  "workflow_policy": {
    "superpowers_mode": "plan_then_execute",
    "skills": ["brainstorming", "writing-plans", "test-driven-development"]
  },
  "clarification_policy": {
    "mode_profile": "balanced",
    "clarification_budget_remaining": 1,
    "assumption_budget_remaining": 2
  },
  "constraints": {
    "sandbox": "workspace-write",
    "network_access": "restricted"
  }
}
```

### Result và review payload contract

```json
{
  "task_id": "task-20260402-001",
  "status": "completed_with_open_assumptions",
  "patch_path": "/artifacts/task-20260402-001/changes.patch",
  "changed_files": ["src/auth/service.py", "tests/test_auth.py"],
  "checks": [
    { "name": "unit-test", "status": "passed" },
    { "name": "lint", "status": "passed" }
  ],
  "open_assumptions": ["ASM-014"],
  "lane_status": {
    "api": "completed",
    "frontend": "lane_blocked",
    "tests": "completed"
  },
  "fallback_decisions": [
    "continued_using_existing_mapping_pattern"
  ],
  "merge_readiness": "review_required",
  "review_notes": [
    "No destructive git command used",
    "API lane completed under documented assumption",
    "Frontend lane remains blocked pending schema confirmation"
  ]
}
```

Contract tối thiểu cần giữ ổn định:

- mọi request đều có `task_id`.
- mọi artifact đều nằm trong `artifacts_dir` theo `task_id`.
- mọi workflow policy đều được resolve qua `superpowers-adapter`, không gọi trực tiếp vào plugin internals từ orchestrator.
- mọi decision về hold/fallback/block đều phải có `status`, `risk_class`, `block_reason_code` và nếu cần thì có `deadline_at`.
- reviewer đọc patch, lane status và assumptions, không cần truy cập prompt nội bộ nếu không cần thiết.

## 13. Operational Runbook

### Prerequisites

- Docker Desktop hoặc Docker Engine + Docker Compose plugin.
- API keys cần thiết đặt trong file `.env`.
- một local repo được mount vào `./workspace/target-repo`.
- môi trường `claude-code-runner` đã có `Claude Code` và `Superpowers` plugin được cài sẵn.
- notification sink tối thiểu như webhook, chat channel hoặc dashboard event stream.

### Cấu hình `.env`

File `.env` tối thiểu nên có:

```env
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
DATABASE_URL=postgresql://agent:agent@postgres:5432/agentdb
REDIS_URL=redis://redis:6379/0
WORKSPACE_ROOT=/workspace/target-repo
ARTIFACTS_ROOT=/artifacts
LOG_LEVEL=INFO
CLAUDE_CODE_AUTH_MODE=console
DEFAULT_MODE_PROFILE=balanced
HEARTBEAT_INTERVAL_SEC=120
```

### Cấu trúc thư mục local để dễ vận hành

```text
.
|-- docker-compose.yml
|-- .env
|-- workspace/
|   `-- target-repo/
`-- artifacts/
```

### Các bước chạy local

1. clone hoặc đặt source code cần xử lý vào `workspace/target-repo`.
2. tạo file `.env`.
3. build image cho `orchestrator`, `superpowers-adapter`, `claude-code-runner`.
4. chạy `docker compose up --build`.
5. submit request qua CLI hoặc POST `/tasks`.
6. theo dõi `heartbeat`, hold deadlines và notification events.
7. xem kết quả trong thư mục `artifacts/<task_id>`.

### Chế độ vận hành

- `Conservative`: dùng cho production, security, billing, compliance, migration rủi ro cao.
- `Balanced`: mặc định cho local blueprint, phù hợp bug fix và feature development tiêu chuẩn.
- `Expedition`: dùng cho exploration, overnight coding, prototype có kiểm soát, vẫn hard-stop với destructive/prod-sensitive actions.

### Theo dõi Timeboxed Hold và resume

- khi job vào `Timeboxed Hold`, operator phải thấy `deadline_at`, `block_reason_code`, `requested_from` và `fallback_action`.
- nếu developer phản hồi trước deadline, orchestrator resume task với clarification mới.
- nếu developer phản hồi muộn sau khi hệ đã fallback, phản hồi đó được gắn vào vòng tiếp theo hoặc review gate, không ghi đè mù lên artifact đã tạo.
- nếu lane bị block quá lâu, orchestrator tiếp tục lane khác và đưa blocked lane vào digest/escalation.

### Theo dõi logs, digest và artifacts

- logs `orchestrator`: theo dõi planner, routing, hold, resume, fallback, escalation.
- logs `superpowers-adapter`: theo dõi workflow policy resolution và skill mapping.
- logs `claude-code-runner`: theo dõi patch generation, test execution, review notes và assumption markers.
- digest định kỳ nên hiển thị job đang chạy, job đang hold, job đang fallback, lane đang block, open assumptions.
- artifact output: `changes.patch`, `run-summary.json`, `review.md`, `test-report.txt`, `assumptions-log.json`, `blocked-lanes.json`, `hold-records.json`.

### Xử lý Completed with Open Assumptions

- trạng thái này cho biết task đã hoàn tất kỹ thuật nhưng chưa đủ điều kiện merge tự động.
- operator hoặc reviewer phải kiểm tra `open_assumptions`, `fallback_decisions`, `lane_status` và `merge_readiness`.
- mặc định, trạng thái này map sang PR chờ review thay vì auto-merge.

## 14. Security và Guardrails

### API key handling

- chỉ inject secrets qua `.env` hoặc secret store local.
- không mount file chứa credentials vào `target-repo`.
- redact secrets trong logs và reports.

### Filesystem và sandboxing

- `claude-code-runner` chỉ được ghi vào workspace và artifacts volume.
- `superpowers-adapter` nên mount `workspace` ở chế độ `read-only`.
- vô hiệu hóa destructive commands mặc định nếu workflow không có human approval.

### Network controls

- nếu không cần thiết, chặn outbound internet từ `claude-code-runner`.
- `orchestrator` là nơi duy nhất được phép gọi ra external LLM endpoints nếu muốn tập trung control plane.
- `superpowers-adapter` không cần truy cập rộng ra ngoài nếu chỉ làm policy translation.

### Zero-assumption zones và fallback boundary

- `Hard Blocked` là bắt buộc cho destructive/prod/security/compliance/billing actions.
- `zero-assumption zones`: security, billing, destructive DB changes, production-sensitive actions.
- assumption không được làm thay đổi public contract ngoài phạm vi được policy cho phép.
- fallback chỉ được phép trong vùng reversible và within policy.

### Human approval checkpoints

Cần có bước `human-in-the-loop` cho:

- xóa file hoặc đổi tên hàng loạt.
- `git reset`, `git clean`, force push.
- thay đổi config nhạy cảm, secret, database migration.
- auth/permission changes.
- billing logic.
- production-impacting actions.

## 15. Failure Modes và Mitigations

| Failure mode | Mô tả | Mitigation |
|---|---|---|
| Agent loop | planner hoặc coder lặp lại một subtask | giới hạn `max_iterations`, lưu state transition, retry có backoff |
| Context overflow | prompt quá dài do repo lớn | dùng adapter và MCP để chunk context, chỉ nạp file liên quan |
| Tool failure | repo search, test, lint bị timeout | có timeout, retry ngắn, trả error có cấu trúc |
| Conflicting patches | nhiều coder agents sửa cùng file | lock theo file path hoặc branch-per-task |
| Test/build timeout | bộ test quá lâu | tách smoke test và full test, có timeout và cancel token |
| Stale state | reviewer đọc artifact cũ | gắn artifact theo `task_id` + `run_id`, không đọc file "latest" |
| Policy drift | orchestrator và plugin dùng workflow khác nhau | resolve workflow policy qua `superpowers-adapter` và version hóa policy |
| Silent stall | job đứng ngầm vì không ai biết đang chờ gì | heartbeat định kỳ, block reason code, digest và escalation timer |
| Runaway fallback | hệ fallback quá nhiều và lệch khỏi intent ban đầu | assumption budget, clarification budget, zero-assumption zones, review gate |
| Assumption budget exceeded | agent tự suy diễn vượt ngưỡng cho phép | policy engine chặn tiếp tục và escalates hoặc hard-blocks |
| Lane starvation | một lane bị block quá lâu làm mất cân bằng tiến độ | lane-level observability, escalation theo lane, blocked lane report |
| Stale hold | hold hết hạn nhưng không resume/fallback đúng | deadline watcher trong orchestrator, reminder schedule, fallback action rõ ràng |
| Notification loss | người vận hành không nhận được escalation | retry notification, secondary channel, dashboard digest |
| Merge with unresolved assumptions | artifact được merge dù còn assumption mở | map `Completed with Open Assumptions` sang review_required, merge gate bắt buộc |

## 16. Merge / Release Readiness

Không phải mọi task hoàn tất kỹ thuật đều được merge ngay.

### Có thể auto-merge nếu

- không có open assumptions.
- không có hard-risk change.
- không có blocked lane ảnh hưởng đến deliverable cần merge.
- test và guardrails đều pass.
- `merge_readiness = auto_merge_allowed`.

### Chỉ được mở PR chờ review nếu

- có `Completed with Open Assumptions`.
- có `fallback_decisions` cần xác nhận.
- có lane hoàn thành dựa trên mock/stub.
- có lane khác còn `Lane Blocked` nhưng phần đã làm vẫn hữu ích để review sớm.
- `merge_readiness = review_required`.

### Không được merge nếu

- task còn `Hard Blocked` chưa giải quyết.
- assumption chạm vùng cấm.
- vi phạm assumption budget hoặc approval gate.
- có production-sensitive change chưa có approval hợp lệ.
- `merge_readiness = blocked`.

## 17. Roadmap mở rộng

- scale sang nhiều `coder agents` và dùng queue để xử lý song song.
- thêm `branch-per-task` để tăng isolation.
- thêm `policy engine` tách riêng thành service khi cần scale hoặc governance mạnh hơn.
- thêm `vector store` để lưu long-term memory cho issue pattern, code convention.
- giảm vai trò của wrapper bằng cách chuẩn hóa thêm contract giữa orchestrator và Claude Code qua MCP nếu cần.
- mapping từ `Docker Compose` sang `Kubernetes` khi cần:
  - `orchestrator` và logical subsystems có thể tách thành nhiều deployments.
  - `superpowers-adapter`, `claude-code-runner` thành deployments riêng.
  - `redis`, `postgres` thành stateful services.
  - artifact volume đổi sang PVC hoặc object storage.

## 18. Tiêu chí chấp nhận tài liệu

Tài liệu được xem là đạt yêu cầu khi:

- ba thành phần `crewAI`, `Superpowers`, `Claude Code` có phần phân tích kiến trúc riêng ở đầu tài liệu.
- có section riêng cho anti-stall architecture nằm trước phần `Kiến trúc logic theo layer`.
- tài liệu hấp thụ được các ý cốt lõi như soft vs hard block, timeboxed hold, fallback running, lane blocked, assumption budget, heartbeat, reason code, merge/release rules.
- `policy-engine`, `clarification policy`, `assumption policy`, `mode profiles` xuất hiện đúng nơi và không mâu thuẫn với vai trò `crewAI`, `Superpowers`, `Claude Code`.
- `Superpowers` không còn bị mô tả như một runtime server nguyên bản.
- `Claude Code` được mô tả nhất quán là execution runtime có MCP và hooks nhưng không phải open-source core runtime.
- có ít nhất 2 sơ đồ `mermaid` mới cho anti-stall và các sơ đồ cũ vẫn render được.
- local stack có service, volume, network, env và observability fields rõ ràng.
- tài liệu trả lời được cách hệ resume khi có phản hồi, fallback khi không có phản hồi, block lane khi cần, hard-stop khi bắt buộc, và tránh silent stall.

## 19. Kết luận

Kiến trúc này tối ưu cho local-first PoC: `crewAI` làm bộ não điều phối, `Claude Code` làm coding executor trong sandbox repo mount, `Superpowers` áp quy trình làm việc lên coding runtime, còn lớp anti-stall bảo đảm hệ không rơi vào kiểu “có thắc mắc là dừng” hoặc “không ai biết job đang kẹt ở đâu”. Cách tách layer này giúp hệ thống vừa tự chủ hơn, vừa an toàn hơn, vừa có khả năng quan sát và resume tốt hơn khi triển khai các tác vụ coding dài hạn.
