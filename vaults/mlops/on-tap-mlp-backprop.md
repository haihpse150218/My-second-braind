---
slug: on-tap-mlp-backprop
title: Ôn tập — MLP, forward, backpropagation & vanishing gradient
vault: mlops
type: concept
branch: F
order: 3
status: learning
tags: [mlops, on-tap, mlp, backpropagation, vanishing-gradient]
prev: [on-tap-linear-regression-gd]
next: [on-tap-hyperparameter]
related: [tu-ml-den-dl]
sources: ["ghi chép trên lớp"]
created: 2026-11-28
---

# Ôn tập — MLP, forward, backpropagation & vanishing gradient

> Tóm tắt 1 câu: **forward** đi xuôi $X \to Z_1 \to Z_2 \to Z_3 = \hat y$. **Backprop** đi ngược bằng chain rule, và mỗi tầng lùi về thêm một thừa số $\frac{\partial Z_k}{\partial Z_{k-1}}$. Gradient của **tầng đầu là tích của rất nhiều thừa số**: nếu mỗi thừa số < 1 thì tích **co về 0** (vanishing), nếu > 1 thì **phình to** (exploding).

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #3 ← cần [[on-tap-linear-regression-gd]] · → kế tiếp [[on-tap-hyperparameter]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #mlp #backpropagation #vanishing-gradient

---

## 💡 Ý chính

**1. Input**

$x = [a, b, c]$ là một **vector 3 chiều**, tức 3 feature, ví dụ diện tích, số phòng, tuổi nhà.

🚩 Ghi chép viết "ma trận 3 chiều". Đúng ra là **vector có 3 phần tử** (nằm trong không gian 3 chiều), không phải ma trận hay tensor 3 chiều. Mỗi $W_k$ mới là **ma trận**: tầng ẩn có $h_1$ neuron thì $W_1$ có kích thước $h_1 \times 3$.

**2. Forward: phải có hàm kích hoạt**

$$Z_1 = W_1 X + b_1,\; A_1 = \sigma(Z_1) \quad\to\quad Z_2 = W_2 A_1 + b_2,\; A_2 = \sigma(Z_2) \quad\to\quad Z_3 = W_3 A_2 + b_3 = \hat y$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $W_k$, $b_k$ | Ma trận trọng số và bias của tầng $k$ |
| $Z_k$ | Tổng có trọng số (pre-activation) |
| $\sigma$ | Hàm kích hoạt (ReLU, sigmoid, tanh) |
| $A_k$ | Output sau kích hoạt, đi vào tầng tiếp theo |

🚩 Ghi chép viết $Z_2 = W_2 Z_1$, $Z_3 = W_3 Z_2$, tức **không có hàm kích hoạt**. Khi đó:

$$\hat y = W_3 W_2 W_1 X = W' X$$

Ba tầng **sụp thành một tầng tuyến tính**, nên xếp sâu bao nhiêu cũng chỉ bằng [[on-tap-linear-regression-gd|linear regression]]. Hàm kích hoạt phi tuyến là thứ làm MLP mạnh hơn một đường thẳng ([[dl/ham-kich-hoat]]).

**3. Backprop: chain rule đi ngược**

Ghi chép đúng về **cấu trúc**:

$$\frac{\partial L}{\partial W_3} = \frac{\partial L}{\partial Z_3}\cdot\frac{\partial Z_3}{\partial W_3}$$
$$\frac{\partial L}{\partial W_2} = \frac{\partial L}{\partial Z_3}\cdot\frac{\partial Z_3}{\partial Z_2}\cdot\frac{\partial Z_2}{\partial W_2}$$
$$\frac{\partial L}{\partial W_1} = \frac{\partial L}{\partial Z_3}\cdot\frac{\partial Z_3}{\partial Z_2}\cdot\frac{\partial Z_2}{\partial Z_1}\cdot\frac{\partial Z_1}{\partial W_1}$$

Khi có hàm kích hoạt, mỗi "mắt xích" giữa hai tầng là:

