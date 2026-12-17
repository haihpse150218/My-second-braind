# 🧠 Second Brain — Machine Learning

> Trang trung tâm (Map of Content) tổ chức toàn bộ kiến thức Machine Learning.
> Từ đây liên kết tới mọi ghi chú, chủ đề và tài nguyên.

**Cập nhật lần cuối:** 2026-07-05
**Trạng thái:** 🌱 Đang phát triển
**Nguồn đã học:** ✅ `L1_Math_Overview.pdf` (5 mảng toán — [[note]]) · ✅ `L2_Intro_ML_DL_GenAI.pdf` (6 mục) · ✅ `D:\MSA-FPT\Machine learning\slide\L3_LinearReg.pdf` (Hồi quy tuyến tính → [[linear-regression]] · [[metric-hoi-quy]]) · ✅ `D:\MSA-FPT\Machine learning\slide\L4_LogisticsReg.pdf` (Hồi quy Logistic & phân loại → [[logistic-regression]] · [[softmax]] · [[class-imbalance]] · [[danh-gia-mo-hinh]]) · ✅ `D:\MSA-FPT\Machine learning\slide\L5_Regularization_FeatureSelection.pdf` (Tiền xử lý · Regularization · Chọn đặc trưng → [[regularization]] · [[feature-selection]] · [[bias-variance]]) · ✅ `D:\MSA-FPT\Machine learning\slide\L6_DecisionTree.pdf` (Cây quyết định: tiêu chí chia Gini/Entropy · overfitting · CV · tinh chỉnh siêu tham số → [[decision-tree]] · [[hyperparameter-tuning]] · [[cross-validation]]) · ✅ `D:\MSA-FPT\Machine learning\slide\L7_Ensemble.pdf` (Ensemble: Bootstrap/Bagging · Random Forest · AdaBoost · Gradient Boosting/XGBoost · bias-variance → [[ensemble-learning]] · [[random-forest]] · [[adaboost]] · [[xgboost]]) · ✅ `D:\MSA-FPT\Machine learning\slide\L8_NeuralNetwork.pdf` (Neural Network / MLP: neuron=LR · activation · forward pass · loss · gradient descent · backpropagation · vanishing gradient → [[neural-network]])
**Quay lại:** [[../../hub/MASTER|🏠 MASTER]] · [[../../hub/map-lien-mon|🗺️ Bản đồ liên môn]]

> 🎯 **Kim chỉ nam (quy tắc 90/10):** Thực tế doanh nghiệp = **90% tìm + xử lý dữ liệu, 10% thuật toán**. Học toán/thuật toán để **HIỂU** model làm gì — trọng tâm thực hành là **xử lý dữ liệu "thả vào" cho đúng** + **dùng lại model có sẵn**. Chi tiết: [[dinh-huong-hoc]].
> 📋 **Plan/Checklist xử lý dữ liệu (lần sau cứ theo đây mà làm):** [[template-checklist]] — quy trình 8 bước từ xác định vấn đề → EDA → làm sạch → biến đổi → đặc trưng → chia → train → đánh giá.

---

## 🧭 Lộ trình đọc (đọc theo thứ tự này)
> Đánh số theo **dependency** — note sau cần kiến thức của note trước. Đọc từ trên xuống.

**Nhánh A · Giải tích → Tối ưu hóa**
1. [[giai-tich]] — bức tranh lớn: học = tìm hàm f, vì sao cần đạo hàm
2. [[ham-so]] — quy tắc gán vào→ra; ⚠️ lúc train thì **biến là `w`**, không phải `x`
3. [[gioi-han]] — nền của đạo hàm; nói được "nhích cực nhỏ" mà không chia cho 0
4. [[dao-ham]] — đạo hàm: đo tốc độ thay đổi (độ dốc), 1 chiều
5. [[chain-rule]] — đạo hàm hàm hợp = **tích** dọc chuỗi → **chính là backpropagation** ⭐
6. [[dao-ham-rieng]] — đạo hàm theo 1 biến, giữ nguyên các biến khác
7. [[gradient]] — nhiều chiều: gom đạo hàm riêng thành vector (hướng + step)
8. [[gradient-descent]] — dùng gradient để "đi mò" huấn luyện mô hình
9. [[sgd]] — mini-batch: gradient nhiễu nhưng đi được **nhiều bước hơn hẳn**
10. [[learning-rate]] — độ dài mỗi bước; **siêu tham số quan trọng nhất**
11. [[adam-optimizer]] — momentum + bước riêng từng tham số; mặc định khi chưa biết chọn gì
12. [[loss-function]] — hàm chi phí (MSE / Cross-Entropy): cái mà gradient descent tối thiểu
13. [[toi-uu-hoa]] — khung chung: train = `argmin L(w)`; điểm yên ngựa mới là trở ngại thật
14. [[toi-uu-loi]] — hàm lồi: 1 đáy → train nhiều lần ra kết quả giống nhau (tái lập)
15. [[regularization]] — *(L5)* Ridge(L2)/Lasso(L1)/ElasticNet: phạt độ lớn trọng số → chống overfit (hướng 1); Lasso còn chọn biến
   - [[bias-variance]] — *(L5)* khung lý thuyết: tăng độ phức tạp → bias↓ variance↑ → chữ U có điểm tối ưu

