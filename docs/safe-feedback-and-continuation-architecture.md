# Hệ tích hợp với cơ chế chờ phản hồi và tiếp tục thực thi chống dừng an toàn

## 1. Mục tiêu

Tài liệu này mô tả kiến trúc vận hành cho một hệ agent/coding automation có khả năng:

- chạy tác vụ dài hạn mà không bị dừng quá sớm vì các điểm chưa rõ
- chỉ dừng cứng khi gặp rủi ro không thể đảo ngược
- chờ phản hồi từ developer hoặc approver theo thời hạn xác định
- tự tiếp tục bằng giả định an toàn khi đủ điều kiện
- luôn phát tín hiệu trạng thái để người vận hành biết hệ đang chạy, đang chờ, hay đang bị chặn
- tránh tình trạng job "đứng ngầm" mà không ai biết

Tư tưởng cốt lõi:

> **Chỉ hard-stop với rủi ro không thể đảo ngược.  
> Các trường hợp còn lại phải degrade gracefully và vẫn quan sát được.**

---

## 2. Bài toán cần giải

Trong hệ multi-agent hoặc coding automation, một tác vụ dài hạn thường gặp các vấn đề sau:

1. Yêu cầu đầu vào chưa đủ rõ.
2. Agent gặp nhiều điểm mơ hồ trong lúc thực thi.
3. Nếu dừng chờ phản hồi quá sớm thì job bị kẹt.
4. Nếu tự suy diễn quá nhiều thì kết quả dễ lệch.
5. Người vận hành không biết job đang chờ gì, chờ bao lâu, và có nên can thiệp không.

Do đó, hệ cần một cơ chế cân bằng giữa:

- **an toàn**
- **khả năng tự chủ**
- **khả năng quan sát**
- **khả năng tiếp tục thực thi**

---

## 3. Nguyên tắc thiết kế

### 3.1 Không dùng mô hình nhị phân "chạy hoặc dừng"
Hệ không nên chỉ có hai trạng thái:

- Running
- Paused

Thay vào đó cần nhiều trạng thái trung gian để xử lý linh hoạt.

### 3.2 Tách rõ soft block và hard block
Không phải mọi ambiguity đều đáng để dừng cứng.

- **Soft block**: có thể tiếp tục bằng giả định an toàn hoặc fallback lane
- **Hard block**: bắt buộc chờ người vì có rủi ro cao và không thể tự suy diễn

### 3.3 Chặn theo lane, không chặn toàn job
Nếu một phần việc bị kẹt, các phần còn lại vẫn nên tiếp tục nếu độc lập.

### 3.4 Timebox việc chờ phản hồi
Mọi điểm chờ cần có:

- thời hạn chờ
- số lần nhắc
- cơ chế escalation
- hành vi sau khi hết thời hạn

### 3.5 Giả định phải có kiểm soát
Nếu hệ tiếp tục bằng assumption, assumption đó phải:

- nằm trong vùng được phép
- được ghi log
- được gắn vào artifact/PR/output
- bị giới hạn bởi assumption budget

---

## 4. Các trạng thái vận hành chính

Hệ nên có ít nhất các trạng thái sau:

### 4.1 Running
Task đang thực thi bình thường.

### 4.2 Needs Clarification
Phát sinh điểm chưa rõ nhưng chưa cần dừng.

### 4.3 Soft Blocked
Cần thêm thông tin, nhưng có thể chờ trong thời gian ngắn hoặc tiếp tục theo phương án fallback.

### 4.4 Timeboxed Hold
Hệ đang chờ phản hồi trong một khoảng thời gian xác định.

### 4.5 Fallback Running
Hết thời gian chờ và hệ tiếp tục bằng giả định an toàn hoặc nhánh thực thi thay thế.

### 4.6 Lane Blocked
Chỉ một nhánh công việc bị chặn, các nhánh khác vẫn tiếp tục.

### 4.7 Hard Blocked
Hệ dừng cứng vì rủi ro nghiêm trọng, không thể tiếp tục an toàn nếu chưa có phê duyệt.

### 4.8 Completed
Task hoàn thành.

### 4.9 Completed with Open Assumptions
Task hoàn thành kỹ thuật nhưng còn các giả định mở cần review trước khi merge hoặc release.

---

## 5. Phân loại ambiguity theo mức rủi ro

### 5.1 Mức thấp
Ví dụ:

