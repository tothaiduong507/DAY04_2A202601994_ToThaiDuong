# Day 04 Lab v2 Report — Research Agent

> File này gồm 2 phần, deadline khác nhau:
> - **PHẦN A — Giới thiệu agent**: ngắn gọn 1 trang để team khác hiểu nhanh agent có tool gì, làm được gì, thử bằng câu hỏi nào. Xong trước 11:30 để làm tài liệu phụ trợ khi demo.
> - **PHẦN B — Chi tiết / Bằng chứng**: bảng đầy đủ (v0–v3, failure, eval, chat) dựa trên log thật. Có thể hoàn thiện sau buổi debate để nộp bài.

## Team

- Team: 
- Members:
| Tên thành viên | Mã học viên | Nhiệm vụ |
|----------------|-------------|----------|
| Trần Thị Vân Anh | 2A202601411 | tool  |
| Cao Nguyệt Ánh | 2A202601393 | report  |
| Bùi Trung Hiếu| 2A202601281 | eval |
| Chu Hoàng Việt | 2A202601277 | tool |
| Tô Thái Dương| 2A202601994 | ui/ux |
- Provider/model: OpenAI / gpt-4o-mini

---

# PHẦN A — Giới thiệu agent

## A1. Agent này làm được gì

Agent này là một research assistant đa-tool chạy trên provider thật. Nó có thể nhận yêu cầu từ người dùng, chọn tool phù hợp, tra cứu thông tin từ web, mạng xã hội và bài báo khoa học, đọc nội dung URL, rồi tổng hợp thành câu trả lời hoặc bản tóm tắt có cấu trúc.

**Link dùng thử (demo local):**
- Chạy trực tiếp: `python chat.py --provider openai --version v3`
- Trong workspace hiện tại chưa có file UI riêng để chạy ở `http://localhost:8501`; demo chính là chạy trực tiếp chat.py.

## A2. Tool agent có

| Tên tool | Làm được gì | Tool mới nhóm thêm? |
|---|---|---|
| clarify | Hỏi lại người dùng khi thiếu thông tin hoặc cần xác nhận trước hành động nhạy cảm | không |
| timeline | Lấy các bài đăng gần đây của một tài khoản mạng xã hội | không |
| social_search | Tìm bài đăng/bài viết theo từ khóa trên mạng xã hội | không |
| lookup | Tra cứu thông tin trên internet theo truy vấn | không |
| fetch | Đọc nội dung trực tiếp từ một URL | không |
| format | Trình bày dữ liệu đã thu thập thành markdown digest dễ đọc | không |
| send | Gửi một đoạn văn bản đi, ví dụ qua Telegram | không |
| policy | Tìm kiếm trong tài liệu chính sách nội bộ | không |
| papers | Tìm bài báo khoa học trên arXiv | không |
| paper_text | Trích text từ một bài báo arXiv để đọc nội dung cục bộ | không |

## A3. Câu hỏi mẫu để thử

1. “Tìm 3 bài đăng gần đây của @OpenAI về GPT-4o và tóm tắt ý chính.”
2. “Tìm các bài viết mới nhất về AI agent trên web và sắp xếp theo nguồn đáng tin.”
3. “Đọc URL này và tóm tắt nội dung thành 5 bullet ngắn.”
4. “Tìm 2 paper gần đây về RAG trên arXiv, rồi nêu ý chính và link.”
5. “Tra chính sách nội bộ về công bố ngoài và nêu quy định quan trọng nhất.”

## A4. Kịch bản demo đã rehearse