**Nhánh B · Đại số tuyến tính → Giảm chiều (PCA)**
1. [[vector]] — điểm trong không gian n chiều; tích vô hướng = đo độ giống nhau
2. [[ma-tran]] — bảng dữ liệu **và** phép biến đổi; hạng thấp → đa cộng tuyến
3. [[phep-bien-doi-tuyen-tinh]] — nhân ma trận = xoay/kéo giãn/chiếu không gian
4. [[ma-tran-hiep-phuong-sai]] — các đặc trưng biến thiên cùng nhau thế nào (Σ)
5. [[tri-rieng-vector-rieng]] — Av = λv: tìm hướng quan trọng
6. [[svd]] — mọi ma trận = xoay → kéo giãn → xoay; xấp xỉ hạng thấp tốt nhất
7. [[giam-chieu-du-lieu]] — vì sao cần; ⚠️ **phương sai lớn ≠ hữu ích cho phân loại**
8. [[pca]] — gộp lại: xoay trục, giảm chiều
9. [[kernel-pca]] — kernel trick cho dữ liệu cong (cùng mẹo với [[svm]])
10. [[t-sne]] — ⚠️ **CHỈ để vẽ hình**; khoảng cách giữa các cụm vô nghĩa
11. [[he-goi-y-recommender]] — phân rã ma trận người dùng × phim (Netflix)

**Nhánh C · Xác suất → Thống kê** 🔴 bắt buộc
1. [[xac-suat]] — vì sao ML cần xác suất + các khái niệm cốt lõi
2. [[xac-suat-co-dieu-kien]] — `P(A|B)`; ⚠️ `P(A|B) ≠ P(B|A)`; ML có giám sát = ước lượng `P(y|x)`
3. [[phan-phoi-xac-suat]] — biến ngẫu nhiên & phân phối: hiểu từng cột để xử lý/sinh dữ liệu đúng
   - [[gauss-va-nhi-thuc]] — Gauss → chuẩn hóa đặc trưng · Nhị thức → test A/B
   - *nhánh phụ Bayes:* [[dinh-ly-bayes]] — xác suất có điều kiện + Bayes → `[[naive-bayes]]` (lọc spam)
3. [[thong-ke]] — rút hiểu biết từ dữ liệu: mô tả, suy diễn, kiểm định (A/B test), EDA
   - [[tu-vung-thong-ke]] — từ vựng: tổng thể/mẫu/biến + phân loại biến (ý nghĩa khoảng cách)
   - [[phan-loai-thong-ke]] — mô tả (EDA) vs suy diễn (dự đoán): số vs phân loại
   - [[overfitting]] — tổng thể vs mẫu: model học thuộc mẫu → hỏng trên dữ liệu thật ⭐
   - [[lay-mau]] — kỹ thuật lấy mẫu (xác suất vs phi xác suất): mẫu có đại diện population?
   - [[kiem-dinh-gia-thuyet]] + [[p-value]] — chênh lệch là thật hay may rủi? (A/B test)
   - [[ky-vong-trung-binh]] + [[phuong-sai]] — tâm & độ phân tán (nền tảng mô tả dữ liệu)
   - [[tuong-quan]] — 2 biến đi cùng nhau chặt cỡ nào · tương quan ≠ nhân quả
   - [[entropy]] — đo độ hỗn tạp/bất định (bit) → cầu sang cây quyết định
   - [[suy-dien-hoc-may]] — 🌉 cầu khái niệm: thống kê suy diễn = bản chất của Machine Learning
   - [[maximum-likelihood]] — MLE: ước lượng tham số = đường cong ôm nhiều điểm nhất (= hồi quy)
   - [[khoang-tin-cay]] — báo cáo khoảng thay vì một số; hai mặt của [[kiem-dinh-gia-thuyet]]

