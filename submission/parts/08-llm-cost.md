## 8. Chi phí LLM

Chi phí do LiteLLM ghi theo từng virtual key (nguồn: `/key/list`, đo 2026-12-16). `embed` chạy cục bộ nên chi phí 0.

### Mô hình đã dùng (khai báo trung thực theo từng giai đoạn)
| Giai đoạn | Mô hình `llm` | Nhà cung cấp | Ghi chú |
|---|---|---|---|
| CP1 đến hết CP4 (kiểm hạ tầng, `cp1-core`, `cp4-knowledge`) | `claude-haiku-4.5` | OpenRouter | trả phí; 56 yêu cầu |
| Thử khi hết credit OpenRouter (2026-12-15 đến 16) | `openai/gpt-oss-120b`, `qwen3.8-27b` | Groq, gói miễn phí | gpt-oss-120b đạt #4, #7, #9, #10 nhưng lỗi #2, #3, #5, #8; qwen3.8-27b làm #4 chập chờn và vướng giới hạn token mỗi phút |
| Thử thêm | `qwen3.8-max:free`, `qwen3.7-max:free` | cổng bên thứ ba (miễn phí) | 8/10 ca; #7 (ca an toàn) lỗi 4/4 lần vì mô hình sinh sai tham số công cụ, #2 không ổn định; không chọn |
| **Lần chạy nộp bài (2026-12-16)** | **`claude-haiku-5-5`** | **Anthropic API trực tiếp** | **10/10 ca đạt trong 1 lần chạy, `evidence/cp7-make-test-20261216-151101.txt`; `cp6-observability` 0 lỗi** |

Đề cho nhóm tự chọn mô hình (cần tool calling, tiếng Việt tốt, context ≥ 32k). Bằng chứng nộp cuối cùng chạy bằng đúng một mô hình: `claude-haiku-5-5`. Lần chạy 10/10 diễn ra trước PR #19 (sửa lời nhắc `get_lineage`); ca #2 vẫn đạt trước đó, và `make test` 3 lần trên `main` mới là bằng chứng chính thức cuối.

### Chi tiêu theo mô hình (LiteLLM `/spend/logs`, đo 2026-12-16)
| Mô hình | Yêu cầu | Token vào | Token ra | Chi LiteLLM ghi (USD) | Chi phí thực |
|---|---|---|---|---|---|
| `anthropic/claude-haiku-5-5` | 33 | 126.017 | 10.393 | 0,178 | khoảng 0,18 (tính theo đơn giá Haiku trong cấu hình) |
| `openrouter/anthropic/claude-haiku-4.5` | 56 | 100.383 | 7.638 | 0,126 | khoảng 0,13 |
| `groq/openai/gpt-oss-120b` | 176 | 290.350 | 24.005 | 0,289 | 0 (gói miễn phí) |
| `groq/qwen/qwen3.8-27b` | 77 | 155.035 | 7.299 | 0,177 | 0 (gói miễn phí) |
| `qwen3.8-max:free`, `qwen3.7-max:free` | 49 | 168.750 | 6.953 | 0,203 | 0 (gói miễn phí) |

- **Chi phí thực của cả dự án khoảng 0,31 USD** (hai dòng Haiku). Các dòng miễn phí vẫn bị LiteLLM tính theo giá Haiku vì `infra/litellm/config.yaml` đặt đơn giá Haiku cho alias `llm`, nên con số "chi LiteLLM ghi" cao hơn chi phí thực.
- Đơn giá trong cấu hình là của Haiku 4.5 (1 USD/triệu token vào, 5 USD/triệu token ra); chưa đối chiếu bảng giá chính thức của Haiku 5.5, nên chi phí Haiku 5.5 là ước tính.

| Virtual key | Ngân sách | Đã chi (USD, theo đơn giá cấu hình) |
|---|---|---|
| agent-api | 1,0 | 0,984659 |
| research-agent | 0,5 | 0,011471 |
| pipeline | 0,5 | 0 |
| mcp-knowledge | 0,5 | 0 |

- Ngân sách mỗi key được LiteLLM thực thi (`max_budget`); vượt ngân sách trả lỗi thay vì chi tiếp. Khóa `agent-api` đã gần chạm trần chỉ vì các lượt chạy miễn phí bị tính theo giá Haiku; cần đặt lại hoặc nâng ngân sách trước khi chạy `make test` thêm.
- **Giới hạn của gói miễn phí Groq (đo thật 2026-12-16):** `openai/gpt-oss-120b` chỉ cho **100 yêu cầu mỗi ngày**; gói miễn phí không đủ cho `make test` 3 lần nên chuyển sang mô hình trả phí.
- **Rủi ro vận hành đã gặp:** OpenRouter từ chối yêu cầu (402) khi số dư thấp dù ngân sách LiteLLM còn; gói miễn phí của Groq có giới hạn token mỗi phút; mô hình Qwen qua cổng bên thứ ba sinh sai tham số công cụ ở ca an toàn #7.
