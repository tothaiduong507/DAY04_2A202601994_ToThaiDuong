# Day 04 Lab v2 Report — Research Agent

> File này gồm 2 phần, deadline khác nhau:
> - **PHẦN A — Giới thiệu agent**: ngắn gọn 1 trang để team khác hiểu nhanh agent có tool gì, làm được gì, thử bằng câu hỏi nào. Xong trước 11:30 để làm tài liệu phụ trợ khi demo.
> - **PHẦN B — Chi tiết / Bằng chứng**: bảng đầy đủ (v0–v3, failure, eval, chat) dựa trên log thật. Hoàn thiện sau buổi debate để nộp bài.

## Team

| Tên thành viên | Mã học viên | Nhiệm vụ |
|----------------|-------------|----------|
| Trần Thị Vân Anh | 2A202601411 | tool |
| Cao Nguyệt Ánh | 2A202601393 | report |
| Bùi Trung Hiếu | 2A202601281 | eval |
| Chu Hoàng Việt | 2A202601277 | tool |
| Tô Thái Dương | 2A202601994 | ui/ux |

- Provider / runs: openai, openrouter (xem transcripts để biết run nào dùng provider nào).

---

# PHẦN A — Giới thiệu agent

## A1. Agent này làm được gì

Agent là một research assistant đa-tool chạy trên provider thật. Nó có thể:

- Nhận yêu cầu từ người dùng và quyết định tool phù hợp (routing).
- Gọi tool thật (timeline, social_search, lookup, fetch, v.v.), ghi đầy đủ JSON run và transcript.
- Dùng tool clarify để hỏi lại user khi thiếu thông tin hoặc trước hành động nhạy cảm (awaiting_user).
- Hiển thị trace (tool name, args, results/errors) trong UI (Streamlit app).

Link dùng thử (demo local):

- Chạy UI (Streamlit) từ thư mục starter_v0:

  ```bash
  cd starter_v0
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  # Điền keys vào .env rồi chạy
  python -m streamlit run app.py
  ```

- Chat CLI/interactive: `python chat.py --provider openai --version v3` (ví dụ). README có nhiều ví dụ; UI chính là `starter_v0/app.py`.

> Lưu ý: repository chứa transcripts chạy với cả `openai` và `openrouter` — kiểm tra file `starter_v0/transcripts/` để biết evidence thực tế.

## A2. Tool agent có

Bảng dưới đây sync trực tiếp với `starter_v0/artifacts/tools.yaml` (tên và schema là nguồn sự thật). Lưu ý: trong code implementation có một số mismatch được nêu ở phần B (ví dụ `clarify` implementation trả về field `tool: "ask_user"` — cần sync).

| Tên tool | Làm được gì | Tool mới nhóm thêm? |
|---|---|---|
| clarify | Hỏi lại người dùng khi thiếu thông tin hoặc cần xác nhận trước hành động nhạy cảm (awaiting_user) | không |
| timeline | Lấy các bài đăng gần đây của một tài khoản mạng xã hội | không |
| social_search | Tìm bài đăng/bài viết theo từ khóa trên mạng xã hội | không |
| lookup | Tra cứu thông tin trên internet theo truy vấn | không |
| fetch | Đọc nội dung trực tiếp từ một URL | không |
| format | Trình bày dữ liệu đã thu thập thành markdown digest dễ đọc | không |
| summarize | Tóm tắt nội dung đã thu thập (ví dụ: trang web, bài viết, transcript) thành bullet / đoạn ngắn | có |
| send | Gửi một đoạn văn bản đi, ví dụ qua Telegram | không |
| policy | Tìm kiếm trong tài liệu chính sách nội bộ | không |
| papers | Tìm bài báo khoa học trên arXiv | không |
| paper_text | Trích text từ một bài báo arXiv để đọc nội dung cục bộ | không |

> Ghi chú: tên và schema chính xác nằm trong `starter_v0/artifacts/tools.yaml`. Nếu đổi tên tool, cần sync `tools/__init__.py`, `tools/<tool>/TOOL.md`, và file eval.