**Nhánh D · Xử lý dữ liệu (Lớp LÀM — 90% công việc thật)** ⭐
0. [[xac-dinh-van-de]] — 🚦 Bước 0: chốt rõ vấn đề + mẫu chuẩn TRƯỚC khi làm (giải sai bài = vứt)
1. [[xu-ly-du-lieu]] — quy trình: thu thập → EDA → làm sạch → biến đổi → chia dữ liệu
2. [[feature-engineering]] — tạo đặc trưng tốt (domain knowledge = vũ khí)
3. [[chuan-hoa-du-lieu]] — scaling/normalization: đưa cột về cùng thang đo (tránh leakage)
4. [[encode-categorical]] — biến dữ liệu chữ → số đúng cách (nominal vs ordinal)
5. [[xu-ly-du-lieu-thieu]] — xử lý ô trống (NaN): xóa / điền / đánh dấu; 3 kiểu thiếu
6. [[class-imbalance]] — *(L4)* lệch lớp (99% âm/1% dương): SMOTE/resampling, class_weight, dịch ngưỡng, đo bằng F1/PR-AUC ⭐
7. [[feature-selection]] — *(L5)* chọn đặc trưng: Filter (thống kê) / Wrapper (RFE) / Embedded (Lasso, RF importance) ⭐
8. [[phuong-sai-ket-qua-thuc-nghiem]] — 🎲 vì sao mỗi lần chạy mỗi khác: 3 tầng ngẫu nhiên (test nhỏ · train nhỏ · tối ưu không lồi)
9. [[tai-lap-ket-qua]] — khoá từng nguồn seed (split, init, shuffle, augmentation, GPU) để chạy 2 lần ra y hệt

**Nhánh E · Thuật toán & Mô hình**
1. [[decision-tree]] — 🌳 *(L6)* cây quyết định: if/else chia dữ liệu, Gini/Entropy + Info Gain (white-box, dễ overfit)
   - [[hyperparameter-tuning]] — *(L6)* GridSearch vs RandomSearch · learning vs validation curve · quy trình tune `max_depth`
2. [[linear-regression]] — 📈 *(L3)* đoán SỐ: đường thẳng tối thiểu RSS; Normal Eq vs GD; giả định + đa cộng tuyến
3. [[logistic-regression]] — 🎯 *(L4)* tên "regression" nhưng để PHÂN LOẠI (sigmoid → xác suất → ngưỡng); Log Loss vì lồi; gradient (σ−y)x
   - [[softmax]] — *(L4)* đa lớp (>2): chuẩn hóa K logits → K xác suất (tổng=1); OvR vs Softmax
4. [[ensemble-learning]] — 🎯 *(L7)* HUB họ ensemble: Bagging (∥→↓variance) vs Boosting (seq→↓bias) vs Stacking; wisdom of crowd
   - [[random-forest]] — 🌲 *(L7)* Bagging + feature randomness (m=√p → ρ thấp → ↓variance); OOB miễn phí; go-to baseline tabular
   - [[adaboost]] — 🥊 *(L7)* Boosting đầu tiên: reweight mẫu SAI, gộp stump theo trọng số α; nhạy noise
5. [[xgboost]] — 🚀 *(L7)* Gradient Boosting (fit residual = −gradient) + regularization + Newton bậc 2 → chuẩn vàng tabular
6. [[svm]] — tìm khe (margin) rộng nhất giữa các lớp; kernel bắt phi tuyến
7. [[k-means]] — *(không giám sát)* phân cụm: gán điểm vào tâm gần nhất → cập nhật tâm → lặp
   - [[meanshift]] — *(không giám sát)* trôi về vùng đậm đặc; không cần chọn K
