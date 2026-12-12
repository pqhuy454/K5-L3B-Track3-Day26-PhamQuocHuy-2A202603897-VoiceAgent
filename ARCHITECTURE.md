# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Domain: hướng dẫn thủ tục sinh viên của "Trường Đại học VinUni", gồm xin giấy xác nhận sinh viên,
đăng ký ký túc xá và học bổng. Người dùng mục tiêu là sinh viên cần tra thủ tục nhanh bằng giọng
nói. Phạm vi: chỉ trả lời 16 mục trong `knowledge/faq.md`; câu ngoài phạm vi (giá vàng, thời tiết,
học phí, nấu ăn...) bị từ chối. **Lưu ý:** toàn bộ nội dung `knowledge/faq.md` (phí, hạn, mức học
bổng, địa điểm) là dữ liệu giả lập do AI soạn mẫu, không phải quy định thật của trường; tên trường
chỉ dùng làm bối cảnh cho bài lab.

Transcript mỗi phiên ghi ở `logs/transcript-<session>.jsonl` (chỉ văn bản).

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `STT_PROVIDER=deepgram` | Không dùng OpenAI; key hợp lệ; TTFB ~0.44 s (đã gồm thời gian chờ VAD). Nghe tiếng Việt khá, lệch ở một số âm ("ký trúc xá") nhưng retrieval vẫn bắt đúng |
| LLM | `claude-haiku-5-5` qua proxy `api.fableaiapi.com`, giao thức OpenAI-compatible | `LLM_PROVIDER=openai`, `LLM_BASE_URL=https://api.fableaiapi.com/v1`, `LLM_TEMPERATURE=0.0`, `LLM_MAX_TOKENS=300` | Key Anthropic chính thức không dùng được, proxy chạy được cả hai giao thức; code chỉ truyền `base_url` cho nhánh `openai` nên chọn giao thức này. Model nhỏ, hỗ trợ function calling |
| TTS | Cartesia, model mặc định của Pipecat | `TTS_PROVIDER=cartesia`, `TTS_MODEL` để trống, `TTS_VOICE=097283b8-f785-42e2-bbf0-83738e0be65a` | TTFB ~0.2 s; không dùng OpenAI |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Giá trị khuyến nghị của Pipecat; `0.6` làm STT chậm thêm ~0.4 s mà không thấy lợi ích trong các câu đã thử |
| Knowledge base | `knowledge/faq.md`, 16 mục, dữ liệu giả lập | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm từ khoá có IDF; heading chứa từ đồng nghĩa để eval offline đạt 88% (15/17) |

## 3. Grounding và an toàn

System prompt (`src/voice_agent/prompts.py`) bắt buộc: trả lời bằng tiếng Việt, tối đa 3 câu ngắn,
không markdown; bot không có kiến thức riêng ngoài tài liệu và với mọi câu hỏi (kể cả câu có vẻ
ngoài chủ đề như thời tiết, nấu ăn) phải gọi tool `search_knowledge` trước khi trả lời, chỉ dùng
thông tin tool trả về và không thêm chi tiết nào tool không nói.

Khi tool trả `found=false`, bot chỉ nói "Xin lỗi, mình chưa có thông tin này trong tài liệu" rồi
gợi ý hỏi về chủ đề của tài liệu; không được nêu tên website, ứng dụng, phòng ban hay cách làm nào
không có trong tài liệu. Câu chào, cảm ơn, tạm biệt thì trả lời tự nhiên; câu không nghe rõ thì hỏi
lại một câu ngắn.

Cách tránh bịa: prompt cấm kiến thức riêng, tool chỉ trả dữ liệu từ KB, `found=false` không kèm
dữ liệu, `LLM_TEMPERATURE=0.0`. Giới hạn đã đo: trong phiên đánh giá cuối, 13 trên 17 lượt có lệnh
gọi tool; bot vẫn có lúc thêm chi tiết ngoài KB (Q1 luôn nói "nghĩa vụ quân sự"); và câu "thời tiết
Hà Nội ngày mai" nhận điểm retrieval 0.273 nên tool trả nhầm một mục, chỉ nhờ LLM mà bot từ chối
đúng. Chi tiết ở `docs/EVALUATION.md`.

Log và quyền riêng tư: transcript chỉ ghi văn bản (`role`, `text`, thời gian), không ghi audio và
không ghi API key (`src/voice_agent/transcript.py`). Thư mục `logs/` và file `.env` nằm trong
`.gitignore`, không được commit.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

