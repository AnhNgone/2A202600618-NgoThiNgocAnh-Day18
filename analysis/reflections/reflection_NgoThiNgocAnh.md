# Individual Reflection - Lab 18

**Tên:** Ngô Thị Ngọc Ánh  
**Module phụ trách:** M1, M2, M3, M4, M5

---

## 1. Đóng góp kỹ thuật

- Module đã implement: toàn bộ 5 module của Production RAG pipeline.
- Các hàm/class chính đã viết:
  - M1: `chunk_semantic()`, `chunk_hierarchical()`, `chunk_structure_aware()`
  - M2: `segment_vietnamese()`, `BM25Search`, `DenseSearch`, `reciprocal_rank_fusion()`
  - M3: `CrossEncoderReranker._load_model()`, `CrossEncoderReranker.rerank()`
  - M4: `evaluate_ragas()`, `failure_analysis()`
  - M5: `summarize_chunk()`, `generate_hypothesis_questions()`, `contextual_prepend()`, `extract_metadata()`, `_enrich_single_call()`
- Số tests pass: 37/37

## 2. Kiến thức học được

- Khái niệm mới nhất: Production RAG không chỉ là embedding + search, mà cần phối hợp chunking, hybrid retrieval, reranking, enrichment và evaluation.
- Điều bất ngờ nhất: Context precision có thể cao nhưng answer vẫn sai nếu câu hỏi cần multi-hop reasoning hoặc LLM không dùng đủ context.
- Kết nối với bài giảng:
  - Semantic/hierarchical chunking giúp giữ ý nghĩa và ngữ cảnh.
  - BM25 + dense search bổ sung cho nhau giữa keyword matching và semantic matching.
  - Cross-encoder reranking giúp lọc context cuối trước khi đưa vào LLM.
  - RAGAS giúp nhìn lỗi theo từng metric thay vì chỉ xem answer đúng/sai.
  - Enrichment như contextual prepend và HyQA giúp giảm vocabulary gap giữa câu hỏi và tài liệu.

## 3. Khó khăn & Cách giải quyết

- Khó khăn lớn nhất: môi trường Python và package bị lệch giữa global Python và `.venv`, làm `pytest` không thấy package đã cài trong virtual environment.
- Exact error:
  - `ModuleNotFoundError: No module named 'pypdf'`
  - `No module named pytest`
  - `ModuleNotFoundError: No module named 'litellm'`
  - Qdrant lỗi kết nối: `[WinError 10061] No connection could be made because the target machine actively refused it`
- Cách giải quyết:
  - Chạy test bằng đúng interpreter: `.\.venv\Scripts\python.exe -m pytest ...`
  - Cài package vào đúng venv bằng `.\.venv\Scripts\python.exe -m pip install ...`
  - Xóa import thừa không thuộc requirements.
  - Bật Qdrant bằng `docker compose up -d` trước khi chạy pipeline.
  - Với M3, tránh load reranker model nặng trong unit test bằng fallback nhanh, chỉ load model thật khi cần chạy production.
- Thời gian debug: khoảng 1-2 giờ, chủ yếu ở setup môi trường, model loading và Qdrant.

## 4. Nếu làm lại

- Sẽ kiểm tra virtual environment ngay từ đầu bằng `python -c "import sys; print(sys.executable)"`.
- Sẽ chạy từng test module sau khi implement thay vì đợi làm hết.
- Sẽ thêm fallback rõ ràng cho các phần phụ thuộc external service như OpenAI, HuggingFace model và Qdrant.
- Sẽ ưu tiên metadata version/status cho các tài liệu có nhiều phiên bản như nghỉ phép 2023/2024 và mật khẩu v1/v2.

## 5. Áp dụng vào project cá nhân

## Project: Internal Policy QA / RAG Assistant

### Hiện tại
- RAG pipeline hiện tại: load tài liệu nội bộ, chunk, embed, search, rerank và generate answer dựa trên context.
- Known issues: câu hỏi multi-hop, version conflict và numeric reasoning vẫn dễ sai; ví dụ câu hỏi cần kết hợp chính sách nghỉ phép với bảng lương.

### Plan áp dụng
1. [x] Chunking strategy: dùng hierarchical chunking làm mặc định vì retrieve child chính xác hơn nhưng vẫn trả parent để đủ context.
2. [x] Search: dùng hybrid BM25 + dense vì tài liệu tiếng Việt có nhiều keyword chính sách, số liệu, tên file và version.
3. [x] Reranking: dùng cross-encoder khi chạy production; dùng fallback nhanh khi test/local thiếu model.
4. [x] Evaluation: dùng RAGAS cho 4 metric chính, kết hợp failure analysis để tìm root cause.
5. [x] Enrichment: dùng contextual prepend và metadata extraction để cải thiện retrieval, đặc biệt cho version/status/category.

### Timeline
- Tuần 1: Hoàn thiện ingestion, chunking và hybrid search ổn định.
- Tuần 2: Thêm reranking, metadata filtering và prompt cho câu hỏi multi-hop.
- Tuần 3: Chạy RAGAS định kỳ, phân tích bottom failures và tối ưu theo metric thấp nhất.

## 6. Tự đánh giá

| Tiêu chí | Tự chấm (1-5) |
|----------|---------------|
| Hiểu bài giảng | 4 |
| Code quality | 4 |
| Teamwork | 4 |
| Problem solving | 4 |