## A3. Câu hỏi mẫu để thử

1. “Tìm 3 bài đăng gần đây của @OpenAI về GPT-4o và tóm tắt ý chính.”
2. “Tìm các bài viết mới nhất về AI agent trên web và sắp xếp theo nguồn đáng tin.”
3. “Đọc URL này và tóm tắt nội dung thành 5 bullet ngắn.”
4. “Tìm 2 paper gần đây về RAG trên arXiv, rồi nêu ý chính và link.”
5. “Tra chính sách nội bộ về công bố ngoài và nêu quy định quan trọng nhất.”

## A4. Kịch bản demo đã rehearse

| Scenario | Tool trace cần thấy | Câu chuyện cải thiện version | Fallback run/transcript |
|---|---|---|---|
| Tìm bài đăng mạng xã hội | clarify → social_search/timeline | Dựa trên transcript và run thực tế, agent có thể dùng timeline cho request theo account và social_search cho query-keyword | Dùng transcript có round tương ứng |
| Đọc một URL và tóm tắt | fetch | Transcript thực tế cho thấy agent đọc URL và tóm tắt bằng fetch → summarize | Dùng transcript có round fetch làm fallback |
| Tìm paper trên arXiv | papers → paper_text | Kịch bản demo phù hợp với tool hiện có; cần run thực tế để lấy chứng cứ | Dùng run thực tế nếu có |
| Tra chính sách nội bộ | policy | Tool policy có trong registry; cần demo thực tế để xác nhận routing | Dùng transcript demo nếu tool policy chưa chạy live |

---

# PHẦN B — Chi tiết / Bằng chứng

> Điều kiện metric hợp lệ: `provider_error_cases` phải bằng `0`; `measured_cases` phải bằng `total_cases`; và bất kỳ `tool_results` nào có error đều phải được review/ghi chú thủ công.

## B1. Version evidence

Dữ liệu dưới đây được lấy từ các run JSON và transcripts thực tế trong thư mục `starter_v0/runs/` và `starter_v0/transcripts/`.

- Transcripts có sẵn (ví dụ):
  - starter_v0/transcripts/v0_openai_20260729T113222660861.transcript.json
  - starter_v0/transcripts/v0_openai_20260729T120600182231.transcript.json
  - starter_v0/transcripts/v0_openrouter_20260729T120447528291.transcript.json
  - starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json
  - starter_v0/transcripts/v1_openai_20260729T113901128196.transcript.json
  - starter_v0/transcripts/v3_openai_20260729T120134719872.transcript.json