Cách đo thực tế: đọc TTFB trong log terminal, cộng STT + tổng các lần gọi LLM của lượt đó + TTS.
TTFB của STT tăng đúng bằng mức tăng `VAD_STOP_SECS` (0.46 s ở 0.2 → 0.85 s ở 0.6), nên đã gồm thời
gian chờ VAD và không cộng VAD thêm lần nữa. Đây là ước tính, không phải bấm giờ tai-nghe. Bộ 5
câu: giấy xác nhận để làm gì, tiền phòng ký túc xá, điểm học bổng khuyến khích, khi nào mở đăng ký
nội trú, thời tiết Hà Nội (câu ngoài phạm vi). "Đúng / tổng" tính cả câu từ chối đúng; lệch nhỏ ghi
ở cột nhận xét.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline: Haiku 5.5, `VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300`, `LLM_TEMPERATURE=0.3`, prompt gốc | 4.90 | 0 | 5/5 | Thêm "quân sự"; câu thời tiết gợi ý nguồn ngoài |
| 1 | `LLM_MODEL=claude-haiku-4-5-20251001` | 5.46 | 0 | 5/5 | Không nhanh hơn: mỗi lần gọi LLM vẫn ~2 s. Proxy đo bằng curl: byte đầu trung bình 3.07 s cho một câu 5 chữ |
| 2 | `VAD_STOP_SECS=0.6` | 5.13 | 0 (1 lần tách câu do ngừng 2.2 s) | 5/5 | STT +0.4 s, không chặn được lần ngừng 2.2 s; câu phí ký túc xá có thêm câu thừa "chứ không đóng hàng tháng" |
| 3 | `LLM_TEMPERATURE=0.0` | 4.73 | 0 | 5/5 | Câu phí ký túc xá không còn câu thừa như ở #2; vẫn còn "quân sự" và gợi ý `weather.com` |
| 4 | Prompt v1: siết quy tắc 3 và 4, `LLM_TEMPERATURE=0.0` | 4.93 | 0 | 4/5 | Câu học phí hết bịa phòng ban; câu phở bò vẫn trả công thức, câu thời tiết vẫn gợi ý website |
| 5 | Prompt v2: quy tắc 3 mạnh hơn ("không có kiến thức riêng"), `LLM_TEMPERATURE=0.0` | 5.74 (trung vị 10 lượt, có lượt 16 s do proxy đứng) | 0 | 10/10 lượt | Câu phở bò từ chối 5/5 lần hỏi lại; hết website ngoài; "quân sự" vẫn còn. Hỏi 10 lượt thay vì 5 nên latency chỉ để tham khảo |

Phiên đánh giá cuối (17 câu, cấu hình chốt): latency trung bình 6.78 s, trung vị 7.24 s. Dao động
giữa các phiên 4.7–6.8 s nằm trong dao động của proxy, nên không kết luận cấu hình nào nhanh hơn.

Kết luận cấu hình chốt và trade-off: chọn Haiku 5.5, `VAD_STOP_SECS=0.2`, `LLM_TEMPERATURE=0.0`,
prompt v2. Latency (~5–7 s) vượt xa mục tiêu dưới 1 giây của tài liệu; phần lớn (khoảng 80–90%) là
LLM qua proxy, STT và TTS chỉ ~0.44 s và ~0.22 s, nên không giảm được bằng `.env`. Muốn nhanh hơn
cần LLM nhanh hơn (endpoint chính thức hoặc nhà cung cấp khác), việc này chưa làm. Cải thiện chất
lượng đo được là ở prompt: bot từ chối đúng 4/4 câu ngoài phạm vi trong phiên cuối. Trade-off: prompt
chặt hơn không loại được việc LLM thêm chi tiết nhỏ ("quân sự") và không bảo đảm lượt nào cũng gọi
tool.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: 4/4 câu ngoài phạm vi trong phiên `09cda19c` bị từ chối đúng (giá vàng, thời tiết, học phí, phở bò) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Một phần: gặp 6 lượt STT nghe lệch nhẹ ("ký trúc xá", "Ồ sơ"...) nhưng bot vẫn trả đúng nhờ retrieval không dấu; chưa gặp lượt nào bot hỏi lại |
| Người dùng ngắt lời | Bot dừng ngay, lắng nghe câu mới | Có: phiên `0527413e` ghi `interrupted: true` ở một lượt bot bị ngắt; sẽ quay lại trong video demo |
| Provider lỗi 401/429/timeout | Báo lỗi rõ trong log; không chạy với key hỏng | Một phần: gặp 401 thật (Anthropic chính thức, Deepgram key bị vô hiệu hoá) và `voice-agent check --online` báo ngay. Chưa thử 429 hoặc timeout giữa phiên; trong phiên có lần proxy mất 12.97 s cho một lượt, bot vẫn trả lời |
| Người dùng im lặng lâu | Hỏi "Bạn còn câu hỏi nào không?" rồi kết thúc | Chưa kiểm tra, chưa cài cơ chế (bài nâng cao D chưa làm) |

## 6. Reproducibility

- Python 3.14.4, `pipecat-ai` 1.18.0.
- Môi trường chạy: Ubuntu 26.04.1 LTS trên WSL2 (Windows 11), 12 CPU, 15 GiB RAM. Chạy trực tiếp
  trên Windows bị Application Control chặn DLL `loudness` của Pipecat, nên dùng WSL2.
- Model: `claude-haiku-5-5` qua proxy OpenAI-compatible; STT Deepgram `nova-3`; TTS Cartesia model
  mặc định.
- Lệnh chạy: `voice-agent run`, mở <http://localhost:7860/client>, dùng tai nghe.
- Đo latency: log terminal `TTFB` của STT/LLM/TTS, ghi bằng `voice-agent run 2>&1 | tee <file>`;
  tool gọi in dạng `tool=search_knowledge query=... found=... top_score=...`.
- Mạng: các lần gọi LLM qua proxy dao động 2.4–4.0 s (đo bằng curl); không ghi nhận loại kết nối.
- Kiểm tra offline: `pytest -q` (53 test), `voice-agent eval` (88%).
