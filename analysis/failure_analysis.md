# Failure Analysis - Lab 18: Production RAG

**Nhóm:** Ngô Thị Ngọc Ánh  
**Thành viên:** Ngô Thị Ngọc Ánh

---

## RAGAS Scores

Ghi chú: `reports/naive_baseline_report.json` hiện có `num_questions = 0` và tất cả metric bằng `0.0`, nhiều khả năng do baseline/RAGAS fallback chưa chạy thành công với đầy đủ điều kiện runtime. Bảng dưới đây vẫn dùng đúng số liệu report hiện có.

| Metric | Naive Baseline | Production | Δ |
|--------|---------------:|-----------:|--:|
| Faithfulness | 0.0000 | 0.6333 | +0.6333 |
| Answer Relevancy | 0.0000 | 0.5968 | +0.5968 |
| Context Precision | 0.0000 | 0.9417 | +0.9417 |
| Context Recall | 0.0000 | 0.8000 | +0.8000 |

## Bottom-5 Failures

### #1
- **Question:** Nếu cần mua một chiếc laptop 30 triệu cho nhân viên mới, ai phê duyệt và cần gì từ phòng CNTT?
- **Expected:** Laptop 30 triệu nằm trong khoảng 5-50 triệu nên cần Giám đốc phòng ban phê duyệt. Mua sắm thiết bị CNTT cần xác nhận cấu hình kỹ thuật từ phòng CNTT trước khi đề xuất. Vì trên 10 triệu, cần đính kèm ít nhất 3 báo giá.
- **Got:** Không tìm thấy.
- **Worst metric:** Faithfulness = 0.0000
- **Error Tree:** Output sai -> Context chưa đủ/không được LLM sử dụng đúng -> Query multi-hop cần kết hợp giá trị đơn hàng + loại thiết bị CNTT + yêu cầu báo giá -> lỗi ở retrieval/answer generation.
- **Root cause:** Câu hỏi cần ghép nhiều điều kiện trong cùng tài liệu mua sắm. Pipeline có thể retrieve chưa đủ phần bảng phê duyệt và phần lưu ý đặc biệt, hoặc prompt fallback trả "Không tìm thấy" khi context không bao phủ đủ.
- **Suggested fix:** Tăng recall bằng hierarchical parent return, giữ nguyên bảng markdown khi chunking, tăng `HYBRID_TOP_K`, và thêm prompt yêu cầu tổng hợp nhiều đoạn context thay vì chỉ trả lời khi một đoạn chứa đủ mọi thông tin.

### #2
- **Question:** Một nhân viên Senior có 9 năm thâm niên được nghỉ bao nhiêu ngày phép năm và lương trong khoảng nào?
- **Expected:** Theo chính sách v2024: 15 ngày cơ bản + 3 ngày thâm niên = 18 ngày phép. Lương Senior P3-P4 là 20-35 triệu VNĐ/tháng.
- **Got:** Không tìm thấy.
- **Worst metric:** Faithfulness = 0.0000
- **Error Tree:** Output sai -> Context cần đến từ 2 tài liệu khác nhau -> Query cần phép năm v2024 + bảng lương 2024 -> lỗi ở multi-hop retrieval.
- **Root cause:** Câu hỏi yêu cầu kết hợp chính sách nghỉ phép và bảng lương. Nếu reranker chỉ giữ top-3, một trong hai tài liệu quan trọng có thể bị loại.
- **Suggested fix:** Với câu hỏi multi-hop, giữ nhiều context hơn sau rerank hoặc nhóm context theo source khác nhau. Có thể thêm metadata category/source và tránh để top-3 đều đến từ cùng một tài liệu.