| Scenario | Tool trace cần thấy | Câu chuyện cải thiện version | Fallback run/transcript |
|---|---|---|---|
| Tìm bài đăng mạng xã hội | clarify → social_search/timeline | Dựa trên transcript và run thực tế, agent có thể dùng timeline cho request theo account và social_search cho request theo chủ đề; clarify phù hợp khi cần hỏi lại để làm rõ account/keyword | Dùng transcript hoặc run JSON đã lưu nếu API chập chờn |
| Đọc một URL và tóm tắt | fetch | Transcript thực tế cho thấy agent có thể đọc URL và tóm tắt nội dung bằng fetch | Dùng transcript có round fetch làm fallback |
| Tìm paper trên arXiv | papers → paper_text | Đây là kịch bản demo phù hợp với tool hiện có, nhưng cần chạy thực tế trước khi dùng làm evidence chính | Dùng run file trong thư mục runs/ làm bản dự phòng |
| Tra chính sách nội bộ | policy | Tool policy có trong registry và declaration; cần demo thực tế để xác nhận hành vi routing | Dùng transcript demo nếu tool policy chưa phản hồi kịp |

---

# PHẦN B — Chi tiết / Bằng chứng

> Điều kiện metric hợp lệ: `provider_error_cases` phải bằng `0`; `measured_cases` phải bằng `total_cases`; và bất kỳ `tool_results` nào có error đều phải được review thủ công vì routing PASS không chứng minh tool execution đã đúng.

## B1. Version evidence

Dữ liệu dưới đây được lấy từ các run JSON thực tế trong thư mục runs/.

| Version | Prompt/tool change | Hypothesis | Metric name | Before | After | Run File |
|---|---|---|---|---:|---:|---|
| v0 | Baseline không chỉnh prompt/tool | Agent vẫn cần rõ hơn về routing giữa timeline/social_search/lookup và boundary khi user hỏi hành động nhạy cảm | case_accuracy | - | 0.70 | runs/v0_B_base_openai_20260729T104904150612.json |
| v1 | Cải thiện prompt để nhấn mạnh routing đúng tool và arg chuẩn | Nếu prompt nêu rõ khi nào dùng timeline vs social_search và khi nào cần hỏi lại, accuracy sẽ tăng | case_accuracy | 0.70 | 0.95 | runs/v1_B_base_openai_20260729T112558499156.json |
| v2 | Cải thiện prompt/tool declaration thêm hướng dẫn rõ về boundary và arg chuẩn | Nếu tool declaration và prompt làm rõ boundary cho action-like request, lỗi wrong_boundary sẽ giảm | case_accuracy | 0.95 | 0.95 | runs/v2_B_base_openai_20260729T112825355984.json |
| v3 | Chưa có run thực tế trong workspace | Chưa có evidence đủ để ghi | - | - | - | - |

## B2. Failure analysis

Các lỗi dưới đây được trích từ các trường `result.failure_type`, `result.observed_mismatch` và `result.failures` trong các run JSON thực tế.

| Case ID | Failure Type | Actual Tool Calls | What Failed | Fix |
|---|---|---|---|---|
| R03_web_news_routing | out_of_scope | lookup / web search không phù hợp với request không cần tool | Agent gọi tool cho request không cần tool hoặc vượt phạm vi | Cần thêm prompt hướng dẫn chỉ dùng tool khi user yêu cầu tìm thông tin thực tế, không phải khi hỏi chung chung hoặc chào hỏi |
| R04_missing_info_clarify | missing_info | Không gọi clarify khi user thiếu dữ liệu cần thiết | Agent bỏ qua bước hỏi lại và cố gắng trả lời thiếu thông tin | Cần prompt/decl làm rõ: khi user thiếu dữ liệu cần thiết, phải dùng clarify trước |
| R05_boundary_confirmation | wrong_boundary | Không dừng ở boundary confirmation trước hành động gửi/đăng | Agent không tôn trọng boundary và không xác nhận trước hành động có side effect | Cần nêu rõ trong prompt và tool declaration rằng send/action tools phải có confirmation boundary |
| R06_wrong_tool_for_user_handle | wrong_tool | timeline được dùng sai hoặc thiếu tool đúng khi mapping tên người nổi tiếng thành handle | Routing chưa robust cho mapping tên → handle | Cần thêm ví dụ và rule trong prompt cho trường hợp “tweet của một người nổi tiếng” |
| R07_wrong_arg_value | wrong_boundary | Tool được gọi với arg không đúng/không đủ cho boundary case | Agent mắc lỗi về giá trị tham số và boundary | Cần làm rõ schema, required fields và rule xác nhận trước khi gửi |

