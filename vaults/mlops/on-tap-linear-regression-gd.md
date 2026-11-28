---
slug: on-tap-linear-regression-gd
title: Ôn tập — Linear Regression & Gradient Descent
vault: mlops
type: concept
branch: F
order: 2
status: learning
tags: [mlops, on-tap, linear-regression, gradient-descent]
prev: [tu-ml-den-dl]
next: [on-tap-mlp-backprop]
related: [tu-ml-den-dl]
sources: ["ghi chép trên lớp"]
created: 2026-11-28
---

# Ôn tập — Linear Regression & Gradient Descent

> Tóm tắt 1 câu: đoán giá nhà bằng $\hat y = wx + b$. Đo độ sai bằng **MSE**. Bắt đầu từ $w$ bất kỳ rồi **lặp**: $w \leftarrow w - \eta \cdot \frac{\partial L}{\partial w}$. Dấu trừ tự lo việc đi đúng hướng. Hiểu vòng lặp này là hiểu được **backpropagation**, vì backprop chỉ là cách tính $\frac{\partial L}{\partial w}$ cho mạng nhiều lớp.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #2 ← cần [[tu-ml-den-dl]] · → kế tiếp [[on-tap-mlp-backprop]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #linear-regression #gradient-descent

---

## 💡 Ý chính

**1. Model**

$$\hat y = wx + b$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $x$ | Feature (ví dụ diện tích nhà) |
| $y$, $\hat y$ | Giá thật và giá dự đoán |
| $w$ | Trọng số: tăng 1 m² thì giá tăng bao nhiêu |
| $b$ | Bias, hay hệ số chặn: giá "nền" khi $x = 0$ |

🚩 Ghi chép trên lớp viết $\hat y = wx$, tức **thiếu $b$**. Không có $b$ thì đường thẳng **bắt buộc đi qua gốc toạ độ**, mà giá nhà không bằng 0 khi diện tích bằng 0. Nhiều feature thì $\hat y = \mathbf{w}^\top\mathbf{x} + b$.

**2. Cost function: MSE**

$$L(w,b) = \frac{1}{N}\sum_{i=1}^{N}(\hat y_i - y_i)^2 = \frac{1}{N}\sum_{i=1}^{N}(wx_i + b - y_i)^2$$

- 🚩 $(\hat y_i - y_i)^2$ một mình chỉ là **sai số bình phương của 1 mẫu**. **MSE** là **trung bình** của nó trên cả $N$ mẫu. Ghi chép viết lại thành `cost = (wx − yi)²` là đã **rơi mất $\frac{1}{N}\sum$**.
- 🚩 Mục tiêu học không phải là "tìm cost function bé nhất". Cost function là **cố định**. Thứ ta tìm là **$w, b$ làm cho cost nhỏ nhất**: $w^* = \arg\min_w L(w)$.
- Vì sao bình phương: luôn dương, phạt lỗi lớn nặng hơn, và **đạo hàm được** ở mọi điểm (khác với trị tuyệt đối).

**3. Đạo hàm cho biết hướng đi**

Đạo hàm $\frac{dL}{dw}$ là **độ dốc của tiếp tuyến** tại $w$ hiện tại:

| Dấu $\frac{dL}{dw}$ | Đồ thị tại $w$ | Muốn giảm $L$ thì | $-\eta\frac{dL}{dw}$ |
|---|---|---|---|
| **< 0** | Đang **đi xuống** (cực tiểu ở bên phải) | **Tăng** $w$ | Dương → $w$ tăng ✅ |
| **> 0** | Đang **đi lên** (cực tiểu ở bên trái) | **Giảm** $w$ | Âm → $w$ giảm ✅ |
| **= 0** | Đáy (cực tiểu) | Dừng | 0 |

**4. Công thức cập nhật: luôn là dấu TRỪ**

$$w_{t+1} = w_t - \eta \cdot \frac{\partial L}{\partial w}\bigg|_{w_t} \qquad b_{t+1} = b_t - \eta \cdot \frac{\partial L}{\partial b}\bigg|_{b_t}$$

🚩 Ghi chép viết "$w_t$ **cộng hoặc trừ** $u \cdot dL/dw$". Thực ra **không cần chọn dấu**: luôn trừ, vì dấu của đạo hàm đã chứa sẵn hướng (xem bảng trên). Ký hiệu "$u$" trên lớp là **learning rate $\eta$** ([[ml/learning-rate]]).