8. [[chon-mo-hinh]] — 🧭 cheat sheet: chọn thuật toán nào? yếu tố cân nhắc + sơ đồ quyết định
9. [[danh-gia-mo-hinh]] — 📊 *(L2 Mục 03)* độ đo PHÂN LOẠI: Accuracy/Precision/Recall/F1/AUC + confusion matrix
10. [[metric-hoi-quy]] — 📏 *(L3)* độ đo HỒI QUY: MAE/MSE/RMSE/R²/Adjusted R² (khi nào dùng cái nào)
11. [[naive-bayes]] — giả định độc lập gần như luôn SAI mà vẫn chạy tốt (lọc spam)
12. [[knn]] — không có bước train; ⚠️ **bắt buộc chuẩn hoá**; lõi của tìm kiếm vector
13. [[explainable-ai]] — 🔍 XAI: post-hoc (soi từ ngoài) vs intrinsic (tự giải thích)
   - [[grad-cam]] — heatmap vùng ảnh CNN nhìn, gradient × feature map conv cuối
   - [[shap]] — chia công cho từng feature theo giá trị Shapley
   - [[mo-hinh-tu-giai-thich]] — linear, cây nông, concept bottleneck: cấu trúc = lời giải thích
14. [[federated-learning]] — 🌐 train chung mà dữ liệu không rời máy: FedAvg, non-IID, chi phí giao tiếp

**Nhánh F · Nhập môn ML / DL / GenAI** 📘 *(L2)*
1. [[ai-ml-dl]] — AI ⊃ ML ⊃ DL: ba vòng lồng nhau; ML = học từ dữ liệu
2. [[phan-loai-hoc-may]] — 4 loại: có/không/bán giám sát + tăng cường (supervised → phân loại/hồi quy)
   - [[cach-chatgpt-hoc]] — ChatGPT kết hợp tự-giám-sát + có-giám-sát + RLHF (thưởng/phạt)
3. [[huan-luyen-vs-suy-luan]] — *(L2 Mục 04)* train (cập nhật trọng số) vs inference (trọng số cố định)
4. [[cross-validation]] — *(L2 Mục 04)* chia Train/Test + K-Fold: đo trên dữ liệu chưa thấy cho tin cậy
5. [[deep-learning]] — *(L2 Mục 05)* mạng nơ-ron nhiều lớp tự học đặc trưng (CNN/RNN/LSTM)
   - [[neural-network]] — 🧠 *(L8)* CƠ CHẾ chi tiết: neuron=LR · activation · forward pass · loss · **backpropagation** (chain rule + 4 PT) · vanishing gradient ⭐
6. [[generative-ai]] — *(L2 Mục 06)* sinh dữ liệu mới: học P(dữ liệu) — GAN/VAE/Diffusion/Transformer
   - [[autoencoder]] — nén → mã → tái tạo (PCA phi tuyến); nền của VAE
7. [[fine-tuning]] — dùng lại model pretrained; ⚠️ learning rate phải **nhỏ hơn 10–100 lần**
   - [[foundation-model]] — 🏛️ model nền tảng: pre-train tự giám sát (reconstruction / contrastive) rồi dùng lại: trích feature, fine-tune, prompt
   - [[knowledge-distillation]] — 🧪 teacher lớn dạy student nhỏ: soft label + nhiệt độ T, loss CE + KL (dark knowledge)
7. [[pytorch-vs-tensorflow]] — 🔧 framework để LÀM DL/GenAI: PyTorch vs TensorFlow + high-level(Keras) vs low-level API

> Quy ước: mỗi note ghi sẵn breadcrumb **📖 Lộ trình: Nhánh _ · #_** ở đầu để biết mình đang ở đâu.

---

## 🗺️ Bản đồ kiến thức

### 0. Nhập môn / Tổng quan ML 📘 *(L2)*
- [[ai-ml-dl]] — AI ⊃ ML ⊃ DL (ba vòng lồng nhau)
- [[phan-loai-hoc-may]] — 4 loại học máy (giám sát / không / bán / tăng cường)
- [[cach-chatgpt-hoc]] — ChatGPT kết hợp các loại (self-supervised + SFT + RLHF)

### 1. Nền tảng Toán học
Các lĩnh vực toán cốt lõi cho ML — xem chi tiết tại [[note]].

| Lĩnh vực | Mức độ | Trạng thái |
|----------|--------|------------|
| Đại số tuyến tính — [[tri-rieng-vector-rieng]] | Quan trọng | 🟡 Đang học |
| Giải tích (Calculus) — [[giai-tich]] · [[dao-ham]] · [[gradient]] | Quan trọng | 🟡 Đang học |
| Lý thuyết xác suất (Probability Theory) — [[xac-suat]] | 🔴 Bắt buộc | 🟡 Đang học |
| Thống kê (Statistics) — [[thong-ke]] · [[ma-tran-hiep-phuong-sai]] | 🔴 Bắt buộc | 🟡 Đang học |
| Tối ưu hóa (Optimization) — [[loss-function]] · [[toi-uu-loi]] · [[regularization]] | Quan trọng | 🟡 Đang học |