$$\frac{\partial Z_k}{\partial Z_{k-1}} = W_k \cdot \sigma'(Z_{k-1})$$

Còn $\frac{\partial Z_k}{\partial W_k} = A_{k-1}$, tức là **input của tầng đó**. Đây cũng là dạng "lỗi × input" đã gặp ở linear regression.

- **Backprop hiệu quả là nhờ tái sử dụng**: tính $\frac{\partial L}{\partial Z_3}$ một lần rồi dùng lại cho cả $W_2$, $W_1$. Tính $\frac{\partial L}{\partial Z_2}$ một lần rồi dùng lại cho $W_1$. Lùi một tầng thì chỉ cần **nhân thêm một mắt xích** ([[dl/backpropagation]]).
- Sau khi có gradient, mỗi $W_k$ được cập nhật bằng gradient descent: $W_k \leftarrow W_k - \eta\,\frac{\partial L}{\partial W_k}$.

**4. Vanishing gradient: thứ "nhân vào gần về 0" là CHUỖI TÍCH**

🚩 Ghi chép viết "$w_t - u\cdot dL/dw < 1$" rồi "$< 0$ thì nhân vào gần về 0". **Cơ chế đó không đúng.** Công thức cập nhật trọng số không bị "nhân dồn" và không có ngưỡng 1 hay 0 nào ở đó. Thứ bị nhân dồn là **chuỗi mắt xích trong gradient của tầng đầu**:

$$\frac{\partial L}{\partial W_1} \propto \underbrace{\big(W_3\,\sigma'\big)\big(W_2\,\sigma'\big)\cdots}_{\text{mỗi tầng thêm 1 thừa số}}$$

| Mỗi thừa số $\lvert W_k\,\sigma'\rvert$ | Tích qua $n$ tầng | Hậu quả |
|---|---|---|
| **< 1** | → **0** | **Vanishing**: $\frac{\partial L}{\partial W_1} \approx 0$, nên $W_1 \leftarrow W_1 - \eta\cdot 0$ **gần như đứng yên**. Tầng đầu **không học được** |
| **> 1** | → **∞** | **Exploding**: bước cập nhật khổng lồ, loss ra `NaN` |
| **≈ 1** | ổn định | Gradient chảy về được tận tầng đầu |

**Con số cụ thể:** đạo hàm sigmoid tối đa chỉ bằng **0,25**. Qua 10 tầng: $0{,}25^{10} \approx 10^{-6}$, tức tầng đầu nhận gradient **nhỏ đi một triệu lần** so với tầng cuối ([[dl/vanishing-gradient]]).

## 🧩 Trực giác / Ví dụ

- Giống trò **truyền tin qua 10 người**: mỗi người chỉ nói lại 25% âm lượng. Tới người thứ 10 thì gần như không còn nghe thấy gì. Người đứng đầu hàng (tầng 1) **không bao giờ biết mình sai ở đâu**.

## ⚙️ Cách chữa (mỗi cách giữ cho thừa số ≈ 1)

| Cách | Vì sao hiệu quả |
|---|---|
| **ReLU** thay sigmoid | $\sigma' = 1$ khi $z > 0$, nên không co lại ([[dl/relu-vs-sigmoid]]) |
| **Khởi tạo He / Xavier** | Chọn độ lớn của $W$ sao cho $\lvert W\sigma'\rvert \approx 1$ ngay từ đầu |
| **BatchNorm** | Giữ $Z$ quanh 0, tránh vùng bão hoà nơi $\sigma' \approx 0$ ([[dl/batch-normalization]]) |
| **Residual (skip) connection** (ResNet) | $\frac{\partial}{\partial x}(F(x) + x) = F' + 1$: luôn có đường "+1" cho gradient đi thẳng ([[dl/resnet]]). *Skip connection* là tên chung cho mọi đường tắt (U-Net, DenseNet nối bằng concat). *Residual* là loại nối bằng **phép cộng**, và tầng chỉ học **phần dư** $F = H(x) - x$ |
| **Gradient clipping** | Chặn exploding: cắt gradient khi vượt ngưỡng ([[dl/exploding-gradient-clipnorm]]) |
| **LSTM/GRU** (cho RNN) | Cell state cộng dồn thay vì nhân dồn qua từng bước thời gian |

