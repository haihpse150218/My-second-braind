---
slug: on-tap-hyperparameter
title: Ôn tập — Hyperparameter (siêu tham số) & cách tìm
vault: mlops
type: concept
branch: F
order: 4
status: learning
tags: [mlops, on-tap, hyperparameter, tuning, grid-search, random-search, bayesian-optimization]
prev: [on-tap-mlp-backprop]
next: [on-tap-transfer-learning]
related: [on-tap-linear-regression-gd]
sources: ["ghi chép trên lớp"]
created: 2026-11-29
---

# Ôn tập — Hyperparameter (siêu tham số) & cách tìm

> Tóm tắt 1 câu: **parameter** ($w$, $b$) do model **tự học** từ data. **Hyperparameter** (learning rate, epoch, batch size…) do **mình đặt trước** khi train. Vì không có công thức ra ngay giá trị đúng, ta phải **thử nhiều bộ** rồi chọn bộ có điểm tốt nhất trên **tập validation**.

**Ngày tạo:** 2026-11-29
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #4 ← cần [[on-tap-mlp-backprop]] · → kế tiếp [[on-tap-transfer-learning]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #hyperparameter #tuning

---

## 💡 Ý chính

🚩 Ghi chép ban đầu viết "High paramiter". Đúng ra là **Hyperparameter**, dịch là **siêu tham số**.

**1. Hai loại "tham số"**

| | **Parameter** (tham số) | **Hyperparameter** (siêu tham số) |
|---|---|---|
| Ai quyết định? | **Model tự học** từ data | **Mình tự đặt** trước khi train |
| Khi nào có? | Trong lúc train | Trước khi train |
| Ví dụ | Weight $w$, bias $b$ trong $\hat y = wx + b$ | Learning rate, số epoch, batch size |

Ở [[on-tap-linear-regression-gd]], công thức $w \leftarrow w - \eta\,\frac{\partial L}{\partial w}$ chứa cả hai loại: $w$ là **parameter** (gradient descent tự cập nhật), còn $\eta$ là **hyperparameter** (mình chọn).

**2. Các hyperparameter hay gặp**

| Hyperparameter | Ảnh hưởng |
|---|---|
| **Learning rate** $\eta$ | Mỗi bước chỉnh weight nhiều hay ít. Quá lớn thì nhảy lung tung, không hội tụ (có thể ra `NaN`). Quá nhỏ thì học rất chậm ([[ml/learning-rate]]) |
| **Epoch** | Số lần đi hết toàn bộ data. Nhiều quá thì dễ overfit, nên thường đi kèm early stopping |
| **Batch size** | Mỗi lần cập nhật weight thì xem bao nhiêu mẫu. Hay chỉnh **cùng** learning rate ([[dl/batch-size-va-learning-rate]]) |
| **Số layer, số neuron** | Model to hay nhỏ |
| **Dropout, L2 ($\lambda$)** | Mức ràng buộc chống overfit ([[ml/regularization]]) |
| **Số layer mở khóa** | Riêng với transfer learning: freeze bao nhiêu, train bao nhiêu ([[on-tap-transfer-learning]]) |

**3. Ba cách tìm (hyperparameter tuning)**

| Cách | Làm gì | Ưu / nhược |
|---|---|---|
| **Grid Search** | Thử **tất cả** tổ hợp. Ví dụ $\eta \in \{0{,}1;\ 0{,}01;\ 0{,}001\}$ × batch $\in \{16, 32, 64\}$ thì phải train $3 \times 3 = 9$ lần | Không sót tổ hợp nào, nhưng số lần train **nhân lên** theo mỗi hyperparameter thêm vào |
| **Random Search** | **Bốc ngẫu nhiên** một số tổ hợp | Nhanh hơn, thực tế thường **không kém** Grid. Lý do: chỉ vài hyperparameter thật sự quan trọng, và random thử được nhiều giá trị khác nhau của chúng hơn |
| **Bayesian Optimization** (ví dụ Optuna) | **Học từ các lần thử trước** để đoán vùng giá trị tốt, rồi thử tiếp ở đó | "Thông minh" nhất, tốn ít lần train nhất |

Xem thêm: [[ml/hyperparameter-tuning]].

## 🧩 Trực giác / Ví dụ

- **Nấu cơm:** hyperparameter là thứ mình chọn trước (bao nhiêu nước, lửa to hay nhỏ, nấu bao lâu). Parameter là thứ tự diễn ra trong nồi (hạt gạo nở, chín dần), mình không chỉnh tay được. Chọn nước và lửa sai thì cơm khê hoặc sống, dù gạo ngon.
- **Mẹo thực tế:** learning rate nên thử theo **thang log** (0,1 → 0,01 → 0,001), không thử 0,1 → 0,2 → 0,3.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **Chọn hyperparameter bằng tập test.** Sai: phải chọn trên tập **validation**. Nếu dùng test để chọn thì test đã "lộ đề", điểm cuối cùng bị **ăn gian** và cao hơn thực tế. Data ít thì dùng [[ml/cross-validation]].
- Nghĩ hyperparameter **tự học được** trong lúc train như weight. Không: gradient descent chỉ cập nhật parameter, còn hyperparameter đứng yên suốt một lần train.

## 🏭 Góc MLOps

Mỗi lần thử là một **experiment**. Phải **ghi lại** bộ hyperparameter, seed, version data và điểm validation của từng lần (ví dụ bằng MLflow), thì sau này mới tái lập được model tốt nhất.

---

## 🔗 Liên kết
- **Tiền đề:** [[on-tap-mlp-backprop]] · [[on-tap-linear-regression-gd]]
- **Kế tiếp:** [[on-tap-transfer-learning]]
- **Liên môn:** [[ml/hyperparameter-tuning]] · [[ml/learning-rate]] · [[dl/batch-size-va-learning-rate]] · [[ml/regularization]] · [[ml/cross-validation]] · [[ml/overfitting]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp (`D:\MSA-FPT\MLOps\note.md`)