### 2. Thuật toán & Mô hình
🧭 **Chọn thuật toán nào? → [[chon-mo-hinh]]** (cheat sheet + sơ đồ `chon-mo-hinh.png`)

**Có giám sát (Supervised):**
- [[linear-regression]] — 📈 hồi quy: đoán SỐ bằng đường thẳng (nền của mọi mô hình tuyến tính)
- [[decision-tree]] — cây if/else, white-box, dùng [[entropy]]
- [[logistic-regression]] — phân loại tuyến tính (sigmoid → xác suất) · [[softmax]] (đa lớp)
- [[ensemble-learning]] — 🎯 *(L7)* hub: Bagging vs Boosting vs Stacking (wisdom of crowd)
- [[random-forest]] — nhiều cây vote (bagging + feature randomness), OOB miễn phí, kháng nhiễu
- [[adaboost]] — *(L7)* boosting reweight mẫu sai (stump + α)
- [[xgboost]] — Gradient Boosting + regularization + Newton bậc 2, mạnh nhất cho dữ liệu bảng
- [[svm]] — margin rộng nhất + kernel phi tuyến
- *(chưa viết)* `[[knn]]` · `[[naive-bayes]]`

**Không giám sát (Unsupervised):**
- [[k-means]] — phân cụm theo tâm gần nhất
- [[meanshift]] — phân cụm theo mật độ (không cần K)
- [[pca]] — giảm chiều theo phương sai lớn nhất

**Tối ưu hóa & huấn luyện:**
- [[gradient-descent]] — thuật toán nền tảng tối thiểu [[loss-function]]

### 3. Kỹ thuật thực hành  ⭐ (trọng tâm — xem [[dinh-huong-hoc]])
*(Data preprocessing, Feature engineering, Model evaluation, Cross-validation...)*
- [[xac-dinh-van-de]] — 🚦 Bước 0: xác định vấn đề trước khi làm
- [[xu-ly-du-lieu]] — 🟢 quy trình xử lý dữ liệu (Lớp LÀM, 90%)
- [[feature-engineering]] — 🟢 tạo đặc trưng tốt (domain knowledge)
- [[chuan-hoa-du-lieu]] — 🟢 scaling/normalization đúng cách
- [[encode-categorical]] — 🟢 encode dữ liệu phân loại (nominal vs ordinal)
- [[xu-ly-du-lieu-thieu]] — 🟢 xử lý dữ liệu thiếu (NaN)
- [[class-imbalance]] — 🟢 mất cân bằng lớp (SMOTE, class_weight, dịch ngưỡng)
- [[overfitting]] — 🟡 tổng thể vs mẫu, tránh học thuộc mẫu
- [[danh-gia-mo-hinh]] — 📊 độ đo PHÂN LOẠI (Accuracy/Precision/Recall/F1/AUC)
- [[metric-hoi-quy]] — 📏 độ đo HỒI QUY (MAE/RMSE/R²/Adjusted R²)
- [[cross-validation]] — 🟢 chia Train/Test + K-Fold + Stratified/Repeated (đo đáng tin)
- [[hyperparameter-tuning]] — 🟢 *(L6)* tinh chỉnh siêu tham số: Grid/Random Search + learning/validation curve ⭐
- [[feature-selection]] — 🟢 *(L5)* chọn đặc trưng: Filter / Wrapper / Embedded ⭐
- [[regularization]] — 🟡 *(L5)* Ridge/Lasso/ElasticNet chống overfit (hướng 1)
- [[bias-variance]] — 🟡 *(L5)* đánh đổi bias↓ vs variance↑ → độ phức tạp tối ưu
- [[huan-luyen-vs-suy-luan]] — train vs inference
- [[neural-network]] — 🧠 *(L8)* MLP & backpropagation: neuron=LR · activation · forward/backward pass · vanishing gradient ⭐
- [[pytorch-vs-tensorflow]] — 🔧 chọn framework DL (PyTorch vs TensorFlow + high/low-level API)
- *(chưa viết)* `[[dl/transfer-learning|transfer-learning]]` · `[[fine-tuning]]`

