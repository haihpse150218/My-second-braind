# 🧠 Second Brain — MLOps: ML in Production (DDM501)

> Trang trung tâm (Map of Content) của môn **AI in DevOps, DataOps, MLOps (DDM501)**.
> Từ đây liên kết tới mọi ghi chú, chủ đề và tài nguyên.

**Cập nhật lần cuối:** 2026-11-29
**Trạng thái:** 🌱 Đang học: Lesson 01 và ghi chép ôn tập trên lớp, gồm **28 atomic note**, nhánh A–G
**Nguồn đã học:** ✅ `FSB_Lesson_01_Introduction_ML_Production.pptx` (42 slide)
**Cấu trúc môn:** 10 buổi (30 giờ), gồm 5 bài lý thuyết, 4 lab và 1 project · 65% lý thuyết, 35% thực hành
**Đánh giá:** chuyên cần 10% · 2 bài cá nhân 20% · 4 lab nhóm 30% · **project nhóm 40%** (phát triển + thuyết trình)
**Repo môn (slide, bài tập):** <https://github.com/haihpse150218/mlops> (private) · local `D:\MSA-FPT\MLOps`
**Quay lại:** [[../../hub/MASTER|🏠 MASTER]] · [[../../hub/map-lien-mon|🗺️ Bản đồ liên môn]]

> 🎯 **Kim chỉ nam:** ML/DL dạy làm ra **model**, còn môn này dạy làm ra **hệ thống**. Model chỉ là ô nhỏ ở giữa. Thứ quyết định thành bại là dữ liệu, hạ tầng, quy trình deploy, giám sát, và con người vận hành nó **sau** ngày ra mắt. Mỗi khi đọc một note, hỏi: *nếu thứ này hỏng lúc 3 giờ sáng, ai biết, và rollback thế nào?*

---

## 🧭 Lộ trình đọc

**Nhánh A · ML model vs ML-enabled system & nợ kỹ thuật (L1)**
1. [[ml-model-vs-ml-system]] — model (notebook, accuracy) và system (24/7, metric kinh doanh, đội liên chức năng)
2. [[hidden-technical-debt]] — Sculley 2015: code ML là ô nhỏ; 5 loại nợ; 🚩 số "5–10%" và "87%" không phải số đo
3. [[cac-thanh-phan-he-thong-ml]] — 6 khối: data pipeline → feature store → training → registry → serving → monitoring
4. [[cace-entanglement]] — đổi một feature là đổi tất cả, không vá cục bộ được
5. [[feedback-loop]] — model tự chọn dữ liệu train của mình

**Nhánh B · Vòng đời ML production (L1)**
1. [[vong-doi-ml-production]] — 5 pha **vòng tròn**; 70–80% công sức nằm sau deploy
2. [[dinh-nghia-bai-toan-ml]] — checklist 5 câu: goal · metric · constraint · baseline · có cần ML không
3. [[data-engineering-va-model-development]] — pha 2–3: data versioning, validation, experiment tracking, model card
4. [[deployment-va-monitoring]] — pha 4–5: Docker, CI/CD, A/B, rollback · 3 lớp monitoring
5. [[data-drift-model-decay]] — covariate, label, concept drift; model mục dần dù code không đổi

**Nhánh C · Case study — Netflix & Knight Capital (L1)**
1. [[netflix-prize]] — giải 1 triệu USD, 800 model, không deploy; 🔎 SVD/RBM từ 2007 thì **có** được deploy
2. [[kien-truc-netflix]] — tách train (AWS) khỏi serve (Open Connect); 230M "sản phẩm"
3. [[multi-armed-bandit]] — explore/exploit cho artwork; thuốc giải feedback loop
4. [[knight-capital]] — 440 triệu USD trong 45 phút: server sót, flag tái dùng, dead code, email không ai đọc

**Nhánh D · Khi nào dùng ML & vai trò trong team (L1)**
1. [[khi-nao-dung-ml]] — 7 ✓ và 7 ✗; "không có người bảo trì" là tiêu chí hay bị quên
2. [[ml-decision-framework]] — 4 câu có/không; 🚩 thiếu câu chi phí và câu bảo trì
3. [[vai-tro-ds-mle-de]] — DS · MLE · DE; môn này luyện vai **MLE**
4. [[mlops-mot-nguoi]] — một người ôm cả 3 vai: thu nhỏ bài toán, mua thay vì xây, batch trước real-time; kiến trúc tối giản + bảng công cụ AWS; dàn ý bài đăng

**Nhánh E · Nguyên tắc kỹ thuật phần mềm cho ML (L1)**
1. [[nguyen-tac-swe-cho-ml]] — 6 nguyên tắc SWE, mỗi cái thêm một chiều ML
2. [[checklist-deploy-an-toan]] — ✅ checklist hành động trước, trong và sau mỗi lần deploy