## 🩹 Còn overfit thì sao? Chữa NGƯỢC với vanishing

Vanishing là **học không được**. Overfit là **học thuộc lòng**: train rất tốt, gặp dữ liệu mới thì sai. Cách chữa là **thêm ràng buộc** ([[dl/underfit-vs-overfit]]).

**Chẩn đoán trước:** train loss giảm, còn val loss giảm rồi **quay đầu tăng** thì là overfit ([[dl/error-chart]]). Cả hai cùng cao là **underfit**, phải chữa ngược lại: tăng năng lực, *giảm* regularization.

| # | Cách | Ý tưởng |
|---|---|---|
| 1 | **Early stopping** | Dừng khi val loss thấp nhất, lấy lại trọng số tốt nhất. Rẻ nhất, nên luôn bật ([[dl/hai-chot-dung-train]] · [[dl/callbacks-keras]]) |
| 2 | **Thêm dữ liệu** | Tốt nhất nếu làm được |
| 3 | **Data augmentation** | Lật, xoay, cắt… nhưng **không được đổi nhãn** ([[dl/data-augmentation]]) |
| 4 | **Dropout** 0,2–0,5 | Tắt ngẫu nhiên neuron khi train, buộc mạng không dựa dẫm vào vài neuron |
| 5 | **L2 / weight decay** | $L + \lambda\sum w^2$: phạt trọng số lớn ([[ml/regularization]]) |
| 6 | **Thu nhỏ model** | Ít chỗ để học thuộc hơn |
| 7 | **Transfer learning** | Ít data thì giữ backbone đã train sẵn, chỉ train lại head ([[dl/transfer-learning]]) |
| 8 | **Cross-validation** | Để **đo đúng** mức overfit khi data ít, không phải để chữa ([[ml/cross-validation]]) |

⚠️ **Góc MLOps:** offline điểm cao mà online tụt thì chưa chắc là overfit. Kiểm **rò rỉ dữ liệu** ([[dl/chong-ro-ri-du-lieu]]) và **data drift** ([[data-drift-model-decay]]) trước, vì hai lỗi này trông giống overfit nhưng cách chữa khác hẳn.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Nghĩ vanishing là do **learning rate nhỏ**. Không phải: tăng $\eta$ thì tầng cuối (vốn đã có gradient lớn) sẽ **nổ**, còn tầng đầu vẫn gần 0. Vấn đề nằm ở **tỉ lệ gradient giữa các tầng**, không phải ở độ lớn chung.
- Nghĩ "loss vẫn giảm là ổn". Loss vẫn giảm được nhờ các tầng cuối học, trong khi các tầng đầu chết. Muốn biết thì **in norm của gradient theo từng tầng**.
- Theo paper ResNet, mạng rất sâu vẫn tệ đi dù đã có BatchNorm. Vanishing chỉ là **một phần** nguyên nhân, phần còn lại là bài toán **degradation**, tức khó tối ưu (xem [[tu-ml-den-dl]]).

---

## 🔗 Liên kết
- **Tiền đề:** [[on-tap-linear-regression-gd]]
- **Liên quan:** [[tu-ml-den-dl]] (mục "xếp càng nhiều tầng càng tốt? Không")
- **Liên môn:** [[dl/perceptron]] · [[dl/forward-pass]] · [[dl/backpropagation]] · [[dl/ham-kich-hoat]] · [[dl/vanishing-gradient]] · [[dl/relu-vs-sigmoid]] · [[ml/chain-rule]] · [[ml/neural-network]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp ngày 2026-11-28 (`D:\MSA-FPT\MLOps\note.md`)
