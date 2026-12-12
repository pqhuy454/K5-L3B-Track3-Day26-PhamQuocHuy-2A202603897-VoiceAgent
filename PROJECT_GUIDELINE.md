# PROJECT GUIDELINE — Day 26 Voice Agent

Tổng hợp từ README, RUBRIC, RULES, SUBMISSION, CHECKPOINTS, docs/*, `.env.example`.
Khi mâu thuẫn, file gốc là nguồn đúng.

## 1. Thông tin bài làm

| Mục | Giá trị |
| --- | --- |
| Hình thức | Cá nhân |
| Lớp | L3B |
| Họ tên / MSSV | Phạm Quốc Huy / 2A202603897 |
| Tên repo đúng mẫu | `K5-L3B-Track3-Day26-PhamQuocHuy-2A202603897-VoiceAgent` |
| Domain | Hướng dẫn thủ tục sinh viên: xin giấy xác nhận, ký túc xá, học bổng |
| `TEAM.md` | Không cần điền (làm cá nhân) |
| Deadline | 23h59 ngày làm lab (GMT+7), coach có thể gia hạn tối đa 48 giờ |
| Nộp | Tự nộp link repo lên LMS (CI xanh) |

## 2. Mục tiêu

Voice agent hỏi đáp tiếng Việt, chạy thời gian thực trên trình duyệt (Pipecat):

- Pipeline: VAD → STT → LLM → TTS; LLM gọi tool `search_knowledge` đọc `knowledge/faq.md`.
- Chỉ trả lời theo knowledge base, không bịa. Ngoài phạm vi thì từ chối lịch sự.
- Chỉnh giọng, model, độ trễ, ngắt lời bằng `.env`, không sửa code.
- Chỉ cần sửa: `.env`, `knowledge/faq.md`, `eval/questions.json` và các file báo cáo.

## 3. Sản phẩm bắt buộc

| Sản phẩm | Điều kiện |
| --- | --- |
| `knowledge/faq.md` | ≥ 15 mục, mỗi mục bắt đầu bằng `## <câu hỏi>`; heading chứa từ khoá người dùng hay nói |
| `eval/questions.json` | ≥ 15 câu, ≥ 3 câu `"expect": null`; diễn đạt khác heading (đồng nghĩa, không dấu, văn nói) |
| `voice-agent eval` | ≥ 80% |
| `ARCHITECTURE.md` | Đủ 6 mục, không còn `TODO`; mục 4 có ≥ 3 cấu hình tuning |
| `docs/EVALUATION.md` | Đủ 4 mục, không còn `TODO`, số liệu lấy từ `logs/transcript-*.jsonl` |
| `report/README.md` | Họ tên/MSSV, lớp, domain, link video Drive, khai báo dùng AI |
| Video demo | 1–2 phút, màn hình + tiếng: 1 câu đúng, 1 câu ngoài phạm vi bị từ chối, 1 lần ngắt lời bot |
| `.env.example` / `.env` | Đổi `AGENT_NAME`, `AGENT_PERSONA`, `AGENT_GREETING`; `.env` không được commit |

Video: tải lên Google Drive, quyền "Bất kỳ ai có đường liên kết đều xem được", link dạng
`https://drive.google.com/file/d/...`. Không commit video hay file ghi âm.

## 4. Chấm điểm

| Tiêu chí | Điểm |
| --- | ---: |
| Chạy end-to-end, demo đủ 3 tình huống (video) | 25 |
| Grounding: đúng tài liệu, từ chối ngoài phạm vi, không bịa | 25 |
| Tuning có số liệu: ≥ 3 cấu hình, latency đo thật, kết luận có lý do | 20 |
| `ARCHITECTURE.md` + `EVALUATION.md` đầy đủ, khớp code | 15 |
| Chất lượng repo: CI xanh, không lộ secret, commit rõ ràng | 15 |

Bonus tối đa 10 điểm (làm ≥ 1 bài trong `docs/advanced/`, có code + test mới + số liệu
trước/sau). Tổng sau bonus không quá 100.

Trừ điểm:

| Vi phạm | Mức trừ |
| --- | --- |
| Commit API key hoặc `.env` | 0 điểm mục chất lượng repo |
| Số liệu/transcript bịa | 0 điểm các mục dùng số liệu đó |
| Sai tên repo | −5 điểm |
| Không có link video hoặc link không mở được | 0 điểm mục demo |

## 5. Quy định

- Được dùng AI, nhưng phải khai báo công cụ và phần việc trong `report/README.md`. Phải giải thích được mọi phần đã nộp.
- Latency, transcript, kết quả đánh giá phải **đo thật**, không để AI tạo số.
- Không chép KB, eval, số liệu, video của người khác. `docs/examples/` chỉ để tham khảo.
- Chỉ để API key trong `.env`. Không commit `.env`, key, file ghi âm, video.
- Transcript chỉ đưa trích đoạn vào `EVALUATION.md`, xoá thông tin cá nhân.
- Lỡ commit key: thu hồi key ở nhà cung cấp ngay. Xoá commit là chưa đủ.

## 6. Lộ trình CP1–CP5 (240 phút)

| CP | Việc | Phút | Tự kiểm tra |
| --- | --- | ---: | --- |
| 1 | Cài đặt, điền key, chạy baseline, hỏi 5 câu, ghi vấn đề quan sát | 30 | `voice-agent check --online`; nghe bot trả lời tại `localhost:7860/client` |
| 2 | Viết `faq.md` ≥ 15 mục, đổi tên/persona/greeting | 60 | `voice-agent ask "<câu>"` ra đúng mục |
| 3 | Viết `eval/questions.json` | 40 | `voice-agent eval` ≥ 80% |
| 4 | Tuning ≥ 3 cấu hình, mỗi cấu hình hỏi cùng ≥ 5 câu | 60 | `ARCHITECTURE.md` mục 4 hết `TODO`, số đo thật |
| 5 | Hỏi bằng giọng nói, điền `EVALUATION.md`, quay video, nộp | 50 | `voice-agent submission-check` báo sẵn sàng; CI xanh |
| Bonus | Một bài A–E trong `docs/advanced/` | tuỳ | test mới + số liệu trước/sau |

## 7. Lệnh (Windows PowerShell)

Cài đặt (repo đã clone sẵn, chạy trong thư mục gốc):

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
```

Nếu PowerShell chặn `Activate.ps1`: `Set-ExecutionPolicy -Scope Process RemoteSigned` rồi kích hoạt lại.
Sau đó mở `.env`, thay `OPENAI_API_KEY=sk-replace_me` bằng key thật. Python cần 3.11–3.14
(`onnxruntime` lỗi thì dùng 3.11–3.13).

Kiểm tra và chạy:

```powershell
pytest -q                          # offline
voice-agent check --online         # validate .env + thử key
voice-agent run                    # mở http://localhost:7860/client, bấm Connect
voice-agent ask "<câu hỏi>"        # xem tool search_knowledge trả gì (offline)
voice-agent eval                   # retrieval accuracy (offline)
```

Trước khi nộp:

```powershell
ruff check . ; pytest -q
voice-agent submission-check
```

## 8. Tham số `.env` dùng khi tuning

Mỗi lần chỉ đổi **một** tham số, hỏi lại cùng bộ câu, ghi vào `ARCHITECTURE.md` mục 4.
Đổi `.env` xong thì tắt và chạy lại `voice-agent run`.

| Nhóm | Biến | Gợi ý thử |
| --- | --- | --- |
| Turn-taking | `VAD_STOP_SECS` (mặc định 0.2) | 0.2 / 0.6 / 1.0 |
| LLM | `LLM_MODEL`, `LLM_MAX_TOKENS`, `LLM_TEMPERATURE` | `gpt-4.1-mini` vs `gpt-4.1`; 150 / 300 |
| KB | `KB_TOP_K`, `KB_MIN_SCORE` | 1 / 3 |
| STT | `STT_PROVIDER` | `deepgram` (cần `DEEPGRAM_API_KEY`) |
| TTS | `TTS_VOICE`, `TTS_SPEED` (0.25–1.5), `TTS_INSTRUCTIONS` | tiếng Việt nghe dễ ở 0.9–1.1 |
| Ngắt lời | `ALLOW_INTERRUPTIONS`, `VAD_CONFIDENCE` | dùng tai nghe để tránh bot tự ngắt |

Latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot. Đọc dòng `TTFB` trong log
terminal hoặc bấm giờ. Ghi rõ phần cứng/mạng khi đo.

## 9. Mẫu ghi `faq.md`

- Mỗi mục: `## <câu hỏi>` rồi đoạn trả lời ngắn (vài câu, dễ đọc thành giọng).
- Retrieval so khớp heading nặng hơn phần trả lời → heading chứa từ khoá người dùng hay nói.
- Chỉ ghi thông tin kiểm chứng được từ nguồn thật. Không ghi dữ liệu thay đổi hằng ngày hoặc dữ liệu cá nhân.
- Bot nói "chưa có thông tin" với câu có trong KB: dùng `voice-agent ask` xem điểm, hạ `KB_MIN_SCORE` hoặc thêm từ khoá vào heading.

## 10. Checklist nộp bài

- [ ] Tên repo đúng mẫu ở mục 1
- [ ] `faq.md` ≥ 15 mục; `eval` ≥ 15 câu, ≥ 3 ngoài phạm vi; eval ≥ 80%
- [ ] `ARCHITECTURE.md`, `docs/EVALUATION.md` không còn `TODO`
- [ ] `ruff check .` và `pytest -q` pass; CI xanh trên GitHub
- [ ] `voice-agent submission-check` báo sẵn sàng
- [ ] `report/README.md`: thông tin người nộp, link video, khai báo AI
- [ ] Mở link video bằng cửa sổ ẩn danh vẫn xem được
- [ ] Không có `.env`, API key, file ghi âm/video trong repo
- [ ] Đã nộp link repo lên LMS

## 11. Sự cố thường gặp

| Triệu chứng | Cách xử lý |
| --- | --- |
| `check --online` báo thiếu/từ chối key | Sửa `.env`, không để `sk-replace_me`; kiểm tra credit |
| Mở trang nhưng không nghe gì | Cho phép micro; dùng `localhost`, không dùng IP |
| Bot cắt lời khi ngập ngừng | Tăng `VAD_STOP_SECS` (0.6–1.0) |
| Bot tự ngắt vì tiếng loa | Dùng tai nghe hoặc `ALLOW_INTERRUPTIONS=false` |
| Lỗi 401 / 429 | Key sai hoặc hết quota |

## 12. Nguyên tắc làm việc với trợ lý

1. Vừa hướng dẫn vừa viết giải pháp.
2. Trợ lý đưa lệnh, **bạn tự chạy**; không tự chạy terminal khi chưa được đồng ý.
3. Bám file này.
4. Chỗ chưa rõ hoặc mâu thuẫn thì hỏi lại.
5. Không tạo, sửa, ghi đè, xoá file khi chưa được đồng ý.
6. Giữ nguyên cấu trúc, đề mục, định dạng của các file báo cáo `.md` gốc.