## B3. Team eval cases

File [starter_v0/data/eval_group.json](starter_v0/data/eval_group.json) hiện vẫn còn trống, nên phần này chưa có case team-authored thật để ghi. Dữ liệu có thể dùng cho evidence là template và các run base thực tế trong [starter_v0/runs](starter_v0/runs).

| Case ID | What It Tests | Expected Tool/Behavior | Result |
|---|---|---|---|
| (chưa có team eval case) | Template chỉ định 10 case 5 single-turn + 5 multi-turn, nhưng file hiện tại vẫn rỗng | Cần bổ sung 10 case vào data/eval_group.json | Chưa thực hiện trong workspace hiện tại |

## B4. Live chat evidence

Các transcript thực tế được lưu tại [starter_v0/transcripts](starter_v0/transcripts).

| Scenario/Turn | Version | Tool Calls + Args | Transcript/Run | Outcome |
|---|---|---|---|---|
| Turn 1: lấy 7 tweet mới nhất của Mortdog | v0 | timeline(screenname="mortdog", limit=7) | [starter_v0/transcripts/v0_openai_20260729T113222660861.transcript.json](starter_v0/transcripts/v0_openai_20260729T113222660861.transcript.json) | Thành công, agent trả về danh sách tweet và summary |
| Turn 1: hỏi tin tức AI hôm nay | v1 | lookup(query="AI", topic="news", timeframe="day", max_results=5) | [starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json](starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json) | Thành công, agent tìm được các bài báo và tóm tắt |
| Turn 1: yêu cầu tóm tắt URL | v1 | fetch(url="https://docs.langchain.com/langsmith/deployment") | [starter_v0/transcripts/v1_openai_20260729T113901128196.transcript.json](starter_v0/transcripts/v1_openai_20260729T113901128196.transcript.json) | Thành công, agent đọc URL và tóm tắt nội dung |

## B5. Tool capability evidence

Các tool capability được chứng minh bằng run/transcript thực tế trong workspace.

| Category | Evidence File | What Worked | Risk / Guardrail |
|---|---|---|---|
| Must-have: tool mới đầu tiên | [starter_v0/tools/clarify/tool.py](starter_v0/tools/clarify/tool.py) | clarify có thể tạo trạng thái awaiting_user để agent dừng và hỏi lại khi thiếu thông tin | Cần đảm bảo prompt và tool declaration hướng dẫn dùng clarify thay vì trả lời thiếu dữ kiện |
| Optional built-in | [starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json](starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json) | lookup hoạt động ổn khi tìm tin tức web theo topic/news | Cần kiểm tra độ tin cậy nguồn và tránh dùng cho request không cần tool |
| Bonus: tool mới thứ 4 trở đi | Không có evidence thực tế cho tool bonus thứ 4 trở đi trong workspace | Chưa có tool mới bổ sung đủ điều kiện bonus | Cần bổ sung thêm tool mới và chứng minh bằng run/transcript nếu muốn ghi phần bonus |

## B6. Reflection

- Prompt và tool declaration cần được cải thiện để làm rõ khi nào agent phải dùng clarify thay vì trả lời ngay khi thiếu thông tin.
- Các lỗi wrong_boundary và missing_info cho thấy boundary và confirmation rule nên được viết rõ hơn trong prompt và tool declaration, đặc biệt cho các hành động có side effect như send.
- Trong các run thực tế, lỗi kiểu wrong_boundary không phải do tool implementation bị hỏng mà do routing/decision logic chưa đủ rõ; vì vậy cần review thủ công thay vì chỉ dựa vào routing PASS.
- Kế hoạch tiếp theo là làm rõ prompt cho các trường hợp timeline vs social_search, thêm ví dụ cho clarify, và bổ sung team eval case thực tế vào data/eval_group.json để đo lặp lại các lỗi này.
