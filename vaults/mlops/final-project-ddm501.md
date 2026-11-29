---
slug: final-project-ddm501
title: Final Project DDM501 — hệ thống ML end-to-end (40%)
vault: mlops
type: concept
branch: G
order: 1
status: learning
tags: [mlops, final-project, rubric, kien-truc, ci-cd, monitoring, responsible-ai]
prev: []
next: [final-project-credit-risk]
related: [vai-tro-ds-mle-de, mlops-mot-nguoi, cac-thanh-phan-he-thong-ml, vong-doi-ml-production, netflix-prize]
sources: ["DDM501_Final_Project -full.docx"]
created: 2026-11-29
---

# Final Project DDM501 — hệ thống ML end-to-end (40%)

> Tóm tắt 1 câu: nhóm 3–4 người, 4 tuần (buổi 5 → thuyết trình buổi 10), xây **cả hệ thống ML** từ định nghĩa bài toán tới deploy. **Hơn nửa điểm nằm ở MLOps** (Implementation 40% + Test/CI-CD 15%), nên model chỉ cần **đủ tốt**, hệ thống mới là thứ được chấm.

**Ngày tạo:** 2026-11-29
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh G · #1 · → kế tiếp [[final-project-credit-risk]] (✅ đã chốt đề #4)
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #final-project #rubric

---

## 📋 Thông tin chung

| Mục | Chi tiết |
|---|---|
| Thời gian | **4 tuần**: bắt đầu buổi 5, thuyết trình **buổi 10** |
| Nhóm | 3–4 người |
| Trọng số | **40%** điểm môn |
| Phạm vi | Toàn bộ vòng đời ([[vong-doi-ml-production]]): định nghĩa bài toán → deploy production |

## 💡 Các phần chấm điểm

| Phần | % | Phải nộp gì |
|---|---|---|
| **A. Định nghĩa bài toán** | 10% | Bối cảnh kinh doanh, use case, metric ở **3 cấp** (business, system, model), phạm vi và ràng buộc ([[dinh-nghia-bai-toan-ml]]) |
| **B. Thiết kế hệ thống** | 15% | Sơ đồ kiến trúc, trách nhiệm từng component, sơ đồ luồng dữ liệu, **lý do chọn công nghệ**, **trade-off** (mở rộng, chi phí, độ phức tạp) |
| **C. Implementation** | **40%** | **Pipeline:** ingest + tiền xử lý, feature, train + đánh giá, **MLflow**. **Deploy:** **REST API**, **Docker**, **Docker Compose** nhiều service. **Monitoring:** **Prometheus**, **Grafana**, alert rules |
| **D. Test & CI/CD** | 15% | Unit test, integration test cho API, **test chất lượng dữ liệu**, **test kiểm định model**, **GitHub Actions** |
| **E. Responsible AI** | 10% | Fairness + phát hiện bias, giải thích model (**SHAP** / LIME), quyền riêng tư dữ liệu, đạo đức |
| **F. Tài liệu** | 10% | README, tài liệu API (**Swagger/OpenAPI**), hướng dẫn deploy và vận hành |

🚩 Tiêu đề file ghi "Grading Rubrics" nhưng **không có bảng tiêu chí chi tiết**, chỉ có tỉ lệ %. Cần hỏi giảng viên xin rubric.

## 📦 Yêu cầu nộp

- **Repo GitHub** public hoặc mời giảng viên làm collaborator. **Mọi thành viên phải có commit thực chất**, commit message rõ ràng, có branch, có `.gitignore`.
- **File bắt buộc:** `README.md` · `ARCHITECTURE.md` · `CONTRIBUTING.md` (vai trò từng người) · `requirements.txt` · `Dockerfile` · `docker-compose.yml` · `.github/workflows/`
- **Thuyết trình:** 15–20 phút + 10 phút Q&A, **demo trực tiếp**, **mọi thành viên đều tham gia**.

## 🗂️ 10 đề gợi ý

