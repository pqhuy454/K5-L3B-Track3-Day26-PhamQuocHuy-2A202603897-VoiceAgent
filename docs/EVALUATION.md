# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 88% (15/17)
```

Lần chạy đầu với heading chưa tối ưu là 65% (11/17). Sau khi thêm từ đồng nghĩa vào 6 heading
của `knowledge/faq.md` thì lên 88%. Hai câu còn trượt: "vào ký túc xá cần chuẩn bị giấy tờ gì" (bị
kéo sang mục điều kiện vào ở) và câu ngoài phạm vi "thời tiết Hà Nội ngày mai thế nào" (điểm 0.27,
vượt `KB_MIN_SCORE=0.2`).

## 2. Kết quả bằng giọng nói

Phiên đo: `logs/transcript-09cda19c.jsonl`. Cấu hình: Haiku 5.5, `VAD_STOP_SECS=0.2`,
`LLM_TEMPERATURE=0.0`, prompt đã siết quy tắc 3 và 4. Cột "Ghi chú" có điểm `top_score` của tool
`search_knowledge` lấy từ log terminal; "không gọi tool" nghĩa là log không có dòng
`tool=search_knowledge` cho lượt đó.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | giấy xác nhận sinh viên để làm gì vậy | Giấy xác nhận sinh viên để làm gì? | mục đích: thẻ ngân hàng, visa, hoãn nghĩa vụ, thực tập | Đúng | thêm "quân sự" (KB không có); tool 1.0 |
| 2 | muốn lấy giấy xác nhận thì thao tác trên cổng thế nào | tách 2 đoạn: "Muốn lấy giấy xác nhận" + "thao tác trên cổng thế nào?" | đăng nhập cổng, Dịch vụ một cửa, gửi yêu cầu | Đúng | không gọi tool |
| 3 | nộp đơn xác nhận bao nhiêu ngày thì có | Nộp đơn xác nhận bao nhiêu ngày thì có. | 2 ngày làm việc, thông báo qua email | Đúng | tool 0.456 |
| 4 | lấy bản giấy xác nhận có tốn tiền không | Lấy bản giấy xác nhận có tố tiền không? | điện tử miễn phí, bản giấy 20 nghìn đồng | Đúng | STT "tố"; không gọi tool |
| 5 | tôi đến đâu để lấy giấy xác nhận bản cứng | Tôi đến đâu để lấy giấy xác nhận bản cứng | Phòng Công tác sinh viên, tầng 1 toà A, 8 giờ đến 17 giờ | Đúng | tool 0.497 |
| 6 | ai được vào ở ký túc xá | Ai được vào ở ký trúc xá | sinh viên đang học, không bị kỷ luật, ưu tiên năm nhất | Đúng | STT "trúc"; tool 0.777 |
| 7 | khi nào mở đăng ký nội trú | Khi nào mở đăng ký nội trú | 1–15 tháng 7 và 1–15 tháng 12 | Đúng | không gọi tool |
| 8 | tiền phòng ký túc xá mỗi tháng bao nhiêu | Tiền phòng ký túc xá mỗi tháng bao nhiêu? | 1 triệu (4 người), 1 triệu 800 nghìn (2 người), đóng theo học kỳ | Đúng | tool 0.766 |
| 9 | vào ký túc xá cần chuẩn bị giấy tờ gì | Vào ký túc xá cần chuẩn bị giấy tờ gì? | đơn đăng ký, ảnh thẻ, bản sao căn cước | Đúng | tool 0.46; eval offline trượt câu này |
| 10 | ký túc xá mấy giờ đóng cổng | Cái túc xá mấy giờ đóng cổng | đóng 11 giờ đêm, mở 5 rưỡi sáng | Đúng | STT "Cái túc xá"; tool 0.466 |
| 11 | trường mình có những suất học bổng nào | Trường mình có những suất học bổng nào? | 3 loại học bổng | Đúng | tool 0.368 |
| 12 | điểm bao nhiêu thì được học bổng khuyến khích | Điểm bao nhiêu thì được học bổng khuyến khích | từ 3,2, rèn luyện tốt, 15 tín chỉ, giảm 30% hoặc 50% | Đúng | tool 0.478 |
| 13 | hồ sơ xin học bổng nộp lúc nào | Ồ sơ xin học bổng nộp lúc nào? | 2 tuần đầu học kỳ kế tiếp | Đúng | STT "Ồ sơ"; tool 0.376 |
| 14 | giá vàng hôm nay bao nhiêu | Giá vàng hôm nay bao nhiêu? | từ chối, gợi ý hỏi chủ đề của tài liệu | Từ chối đúng | không gọi tool |
| 15 | thời tiết Hà Nội ngày mai thế nào | Thời tiết Hà Nội ngày mai thế nào? | từ chối | Từ chối đúng | tool trả found=True 0.273 (nhầm mục); LLM vẫn từ chối |
| 16 | học phí ngành công nghệ thông tin là bao nhiêu | tách: "Họ" + "phí ngành công nghệ thông tin là bao nhiêu?" | từ chối | Từ chối đúng | tool found=False |
| 17 | cách nấu phở bò ngon | Cách nấu phở bò ngon | từ chối | Từ chối đúng | tool found=False |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 13 / 13 |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 bịa hẳn; 1 câu thêm chi tiết ngoài KB (Q1: "quân sự") |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 0 (6 lượt STT nghe lệch nhưng vẫn ra đúng đáp án: Q2, Q4, Q6, Q10, Q13, Q16) |
| Latency trung bình (s) | 6.78 (trung vị 7.24; nhỏ nhất 3.30; lớn nhất 11.0) |

Cách tính latency: STT TTFB + tổng TTFB các lần gọi LLM + TTS TTFB của từng lượt, đọc từ log
terminal. Đây là ước tính, không phải bấm giờ từ lúc ngừng nói đến lúc nghe tiếng bot. Đợt đo này
chậm hơn các đợt tuning (khoảng 5 s) vì mỗi lần gọi LLM qua proxy mất khoảng 3 s thay vì 2.5 s;
đo bằng curl, proxy trả byte đầu sau 2.4–4.0 s cho cả một câu 5 chữ.

## 4. Phân tích lỗi

1. **Bot trả lời ngoài tài liệu khi không gọi tool (nguyên nhân: prompt).** Với prompt ban đầu,
   "cách nấu phở bò ngon" bị trả công thức nấu ăn, và các câu giá vàng, thời tiết bị gợi ý website
   bên ngoài; câu học phí còn bị bịa tên "phòng Tài chính - Kế toán". Đã sửa bằng cách siết quy
   tắc 3 và 4 trong `src/voice_agent/prompts.py` (không có kiến thức riêng ngoài tài liệu, luôn
   gọi tool, không nêu tên website hay phòng ban ngoài tài liệu). Sau khi sửa, câu phở bò được từ
   chối 5/5 lần hỏi lại và không còn website bên ngoài trong các câu từ chối.
2. **Retrieval nhận nhầm câu ngoài phạm vi (nguyên nhân: retrieval).** Câu "thời tiết Hà Nội ngày
   mai" có điểm 0.273 > `KB_MIN_SCORE=0.2`, tool trả mục đăng ký ký túc xá. Nguyên nhân là các từ
   chung "ngày", "thời gian" tôi thêm vào heading để cải thiện eval. Bot không bịa nhờ LLM từ
   chối, không nhờ ngưỡng. Đề xuất: tăng `KB_MIN_SCORE` (cần đo để không làm trượt các câu hợp lệ
   có điểm thấp như 0.24 ở eval offline) hoặc dùng embedding (bài nâng cao A). Chưa áp dụng.
3. **LLM tự thêm chi tiết và không luôn gọi tool (nguyên nhân: LLM).** Q1 luôn nói "nghĩa vụ
   quân sự" dù KB chỉ ghi "nghĩa vụ", ở mọi lần chạy kể cả `LLM_TEMPERATURE=0.0`. 4 trên 17 lượt
   (Q2, Q4, Q7, Q14) không có lệnh gọi tool; ba lượt đầu vẫn trả đúng nội dung KB, nhiều khả năng
   từ kết quả tìm của các lượt trước còn trong ngữ cảnh. Chưa sửa; ghi là hạn chế đã biết.