### #3
- **Question:** Lương thử việc của nhân viên Junior mức cao nhất là bao nhiêu?
- **Expected:** Junior cao nhất là 20.000.000 VNĐ/tháng. Lương thử việc = 85% x 20.000.000 = 17.000.000 VNĐ/tháng.
- **Got:** Không tìm thấy.
- **Worst metric:** Faithfulness = 0.0000
- **Error Tree:** Output sai -> Context có thể thiếu bảng lương hoặc quy định 85% -> Query cần tính toán số học đơn giản -> lỗi ở retrieval và reasoning.
- **Root cause:** Câu hỏi cần lấy mức lương Junior trong bảng và nhân với 85%. Nếu bảng markdown bị chunk không tốt hoặc model không được yêu cầu tính toán, câu trả lời dễ rơi về fallback.
- **Suggested fix:** Giữ table nguyên vẹn trong structure-aware chunking, thêm hướng dẫn trong prompt cho phép tính toán trực tiếp từ context, và bổ sung ví dụ few-shot cho câu hỏi numeric.

### #4
- **Question:** Thâm niên bao nhiêu năm thì được cộng thêm ngày phép?
- **Expected:** Theo chính sách v2024 hiện hành, nhân viên có thâm niên từ 3 năm trở lên được cộng thêm 1 ngày phép cho mỗi 3 năm. Chính sách cũ v2023 yêu cầu 5 năm.
- **Got:** Không tìm thấy.
- **Worst metric:** Faithfulness = 0.0000
- **Error Tree:** Output sai -> Context có khả năng retrieve lẫn v2023/v2024 hoặc thiếu đoạn version hiện hành -> Query cần xử lý version conflict -> lỗi ở version-aware retrieval.
- **Root cause:** Corpus có cả chính sách nghỉ phép 2023 và 2024. Nếu retrieval/rerank không ưu tiên văn bản hiện hành, answer generation có thể không tự tin hoặc không đủ context để trả lời.
- **Suggested fix:** Trích xuất metadata `version`, `effective_date`, `status`; ưu tiên văn bản hiện hành trong rerank; thêm rule prompt "nếu có nhiều phiên bản, chọn phiên bản mới nhất/hiện hành".

### #5
- **Question:** Bao lâu phải đổi mật khẩu một lần?
- **Expected:** Theo chính sách hiện hành v2.0, mật khẩu phải được thay đổi mỗi 120 ngày. Chính sách cũ yêu cầu 90 ngày nhưng đã bị thay thế.
- **Got:** Không tìm thấy.
- **Worst metric:** Faithfulness = 0.0000
- **Error Tree:** Output sai -> Context cần phân biệt `mat_khau_v1` và `mat_khau_v2` -> Query cần chọn bản hiện hành -> lỗi ở metadata/version filtering.
- **Root cause:** Có hai tài liệu mật khẩu với thông tin mâu thuẫn 90 ngày và 120 ngày. Pipeline chưa có cơ chế bắt buộc chọn bản hiện hành hoặc giải thích bản cũ đã bị thay thế.
- **Suggested fix:** Enrichment nên extract metadata trạng thái văn bản; reranker cộng điểm cho source/version hiện hành; prompt yêu cầu nêu rõ phiên bản cũ nếu có mâu thuẫn.

## Case Study (cho presentation)

**Question chọn phân tích:** Một nhân viên Senior có 9 năm thâm niên được nghỉ bao nhiêu ngày phép năm và lương trong khoảng nào?

**Error Tree walkthrough:**
1. Output đúng? -> Không, hệ thống trả "Không tìm thấy" dù corpus có đủ thông tin.
2. Context đúng? -> Chưa chắc đủ. Câu hỏi cần ít nhất 2 context: `nghi_phep_nam_v2024.md` và `bang_luong_2024.md`.
3. Query rewrite OK? -> Chưa có query rewrite hoặc decomposition, nên câu hỏi multi-hop bị xử lý như truy vấn đơn.
4. Fix ở bước: Retrieval/reranking. Cần giữ context đa nguồn và thêm rule xử lý câu hỏi tính toán.

**Nếu có thêm 1 giờ, sẽ optimize:**
- Thêm metadata `source`, `version`, `effective_date`, `category` vào enrichment và dùng metadata trong rerank.
- Tăng số context trước khi gọi LLM cho câu hỏi multi-hop.
- Thêm query decomposition cho câu hỏi có nhiều điều kiện, ví dụ tách thành "phép năm Senior 9 năm" và "lương Senior".
- Cải thiện prompt để cho phép tính toán dựa trên context và bắt buộc nêu "Không tìm thấy" chỉ khi không có bằng chứng nào liên quan.