**Nhánh F · Ôn tập nền ML → DL (ghi chép trên lớp)**
1. [[tu-ml-den-dl]] — rule → ML (chuyên gia chọn feature) → DL (auto feature extraction + task adaptation); 2 hạn chế của ML: thiếu chuyên gia, tốn chi phí
2. [[on-tap-linear-regression-gd]] — $\hat y = wx + b$, MSE, đạo hàm chỉ hướng, $w \leftarrow w - \eta\,\partial L/\partial w$ (luôn trừ); ví dụ tính tay; cầu nối sang backprop
3. [[on-tap-mlp-backprop]] — forward $Z_k = W_k A_{k-1}$ (phải có hàm kích hoạt), backprop = chuỗi tích chain rule; tích < 1 qua nhiều tầng thì vanishing, > 1 thì exploding; cách chữa
4. [[on-tap-hyperparameter]] — parameter (model tự học) vs hyperparameter (mình đặt trước); learning rate, epoch, batch size…; Grid / Random / Bayesian search; chọn trên **validation**, không dùng test
5. [[on-tap-transfer-learning]] — source task, target task, fine-tuning; 2 kiểu: train lại toàn bộ vs freeze + mở vài layer cuối (feature extraction); bảng chọn theo lượng data × độ giống source
6. [[on-tap-imbalance-anomaly]] — lớp hiếm: Reconstruction (autoencoder) vs One-class (OC-SVM, Isolation Forest) chỉ học dữ liệu bình thường vs SMOTE đẻ thêm mẫu hiếm; bẫy SMOTE trước khi split; áp vào đề #4

**Nhánh G · Final Project (40%)**
1. [[final-project-ddm501]] — nhóm 3–4, 4 tuần, demo buổi 10; 6 phần chấm (Implementation 40%); 10 đề gợi ý; chiến lược: chọn #3 Churn / #4 Credit, stack FastAPI + MLflow + Prometheus/Grafana + Docker Compose + GitHub Actions
2. [[final-project-credit-risk]] — ✅ **đã chốt đề #4 Credit Risk**: Home Credit (bảng chính), metric 3 cấp, ngưỡng theo chi phí, fairness + SHAP, kiến trúc Compose, chia vai 4 người, kịch bản demo

---

## ⚡ 7 takeaway của Lesson 01 (slide 39)

1. Code ML chỉ là phần nhỏ của hệ production → [[hidden-technical-debt]]
2. Ở production, **system thinking quan trọng hơn accuracy** → [[netflix-prize]]
3. Chỉ dùng ML khi cách đơn giản hơn không đủ → [[ml-decision-framework]]
4. Nhiều dự án ML không tới được production → [[ml-model-vs-ml-system]]
5. Monitoring liên tục là **bắt buộc** → [[data-drift-model-decay]]
6. Cần đội liên chức năng → [[vai-tro-ds-mle-de]]
7. Quy trình deploy và test cứu được hàng triệu USD → [[checklist-deploy-an-toan]]

## 🔁 Nối về môn trước

- **ML:** [[ml/xac-dinh-van-de]] chính là pha 1 ([[dinh-nghia-bai-toan-ml]]). [[ml/he-goi-y-recommender]] và [[ml/svd]] là phần lõi của Netflix.
- **DL:** [[dl/quy-trinh-9-buoc]] là pha 2–3 phóng to. [[dl/chong-ro-ri-du-lieu]] ở production trở thành *training–serving skew*.
- **Đồ án ViIC** (CIDEr 119.95) mới ở mức **model**. Đi đủ 6 khối của [[cac-thanh-phan-he-thong-ml]] là một bài tập tốt cho project.

## ❓ Câu hỏi mở
- Với hệ LLM/RAG, những ô nào mọc thêm trong hình Sculley (prompt registry, eval harness, guardrail)? Liên hệ [[dl/rag]] · [[dl/llm-as-a-judge]]
- Project 40%: chọn bài nào để đi đủ 5 pha trong 10 buổi?

## 📑 Slide gốc

> Thư mục: `D:\MSA-FPT\MLOps\slide\` · bản trên GitHub ở repo **private** `haihpse150218/mlops` (không đưa slide vào repo public này) · text đã trích: `D:\MSA-FPT\MLOps\_txt\`
> ✅ = đã chưng cất thành note · 🟡 = một phần · ⬜ = chưa

| # | Slide | Trang | Đã học | Note chính / nhánh |
|---|---|---:|---|---|
| L1 | [FSB_Lesson_01_Introduction_ML_Production.pptx](<D:\MSA-FPT\MLOps\slide\FSB_Lesson_01_Introduction_ML_Production.pptx>) | 42 | ✅ | A–E (19 note) |
| Đề | [DDM501_Final_Project -full.docx](<D:\MSA-FPT\MLOps\final-project\DDM501_Final_Project -full.docx>) | — | ✅ | G (2 note) |

## 🔗 Tài nguyên khác

| Tài nguyên | Mô tả |
|---|---|
| Christian Kästner, *Machine Learning in Production* (CMU) | Sách bắt buộc. Bài đọc L1: ch. 5–7 (Requirements Engineering, Setting Goals) |
| Geoff Hulten, *Building Intelligent Systems* (Apress) | Sách bắt buộc. Bài đọc L1: ch. 3–4 (Intelligent Experiences, Planning Systems) |
| Chip Huyen, *Designing Machine Learning Systems* (O'Reilly) | Sách bắt buộc. Bài đọc L1: ch. 2 (Introduction to ML Systems Design) |
| Google, *Rules of Machine Learning* | Đọc thêm: Rule 1–10 |
| Sculley et al., *Hidden Technical Debt in ML Systems*, NeurIPS 2015 | Đọc thêm: paper gốc của [[hidden-technical-debt]] |
| SEC, báo cáo về Knight Capital (10/2013) | Nguồn gốc của [[knight-capital]] |

## 🔗 Quy ước liên kết

- `[[slug]]` — note cùng vault
- `[[ml/xac-dinh-van-de]]` — note vault khác (xem `CONVENTIONS.md` §6)
- 🚩 = chỗ slide nói sai, thiếu, hoặc dùng số liệu nguồn yếu · 🔎 = bổ sung ngoài slide
- Trạng thái: ⬜ Chưa học · 🟡 Đang học · ✅ Đã nắm · 🔁 Cần ôn