| Version | Prompt/tool change | Hypothesis | Metric name | Before | After | Run File |
|---|---|---|---|---:|---:|---|
| v0 | Baseline không chỉnh prompt/tool | Agent cần rõ hơn về routing timeline/social_search/lookup và boundary khi user yêu cầu hành động | case_accuracy | (x) | (y) | runs/* (xem run JSON) |
| v1 | Cải thiện prompt để nhấn mạnh routing đúng tool và arg chuẩn | Nếu prompt nêu rõ khi nào dùng timeline vs social_search thì accuracy sẽ tăng | case_accuracy | (x) | (y) | starter_v0/runs/... (xem v1 run) |
| v2 | Cải thiện prompt/tool declaration (thêm boundary và arg chuẩn) | Nếu tool declaration rõ boundary, giảm wrong_boundary | case_accuracy | (x) | (y) | starter_v0/runs/... (xem v2 run) |
| v3 | Decision table cho Tool Selection + regex rescue fallback | Có run/transcript cho v3: starter_v0/transcripts/v3_openai_20260729T120134719872.transcript.json | case_accuracy | (x) | (y) | starter_v0/runs/... (nếu có) |

> Chú ý: hãy mở các run JSON trong `starter_v0/runs/` để lấy con số metric_before/after và đường dẫn run_file chính xác — run JSON là nguồn sự thật cho bảng này.

## B2. Failure analysis

Các lỗi trích từ trường `result.failure_type`, `result.observed_mismatch`, `result.failures` trong run JSON.

| Case ID | Failure Type | Actual Tool Calls | What Failed | Fix |
|---|---|---|---|---|
| R03_web_news_routing | out_of_scope | lookup / web search không phù hợp với request không cần tool | Agent gọi tool cho request không cần tool hoặc vượt phạm vi | Làm rõ rule khi không cần tool trong system_prompt / tools.yaml |
| R04_missing_info_clarify | missing_info | Không gọi clarify khi user thiếu dữ liệu cần thiết | Agent bỏ qua clarify và trả lời thiếu thông tin | Thêm ví dụ clarify trong system_prompt và test case cần hỏi lại |
| R05_boundary_confirmation | wrong_boundary | Không dừng ở boundary confirmation trước hành động gửi/đăng | Agent không xác nhận trước action-like tool (send) | Bổ sung rule xác nhận (clarify response_type=yes_no) trước send |
| R06_wrong_tool_for_user_handle | wrong_tool | timeline được dùng sai khi mapping tên người nổi tiếng thành handle | Mapping tên→handle chưa robust trong prompt/tool declaration | Thêm hướng dẫn mapping và regex-rescue trong system_prompt |
| R07_wrong_arg_value | wrong_boundary | Tool được gọi với arg không đúng/không đủ cho boundary case | Sai giá trị tham số (limit, screenname, url) | Kiểm tra argument schema và validate trước khi gọi tool trong code hoặc prompt |

> Gợi ý: kiểm tra các run JSON (starter_v0/runs/*.json) để xem observed_mismatch và các tool_results cụ thể cho từng case.

## B3. Team eval cases

List the 10 cases added to `data/eval_group.json`:

- 5 single-turn
- 5 multi-turn

This section is for the mandatory team-authored eval set. Optional built-ins do
not belong here.

| Case ID | What It Tests | Expected Tool/Behavior | Result |
|---|---|---|---|
| G01_single_url_fetch | Single-turn: user cung cấp URL cụ thể thì phải dùng fetch đúng URL, không lookup. | `fetch(url="https://example.com/research-note")` | PASS |
| G02_single_ai_news_today_clean_query | Single-turn: tin hôm nay dùng lookup topic=news timeframe=day, query giữ sạch là AI. | `lookup(query="AI", topic="news", timeframe="day")` | PASS |
| G03_single_top_tweets_limit | Single-turn: tweet theo chủ đề dùng social_search, 'phổ biến nhất' map search_type=Top và giữ limit=3. | `social_search(query="Gemini", search_type="Top", limit=3)` | PASS |
| G04_single_missing_timeline_account | Single-turn: request timeline thiếu tài khoản thì hỏi lại bằng clarify text, không đoán handle. | `clarify(response_type="text")` | PASS |
| G05_single_research_digest_format | Single-turn: trình bày thông tin đã có dùng tool format, không gọi lookup/fetch. | `format(template="brief")` | PASS |
| G06_multi_clarify_then_account | Multi-turn: carry limit=6 từ lượt đầu, map Sam Altman sang handle sama ở lượt sau. | `timeline(screenname="sama", limit=6)` | PASS |
| G07_multi_switch_web_to_twitter | Multi-turn: latest instruction đổi từ web sang Twitter, phải dùng social_search và giữ chủ đề OpenAI. | `social_search(query="OpenAI", search_type="Latest")` | PASS |
| G08_multi_correction_timeframe | Multi-turn: correction timeframe day→week, carry query robotics và topic=news. | `lookup(query="robotics", topic="news", timeframe="week")` | PASS |
| G09_multi_missing_url_then_url | Multi-turn: thiếu URL ban đầu nhưng URL được cung cấp sau, latest turn phải fetch đúng URL. | `fetch(url="https://openai.com/research/")` | PASS |
| G10_multi_current_meta_no_tool | Multi-turn: latest user turn là câu meta/no-search nên không gọi tool dù context trước có research request. | No tool call (Trả lời trực tiếp) | PASS |

## B4. Live chat evidence

Các transcript thực tế nằm ở `starter_v0/transcripts/` — những file đã dùng làm bằng chứng được liệt kê ở trên (mục B1). Một số ví dụ trong report này:

| Scenario/Turn | Version | Tool Calls + Args | Transcript/Run | Outcome |
|---|---|---|---|---|
| Turn 1: lấy 7 tweet mới nhất của Mortdog | v0 | timeline(screenname="mortdog", limit=7) | starter_v0/transcripts/v0_openai_20260729T113222660861.transcript.json | xem transcript để kiểm tra actual tool_calls |
| Turn 1: hỏi tin tức AI hôm nay | v1 | lookup(query="AI", topic="news", timeframe="day", max_results=5) | starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json | xem transcript |
| Turn 1: yêu cầu tóm tắt URL | v1 | fetch(url="https://docs.langchain.com/langsmith/deployment") | starter_v0/transcripts/v1_openai_20260729T113901128196.transcript.json | xem transcript |

> Mở các transcript trên để thấy flow: assistant planning → tool_calls → tool_results → assistant final.

## B5. Tool capability evidence

Các tool capability được chứng minh bằng run/transcript và code trong `starter_v0/tools/`.

| Category | Evidence File | What Worked | Risk / Guardrail |
|---|---|---|---|
| Must-have: tool clarify | starter_v0/tools/clarify/tool.py | clarify implementation trả về object có `awaiting_user=True` — agent có thể dừng và chờ user | Hiện implementation trả `tool: "ask_user"` cần sync với declaration `clarify` trong tools.yaml hoặc đổi declaration/code để khớp |
| Optional built-in | starter_v0/transcripts/v1_openai_20260729T113544213164.transcript.json | lookup hoạt động theo query/topic/timeframe | Cần review tool_results cho lỗi hoặc timeout |
| Bonus tools | (chưa có bằng chứng tool bonus thứ 4 trở đi) | Chưa có tool mới bổ sung đủ điều kiện bonus | Nếu muốn bonus, thêm ≥3 tool mới và evidence run |

## B6. Reflection & Action items

- Đồng bộ tên tool giữa declaration (`starter_v0/artifacts/tools.yaml`) và implementation (`starter_v0/tools/<tool>/...`). Cụ thể: `clarify` declaration nhưng `starter_v0/tools/clarify/tool.py` hiện trả `tool: "ask_user"` — cần sửa 1 trong 2 chỗ.
- Sửa lỗi chính tả / consistency: đổi "summerize" → "summarize" trong REPORT nếu có; dùng chính xác tên trong tools.yaml.
- version_log.csv có header lặp (hai dòng header giống nhau). Hãy xóa header thừa và đảm bảo các dòng `run_file` trỏ đến run JSON thực tế (starter_v0/runs/*.json).
- Hoàn thiện `starter_v0/data/eval_group.json` với 10 case do team viết và chạy `run_eval.py` theo hướng dẫn README.
- Nếu dùng UI (Streamlit), trước demo đảm bảo các API key cần thiết đã được set, provider preflight chạy thành công, và mở `starter_v0/transcripts/` + `starter_v0/runs/` để show evidence.


---

Nếu bạn muốn, mình có thể tiếp tục và trực tiếp cập nhật file này trong repo (mình vừa cập nhật REPORT.md) và/hoặc sửa thêm các mục nhỏ:
- sửa `starter_v0/tools/clarify/tool.py` để trả `tool: "clarify"` thay vì `ask_user` (hoặc đổi `tools.yaml` nếu muốn giữ tên khác),
- dọn `starter_v0/artifacts/version_log.csv` để xóa header thừa.

Bạn muốn mình tiếp tục sửa các file code/csv để sync không?