### 4. Công cụ & Thư viện
*(NumPy, Pandas, scikit-learn, PyTorch, TensorFlow...)*
- [[pytorch-vs-tensorflow]] — 🔧 chọn framework DL: PyTorch (nghiên cứu + HuggingFace) vs TensorFlow (triển khai + Keras); high-level vs low-level API

---

## 📥 Inbox (cần xử lý)
> Ý tưởng / câu hỏi mới chưa phân loại — chuyển vào bản đồ ở trên khi đã rõ.

- 🔑 [[tu-khoa-lam-ai]] — **backlog keyword/công cụ** nhặt khi học → để sau lên plan làm AI/đồ án (danh sách sống).
- [ ]

---

## ❓ Câu hỏi mở
> Những điều chưa hiểu rõ, cần đào sâu thêm.

-

---

## 📑 Slide gốc

> Giảng viên: TS. Cao Tiến Dũng · Thư mục: `D:\MSA-FPT\Machine learning\slide\` · 8 bài + đề cương · ✅ = đã chưng cất thành note

| # | Slide | Trang | Đã học | Note chính |
|---|---|---:|---|---|
| L1 | [L1_Math_Overview.pdf](<D:\MSA-FPT\Machine learning\slide\L1_Math_Overview.pdf>) | 60 | ✅ | [[note]] — 5 mảng toán nền |
| L2 | [L2_Intro_ML_DL_GenAI.pdf](<D:\MSA-FPT\Machine learning\slide\L2_Intro_ML_DL_GenAI.pdf>) | 67 | ✅ | [[dinh-huong-hoc]] · nhánh F |
| L3 | [L3_LinearReg.pdf](<D:\MSA-FPT\Machine learning\slide\L3_LinearReg.pdf>) | 31 | ✅ | [[linear-regression]] · [[metric-hoi-quy]] |
| L4 | [L4_LogisticsReg.pdf](<D:\MSA-FPT\Machine learning\slide\L4_LogisticsReg.pdf>) | 29 | ✅ | [[logistic-regression]] · [[softmax]] · [[class-imbalance]] · [[danh-gia-mo-hinh]] |
| L5 | [L5_Regularization_FeatureSelection.pdf](<D:\MSA-FPT\Machine learning\slide\L5_Regularization_FeatureSelection.pdf>) | 32 | ✅ | [[regularization]] · [[feature-selection]] · [[bias-variance]] |
| L6 | [L6_DecisionTree.pdf](<D:\MSA-FPT\Machine learning\slide\L6_DecisionTree.pdf>) | 26 | ✅ | [[decision-tree]] · [[hyperparameter-tuning]] · [[cross-validation]] |
| L7 | [L7_Ensemble.pdf](<D:\MSA-FPT\Machine learning\slide\L7_Ensemble.pdf>) | 50 | ✅ | [[ensemble-learning]] · [[random-forest]] · [[adaboost]] · [[xgboost]] |
| L8 | [L8_NeuralNetwork.pdf](<D:\MSA-FPT\Machine learning\slide\L8_NeuralNetwork.pdf>) | 35 | ✅ | [[neural-network]] → sang vault `dl` |
| — | [DeCuong_HocMay_Summer2026.pdf](<D:\MSA-FPT\Machine learning\slide\DeCuong_HocMay_Summer2026.pdf>) | 5 | — | Đề cương học phần: 10 buổi, CLO1–4 |

Kèm theo: `D:\MSA-FPT\Machine learning\slide\ref-tree.md` — link cách tính tay CART & ID3 (cho [[decision-tree]]).

## 📚 Tài nguyên
> Sách, khóa học, bài viết, video tham khảo.

- 🖼️ Hình tự vẽ: `eigenvector-pca.png` (Eigenvector & PCA) · `chon-mo-hinh.png` (sơ đồ chọn mô hình) · `bias-variance-target.png` (4 ô bia bắn Bias-Variance — [[bias-variance]])
- 🎥 Tham khảo: StatQuest, 3Blue1Brown (Essence of Linear Algebra/Calculus)

---

## 🔗 Quy ước liên kết
- Dùng `[[tên-file]]` để liên kết tới ghi chú khác (vd: [[note]]).
- Mỗi khái niệm lớn → tách thành 1 file ghi chú riêng, rồi link về trang này.
- Trạng thái: ⬜ Chưa học · 🟡 Đang học · ✅ Đã nắm · 🔁 Cần ôn