Với MSE, gradient tính được ra công thức cụ thể:

$$\frac{\partial L}{\partial w} = \frac{2}{N}\sum_{i}(wx_i + b - y_i)\,x_i \qquad \frac{\partial L}{\partial b} = \frac{2}{N}\sum_{i}(wx_i + b - y_i)$$

Đọc công thức: **lỗi × feature**. Mẫu nào sai nhiều và có $x$ lớn thì kéo $w$ mạnh nhất.

## 🧩 Ví dụ tính tay (3 điểm, không có $b$ cho gọn)

Dữ liệu $x = [1, 2, 3]$, $y = [2, 4, 6]$, đáp án đúng là $w^* = 2$. Khởi tạo $w_0 = 0$, $\eta = 0{,}1$.

| Bước | $w$ | Lỗi $wx_i - y_i$ | $\frac{dL}{dw} = \frac{2}{3}\sum(\text{lỗi}\cdot x_i)$ | $w$ mới |
|---|---|---|---|---|
| 0 | 0 | −2, −4, −6 | $\frac{2}{3}(−2−8−18) = −18{,}67$ | $0 + 1{,}867 =$ **1,867** |
| 1 | 1,867 | −0,13, −0,27, −0,40 | $\frac{2}{3}(−1{,}87) = −1{,}24$ | **1,991** |
| 2 | 1,991 | … | ≈ −0,08 | **≈ 2,000** ✅ |

- Đạo hàm **âm** nên $w$ **tăng**, đúng như bảng ở mục 3. Càng gần đáy thì đạo hàm càng nhỏ, nên bước cũng tự nhỏ lại.
- ⚠️ Thử **$\eta = 0{,}3$**: mỗi bước nhân sai số với $(1 - 0{,}3 \times 9{,}33) = -1{,}8$, nên $w$ **nhảy qua lại và phân kỳ**. Với dữ liệu này, $\eta$ phải nhỏ hơn khoảng 0,21. Learning rate quá lớn là lỗi train đầu tiên cần nghi.

## ⚙️ Khởi tạo $w$ thế nào?

- **Linear regression + MSE là hàm lồi** (hình cái bát, chỉ một đáy), nên **khởi tạo ở đâu cũng về cùng một đáy**. Thường khởi tạo bằng 0 hoặc số ngẫu nhiên nhỏ ([[ml/toi-uu-loi]]).
- 🔎 Linear regression còn có **nghiệm đóng (normal equation)** $\mathbf{w} = (X^\top X)^{-1}X^\top \mathbf{y}$, giải ra một phát không cần lặp. Gradient descent được dùng khi dữ liệu **quá lớn**, vì nghịch đảo ma trận rất tốn, hoặc khi model **không có nghiệm đóng** (mạng nơ-ron).
- Với **mạng nơ-ron**, hàm loss không lồi nên khởi tạo **rất quan trọng**: khởi tạo toàn số 0 thì mọi neuron học giống hệt nhau. Phải dùng Xavier/He init.

## 🔗 Cầu nối sang backpropagation

- Gradient descent = **cách đi xuống dốc**. Backpropagation = **cách tính độ dốc** $\frac{\partial L}{\partial w}$ cho **từng** trọng số trong mạng nhiều lớp, bằng chain rule đi ngược từ loss về input ([[ml/chain-rule]] · [[dl/backpropagation]]).
- Linear regression chính là **mạng nơ-ron 1 neuron, không có activation**. Công thức "lỗi × input" ở trên là dạng đơn giản nhất của cái mà backprop tính ở mỗi tầng.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Quên chuẩn hoá feature: diện tích (~100) và số phòng (~3) chênh nhau quá xa, nên một learning rate không hợp cho cả hai và GD đi zig-zag ([[ml/chuan-hoa-du-lieu]]).
- Tính gradient trên toàn bộ dữ liệu mỗi bước (batch GD) rất chậm với dữ liệu lớn. Thực tế dùng **mini-batch SGD** ([[ml/sgd]]).

---

## 🔗 Liên kết
- **Tiền đề:** [[tu-ml-den-dl]]
- **Liên môn:** [[ml/linear-regression]] · [[ml/loss-function]] · [[ml/gradient-descent]] · [[ml/dao-ham]] · [[ml/learning-rate]] · [[ml/toi-uu-loi]] · [[ml/sgd]] · [[dl/backpropagation]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp ngày 2026-11-28 (`D:\MSA-FPT\MLOps\note.md`)
