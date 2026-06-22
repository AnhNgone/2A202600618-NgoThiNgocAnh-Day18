# Group Report - Lab 18: Production RAG

**Nhóm:** Ngô Thị Ngọc Ánh  
**Ngày:** 22/06/2026

## Thành viên & Phân công

| Tên | Module | Hoàn thành | Tests pass |
|-----|--------|-----------|-----------|
| Ngô Thị Ngọc Ánh | M1: Chunking | ✓ | 13/13 |
| Ngô Thị Ngọc Ánh | M2: Hybrid Search | ✓ | 5/5 |
| Ngô Thị Ngọc Ánh | M3: Reranking | ✓ | 5/5 |
| Ngô Thị Ngọc Ánh | M4: Evaluation | ✓ | 4/4 |
| Ngô Thị Ngọc Ánh | M5: Enrichment | ✓ | 10/10 |

## Kết quả RAGAS

Ghi chú: baseline report hiện tại có `num_questions = 0`, nên điểm baseline đang là fallback 0.0. Production report đã chạy trên 20 câu hỏi.

| Metric | Naive | Production | Δ |
|--------|------:|-----------:|--:|
| Faithfulness | 0.0000 | 0.6333 | +0.6333 |
| Answer Relevancy | 0.0000 | 0.5968 | +0.5968 |
| Context Precision | 0.0000 | 0.9417 | +0.9417 |
| Context Recall | 0.0000 | 0.8000 | +0.8000 |

## Key Findings

1. **Biggest improvement:** Production pipeline đạt context precision rất cao (0.9417), cho thấy hybrid search + reranking lọc được nhiều context liên quan hơn baseline hiện có.
2. **Biggest challenge:** Các câu hỏi multi-hop và numeric vẫn khó, đặc biệt khi cần kết hợp nhiều tài liệu như nghỉ phép + bảng lương hoặc mua sắm + yêu cầu CNTT.
3. **Surprise finding:** Nhiều failure không phải do context precision thấp mà do answer generation trả "Không tìm thấy" hoặc bỏ sót reasoning, khiến faithfulness và answer relevancy giảm.

## Presentation Notes (5 phút)

1. **RAGAS scores:** Production đạt Faithfulness 0.6333, Answer Relevancy 0.5968, Context Precision 0.9417, Context Recall 0.8000. Baseline report hiện tại là 0.0 do chưa có kết quả eval hợp lệ.
2. **Biggest win:** M2 + M3 đóng góp rõ nhất cho retrieval quality. BM25 giúp bắt từ khóa tiếng Việt/chính sách, dense search bắt ngữ nghĩa, RRF gộp hai nguồn, reranker chọn top context tốt hơn.
3. **Case study:** Câu hỏi Senior 9 năm cần lấy thông tin từ `nghi_phep_nam_v2024.md` và `bang_luong_2024.md`; pipeline trả "Không tìm thấy", cho thấy cần cải thiện multi-hop retrieval.
4. **Next optimization nếu có thêm 1 giờ:** Thêm metadata version/status/category, tăng diversity theo source sau rerank, và viết prompt riêng cho câu hỏi tính toán/multi-hop.