- cách đặt tên biến/hàm
- UI text chưa chốt hoàn toàn
- chọn pattern gần tương đương với convention hiện có
- logging/detail mức thấp

Hành vi đề xuất:

- không cần dừng
- tự chọn theo convention gần nhất
- ghi lại assumption nếu cần

### 5.2 Mức trung bình
Ví dụ:

- chọn giữa hai hướng triển khai đều khả thi
- cần xác nhận về hành vi chưa rõ nhưng có thể đảo ngược
- chưa rõ field mapping nhưng có mẫu gần đúng

Hành vi đề xuất:

- hỏi 1 lần
- chờ theo timebox
- quá hạn thì fallback theo safe assumption
- gắn cờ "implemented under assumption"

### 5.3 Mức cao nhưng có thể đảo ngược
Ví dụ:

- một lane phụ thuộc schema chưa chốt
- API contract còn thiếu một field nhưng phần khác vẫn code được
- frontend chưa chốt dữ liệu thật nên có thể mock tạm

Hành vi đề xuất:

- block lane bị phụ thuộc
- cho các lane khác tiếp tục
- không dừng toàn job

### 5.4 Mức cao không thể đảo ngược
Ví dụ:

- xóa dữ liệu
- đổi auth/permission
- thay đổi billing logic
- thao tác production
- secrets, compliance, pháp lý
- destructive migration

Hành vi đề xuất:

- hard block
- escalate mức cao
- không được tự suy diễn

---

## 6. Clarification policy

Clarification policy là bộ luật quyết định:

- khi nào được hỏi
- hỏi ai
- chờ bao lâu
- khi nào được giả định
- khi nào phải dừng

### 6.1 Quy tắc tổng quát

- ambiguity thấp: không hỏi, tự tiếp tục
- ambiguity trung bình: hỏi 1 lần, chờ ngắn, hết hạn thì fallback
- ambiguity cao reversible: chặn lane, không chặn toàn job
- ambiguity cao irreversible: hard stop

### 6.2 Clarification budget
Mỗi task nên có giới hạn số lần hỏi.

Ví dụ:

- low-risk task: 0 lần
- normal task: 1 lần
- high-risk task: 2 đến 3 lần, nhưng chỉ ở approval gates

### 6.3 Response window
Mỗi loại task có thời gian chờ khác nhau.

Ví dụ:

- low-risk: 0–10 phút
- normal: 15–30 phút
- high-risk: 1–4 giờ
- production-impacting: có thể dài hơn tùy chính sách tổ chức

### 6.4 Sau khi quá thời hạn
Có thể chọn một trong các hành vi sau:

- auto-assume
- fallback running
- lane block
- escalate
- hard block

---

## 7. Assumption policy

Assumption policy xác định khi nào hệ được phép tự thực hiện theo giả định tốt nhất.

### 7.1 Nguồn giả định hợp lệ

Hệ chỉ nên giả định dựa trên:

- coding convention hiện có
- tài liệu kiến trúc gần nhất
- module tương tự đang hoạt động
- pattern chuẩn đã được team chấp nhận
- policy đã cấu hình sẵn

### 7.2 Điều kiện cho phép assumption

Chỉ được phép assumption nếu:

- không chạm vùng high irreversible risk
- assumption có thể giải thích được
- assumption không mở rộng scope trái phép
- assumption không làm thay đổi public contract ngoài phạm vi cho phép

### 7.3 Assumption budget
Cần giới hạn số giả định được phép trên mỗi task.

Ví dụ:

- tối đa 3 giả định mức thấp
- tối đa 1 giả định mức trung bình
- 0 giả định với security, billing, destructive DB changes

### 7.4 Gắn nhãn assumption
Mỗi assumption cần có:

- mã assumption
- mô tả ngắn
- nguồn suy luận
- mức rủi ro
- ảnh hưởng
- trạng thái: open / resolved / rejected

---

## 8. Timeboxed hold và fallback

Timeboxed hold giúp hệ không bị chờ vô hạn.

### 8.1 Khi nào dùng
Dùng khi:

- cần clarification nhưng chưa đến mức hard block
- có khả năng nhận phản hồi sớm
- nếu không có phản hồi vẫn còn cách tiếp tục an toàn

### 8.2 Thành phần của timeboxed hold

Mỗi hold nên có:

- `hold_reason`
- `risk_class`
- `requested_from`
- `created_at`
- `deadline_at`
- `reminder_schedule`
- `fallback_action`
- `escalation_action`

### 8.3 Fallback action
Ví dụ fallback:

- tiếp tục theo convention gần nhất
- sinh stub/mock để lane khác tiếp tục
- bỏ qua bước không bắt buộc
- thực hiện phần việc có thể đảo ngược trước
- sinh artifact tạm để người review sau

---

## 9. Chặn theo lane

Để tránh kẹt toàn pipeline, hệ nên tách task lớn thành các lane độc lập nhất có thể.

Ví dụ một feature có 5 lane:

- API
- DB migration
- Frontend
- Tests
- Docs

Nếu DB migration bị block, hệ vẫn có thể:

- viết API ở mức tạm thời
- làm frontend với mock
- viết test unit cho logic độc lập
- cập nhật docs kiến trúc

Nguyên tắc:

> **Một ambiguity không nên chặn toàn bộ feature nếu chỉ ảnh hưởng một lane.**

---

## 10. Observability chống dừng ngầm

Đây là phần bắt buộc nếu muốn vận hành dài hạn.

### 10.1 Heartbeat
Mỗi job phải phát heartbeat định kỳ, ví dụ mỗi 1–5 phút.

Heartbeat nên chứa:

- job_id
- task_id
- trạng thái hiện tại
- bước hiện tại
- lane hiện tại
- số assumption đang mở
- block reason nếu có
- deadline nếu đang hold

### 10.2 Blocking reason code
Không dùng trạng thái mơ hồ như "waiting".

Nên có reason code chuẩn, ví dụ:

- `INFO_REQUESTED`
- `SOFT_BLOCK_ASSUMING`
- `TIMEBOXED_HOLD`
- `LANE_BLOCKED_SCHEMA_PENDING`
- `HARD_BLOCK_PROD_ACTION`
- `HARD_BLOCK_SECURITY_APPROVAL`

### 10.3 Escalation timer
Ví dụ:

- sau 5 phút: nhắc lần 1
- sau 30 phút: nhắc lần 2
- sau 2 giờ: escalate sang kênh khác
- sau ngưỡng cuối: chạy fallback hoặc đánh dấu hard blocked

### 10.4 Dashboard / digest
Người vận hành phải xem được:

- job nào đang chạy
- job nào đang hold
- job nào đang fallback
- lane nào bị block
- assumption nào đang mở
- job nào cần can thiệp

---

## 11. State machine đề xuất

```mermaid
stateDiagram-v2
    [*] --> Running

    Running --> NeedsClarification: ambiguity_detected
    NeedsClarification --> Running: ambiguity_resolved_immediately

    NeedsClarification --> TimeboxedHold: ask_and_wait
    NeedsClarification --> FallbackRunning: safe_assumption_allowed
    NeedsClarification --> LaneBlocked: lane_dependency_blocked
    NeedsClarification --> HardBlocked: irreversible_high_risk

    TimeboxedHold --> Running: reply_received
    TimeboxedHold --> FallbackRunning: timeout_with_fallback
    TimeboxedHold --> LaneBlocked: timeout_block_lane
    TimeboxedHold --> HardBlocked: timeout_and_no_safe_path

    FallbackRunning --> Running: next_step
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

---

## 12. Sequence flow đề xuất

```mermaid
sequenceDiagram
    participant Orchestrator
    participant Agent
    participant PolicyEngine
    participant Developer
    participant Notification

    Orchestrator->>Agent: Execute task
    Agent->>PolicyEngine: Ambiguity detected
    PolicyEngine-->>Agent: Risk = Medium, timebox = 30m, fallback = allowed
    Agent->>Notification: Send clarification request
    Notification->>Developer: Ask for clarification

    alt Developer replies in time
        Developer-->>Notification: Clarification
        Notification-->>Orchestrator: Resume with answer
        Orchestrator->>Agent: Continue with clarification
    else No reply before deadline
        PolicyEngine-->>Orchestrator: Execute fallback
        Orchestrator->>Agent: Continue under safe assumption
        Agent-->>Orchestrator: Mark open assumption
    end