| # | Đề | Độ khó MLOps | Ghi chú |
|---|---|---|---|
| 1 | Gợi ý sản phẩm | Cao | Cold start, serving real-time, A/B test |
| 2 | Dự báo nhu cầu | Vừa | Chuỗi thời gian, mùa vụ, dự báo nhiều bước |
| 3 | **Dự đoán churn** | **Thấp → vừa** | Dữ liệu bảng, mất cân bằng lớp ([[ml/class-imbalance]]), SHAP dễ làm |
| 4 | **Chấm điểm tín dụng** | **Thấp → vừa** | **Fairness + giải thích là trọng tâm**, khớp phần E |
| 5 | Phát hiện gian lận | Vừa → cao | Mất cân bằng cực mạnh, concept drift, real-time |
| 6 | Phân loại ảnh y tế | Cao | Transfer learning ([[on-tap-transfer-learning]]), cần GPU, dữ liệu nặng |
| 7 | Tái nhập viện | Vừa | Thiếu dữ liệu, vấn đề đạo đức |
| 8 | Phân tích cảm xúc | Vừa | Fine-tune BERT, độ trễ serving |
| 9 | Phân loại văn bản | Vừa | Nhiều nhãn, phát hiện out-of-domain |
| 10 | Hỏi đáp / RAG | Cao | Hallucination, khó đo độ chính xác |

## 🎯 Chiến lược

1. **Điểm nằm ở hệ thống, không ở model.** Đúng bài học [[netflix-prize]]: system thinking quan trọng hơn accuracy. XGBoost ([[ml/xgboost]]) trên dữ liệu bảng là đủ.
2. **Đề dễ ăn điểm: #3 hoặc #4.** Dữ liệu nhỏ, không cần GPU, Docker Compose chạy được trên laptop. Dữ liệu có cột giới tính / tuổi nên phần fairness có sẵn chất liệu, SHAP hợp với mô hình cây.
3. **Tránh #1, #6, #10** nếu nhóm không mạnh: hạ tầng nặng, rủi ro demo trực tiếp bị lỗi cao.
4. **Chia vai** theo [[vai-tro-ds-mle-de]]: mỗi người một cột DE / DS / MLE, thêm một người lo test + CI/CD + tài liệu. Ghi vào `CONTRIBUTING.md`, và mỗi người phải có commit ở phần của mình.
5. **Kiến trúc:** dùng lại khung tối giản ở [[mlops-mot-nguoi]], thay phần AWS bằng Docker Compose chạy local.

## 🧰 Stack gần như đã chọn sẵn

| Component ([[cac-thanh-phan-he-thong-ml]]) | Công cụ |
|---|---|
| Pipeline dữ liệu + kiểm tra dữ liệu | Python + pandera / Great Expectations |
| Train + theo dõi thử nghiệm + registry | scikit-learn / XGBoost + **MLflow** |
| Serving | **FastAPI** (tự sinh Swagger/OpenAPI) trong **Docker** |
| Chạy nhiều service | **Docker Compose**: api · mlflow · prometheus · grafana |
| Monitoring | **Prometheus** (metric API + metric model) · **Grafana** dashboard · alert rules |
| Test + CI/CD | pytest · **GitHub Actions** (lint → test → build image) |
| Responsible AI | **SHAP** · fairness theo nhóm (ví dụ Fairlearn) |

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **Dồn sức vào tăng accuracy** trong khi phần C + D (55%) còn trống.
- **Một người commit hết** rồi cả nhóm cùng nhận: vi phạm yêu cầu "mọi thành viên phải có commit thực chất".
- **Demo trực tiếp không chuẩn bị đường lui:** nên có video ghi sẵn phòng khi mạng hoặc Docker lỗi.
- **Monitoring chỉ có metric hệ thống** (latency, lỗi). Nên có thêm metric **model**: phân phối dự đoán, drift ([[data-drift-model-decay]]).

---

## 🔗 Liên kết
- **Liên quan:** [[vai-tro-ds-mle-de]] · [[mlops-mot-nguoi]] · [[cac-thanh-phan-he-thong-ml]] · [[vong-doi-ml-production]] · [[dinh-nghia-bai-toan-ml]] · [[checklist-deploy-an-toan]] · [[netflix-prize]]
- **Liên môn:** [[ml/xgboost]] · [[ml/class-imbalance]]

## 📚 Nguồn
- Đề `DDM501_Final_Project -full.docx` (repo private, `D:\MSA-FPT\MLOps\final-project\`)
