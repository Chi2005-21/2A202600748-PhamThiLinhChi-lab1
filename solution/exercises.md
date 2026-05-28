# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature = 0.0, câu trả lời rất nhất quán, có xu hướng lặp lại hoặc chọn từ ngữ an toàn nhất. Khi temperature tăng lên 0.5 → 1.0, câu trả lời trở nên đa dạng, sáng tạo hơn, đôi khi có yếu tố bất ngờ. Ở temperature = 1.5, câu trả lời có thể thiếu mạch lạc, thậm chí xuất hiện từ ngữ lạ hoặc nội dung không liên quan. Nói chung, nhiệt độ càng cao thì tính ngẫu nhiên càng lớn, giúp tạo ra sự mới mẻ nhưng cũng dễ sai lệch.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature ≈ 0.3 hoặc thấp hơn (ví dụ 0.2). Vì trong hỗ trợ khách hàng, cần câu trả lời chính xác, nhất quán, tránh bịa đặt thông tin hoặc thay đổi ý nghĩa giữa các lần hỏi cùng một vấn đề. Nhiệt độ thấp giúp giảm thiểu rủi ro sai sót, tăng độ tin cậy.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Mỗi lần gọi trung bình 350 token đầu ra. Với 10.000 người × 3 lần = 30.000 lần gọi/ngày.
Tổng token đầu ra = 30.000 × 350 = 10.500.000 token ≈ 10.500 nghìn token.
Chi phí GPT-4o: 10.500 × 0.010=105/ngày.
Chi phí GPT-4o-mini: 10.500 × 0.0006=6.3/ngày.
GPT-4o đắt hơn khoảng 16,7 lần so với mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Dùng GPT-4o (xứng đáng): Khi cần chất lượng suy luận cao, ví dụ chẩn đoán y tế sơ bộ, phân tích hợp đồng pháp lý, sinh code phức tạp – nơi sai sót có thể gây hậu quả lớn.
Dùng GPT-4o-mini (tốt hơn): Các tác vụ đơn giản, khối lượng lớn như phân loại cảm xúc cơ bản, tóm tắt tin tức ngắn, chatbot trả lời câu hỏi thường gặp (FAQ) – yêu cầu nhanh, rẻ, không cần độ chính xác tuyệt đối

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming đặc biệt quan trọng trong các ứng dụng tương tác thời gian thực như chatbot trực tuyến, trợ lý giọng nói, hoặc soạn thảo nội dung (viết code, email) – người dùng muốn thấy phản hồi từng phần để biết hệ thống đang làm việc, tạo cảm giác nhanh và mượt mà.
Non‑streaming phù hợp khi cần toàn bộ kết quả trước khi xử lý tiếp, ví dụ gọi API một lần để lấy toàn bộ bản tóm tắt văn bản, hoặc trong các pipeline xử lý hàng loạt (batch) mà không có người dùng chờ đợi trực tiếp. Non‑streaming cũng đơn giản hơn trong việc parse và lưu trữ kết quả.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