```

---

## 13. Cấu trúc dữ liệu tối thiểu

### 13.1 Task record
```json
{
  "job_id": "JOB-001",
  "task_id": "TASK-API-01",
  "status": "timeboxed_hold",
  "lane": "api",
  "risk_class": "medium",
  "clarification_budget_remaining": 1,
  "assumption_budget_remaining": 2,
  "block_reason_code": "TIMEBOXED_HOLD",
  "deadline_at": "2026-04-02T15:30:00+07:00"
}
```

### 13.2 Assumption record
```json
{
  "assumption_id": "ASM-014",
  "task_id": "TASK-API-01",
  "summary": "Use existing customer_id naming convention from billing module",
  "risk_level": "low",
  "source": "existing_module_pattern",
  "status": "open"
}
```

### 13.3 Hold record
```json
{
  "hold_id": "HOLD-009",
  "task_id": "TASK-API-01",
  "requested_from": "developer_owner",
  "reason": "Need field mapping confirmation",
  "created_at": "2026-04-02T15:00:00+07:00",
  "deadline_at": "2026-04-02T15:30:00+07:00",
  "fallback_action": "continue_using_existing_mapping_pattern",
  "escalation_action": "notify_team_lead"
}
```

---

## 14. Chế độ vận hành đề xuất

### 14.1 Conservative mode
Dùng cho:

- production
- security
- billing
- compliance
- migration rủi ro cao

Đặc điểm:

- hỏi sớm hơn
- chờ lâu hơn
- ít assumption hơn
- chỉ fallback ở vùng thật sự an toàn

### 14.2 Balanced mode
Dùng cho:

- phát triển thường ngày
- bug fix tiêu chuẩn
- feature không quá nhạy cảm

Đặc điểm:

- ambiguity nhẹ tự xử
- ambiguity trung bình hỏi 1 lần rồi fallback nếu cần
- hard stop chỉ cho vùng rủi ro cao

### 14.3 Expedition mode
Dùng cho:

- exploration
- overnight coding
- backlog grooming kỹ thuật
- prototype có kiểm soát

Đặc điểm:

- ưu tiên không dừng
- assumption được phép nhiều hơn
- chỉ hard stop với destructive risk và production-sensitive actions

---

## 15. Chính sách thông báo

### 15.1 Thông báo ngay
Gửi ngay khi:

- vào Timeboxed Hold
- vào Lane Blocked
- vào Hard Blocked
- assumption budget vượt ngưỡng cảnh báo

### 15.2 Thông báo nhắc
Gửi khi:

- còn 25% thời gian hold
- vừa chuyển sang fallback
- một lane bị block quá lâu

### 15.3 Digest định kỳ
Gửi mỗi 30–60 phút cho long-running tasks, bao gồm:

- trạng thái từng job
- số lane đang chạy
- số lane bị block
- assumption đang mở
- cảnh báo quan trọng

---

## 16. Quy tắc merge/release

Không phải mọi task hoàn tất kỹ thuật đều được merge ngay.

### 16.1 Có thể merge tự động nếu:
- không có assumption mở
- không có hard-risk change
- test và guardrails đều pass

### 16.2 Chỉ được mở PR chờ review nếu:
- có open assumptions
- có fallback decisions cần xác nhận
- có lane hoàn thành dựa trên mock/stub

### 16.3 Không được merge nếu:
- task còn Hard Block unresolved
- assumption chạm vùng cấm
- vi phạm assumption budget hoặc approval gate

---

## 17. Khuyến nghị triển khai

### 17.1 Tầng policy engine
Tách policy thành một thành phần riêng để quản lý:

- risk classification
- timeout rules
- escalation rules
- assumption rules
- mode profiles

### 17.2 Tầng orchestration
Orchestrator chịu trách nhiệm:

- chia lane
- pause/resume
- checkpoint
- điều phối fallback
- tổng hợp trạng thái

### 17.3 Tầng observability
Phải có:

- event log
- heartbeat
- blocking reason
- dashboard hoặc digest
- alerting

### 17.4 Tầng artifacts
Luôn sinh ra artifact ở mỗi mốc quan trọng:

- spec
- plan
- implementation notes
- assumptions log
- blocked lane report
- final report

---

## 18. Kết luận

Một hệ tự động hóa dài hạn không nên bị thiết kế theo kiểu "có thắc mắc là dừng".  
Thay vào đó, nó cần một cơ chế vận hành gồm:

- phân loại ambiguity theo rủi ro
- timebox cho việc chờ phản hồi
- fallback execution có kiểm soát
- chặn theo lane thay vì chặn toàn job
- assumption budget để tránh tự suy diễn quá mức
- observability mạnh để không bị dừng ngầm

Nguyên tắc chốt:

> **Hard-stop chỉ dùng cho rủi ro không thể đảo ngược.  
> Mọi trường hợp còn lại phải tiếp tục có kiểm soát, có log, có cảnh báo và có thể resume.**
