---
slug: phuong-sai-ket-qua-thuc-nghiem
title: Vì sao kết quả mỗi lần chạy mỗi khác (phương sai kết quả thực nghiệm)
vault: ml
type: concept
branch: D
order: 8
status: learning
tags: [ml, variance, thuc-nghiem, seed, danh-gia]
prev: [bias-variance, cross-validation]
next: [tai-lap-ket-qua]
related: [overfitting, sgd, lay-mau, regularization, ensemble-learning, kiem-dinh-gia-thuyet, class-imbalance]
sources: ["ghi chú tự học"]
created: 2026-12-05
---

# Vì sao kết quả mỗi lần chạy mỗi khác

> Tóm tắt 1 câu: Con số accuracy bạn thấy chỉ là **một mẫu ngẫu nhiên** của một đại lượng có phân phối, chịu ba tầng ngẫu nhiên chồng lên nhau: **tập test nhỏ**, **tập train nhỏ**, và **thuật toán tối ưu ngẫu nhiên**.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #8 ← cần [[bias-variance]] · [[cross-validation]] · → kế tiếp [[tai-lap-ket-qua]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #variance #thuc-nghiem #seed

---

## 💡 Ý chính
Ba tầng, từ ngoài vào trong:

1. **Tầng 1 — Test chỉ là một mẫu (sai số ước lượng).** Ta muốn biết sai số thật $R(f)$ trên toàn phân phối nhưng chỉ đo được $\hat R$ trên $n_{test}$ mẫu. Độ lệch chuẩn $\propto 1/\sqrt{n}$.
2. **Tầng 2 — Train cũng chỉ là một mẫu (variance của model).** Dữ liệu ít, model linh hoạt → model nhạy với vài mẫu → [[overfitting]].
3. **Tầng 3 — Tối ưu không lồi (ngẫu nhiên thuật toán).** Loss có nhiều cực tiểu; khởi tạo và thứ tự mini-batch ([[sgd]]) khác nhau → nghiệm khác nhau. Ít dữ liệu + nhiều tham số thì có vô số nghiệm fit tốt train nhưng dự đoán khác nhau.

Cố định split chỉ khoá phần dữ liệu. Tầng 1 vẫn ở đó và **khuếch đại** tầng 3: model đổi dự đoán 1–2 mẫu biên là accuracy nhảy vài phần trăm.

## 🧩 Trực giác / Ví dụ
- 100 mẫu, chia 70/30, accuracy thật khoảng 80%. Độ lệch chuẩn do test nhỏ: $\sqrt{0.8\cdot0.2/30}\approx7.3\%$ → khoảng tin cậy 95% rộng khoảng ±14%.
- Lần 1 ra 73%, lần 2 ra 87% vẫn là bình thường, chưa chắc model tốt hơn.

## 🔢 Công thức

$$\text{Sai số kỳ vọng}=\text{Bias}^2+\text{Variance}+\text{Noise}$$

$$\text{Var}_{\text{quan sát}}\approx \text{Var}_{\text{test}}+\text{Var}_{\text{thuật toán}}$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $R(f)$ | sai số tổng quát thật trên toàn phân phối |
| $\hat R(f)$ | sai số đo trên tập test |
| $\text{Var}_{\text{test}}$ | nhiễu do test ít mẫu (tầng 1) |
| $\text{Var}_{\text{thuật toán}}$ | nhiễu do seed, khởi tạo, shuffle, GPU (tầng 3) |

## 🔀 Shuffle & mini-batch: variance hay bias?
Mỗi iteration dùng gradient của một mini-batch $B$ để ước lượng gradient toàn tập:

$$\mathbb{E}\big[\nabla L_B\big]=\nabla L=\frac{1}{N}\sum_{i=1}^{N}\nabla\ell_i$$

- **Không bias** khi mini-batch là mẫu **ngẫu nhiên đồng đều**: mọi mẫu có xác suất như nhau rơi vào bất kỳ batch nào. Xáo rồi cắt batch, mỗi mẫu dùng đúng 1 lần mỗi epoch, thỏa điều kiện này. ([[sgd]])
- Điều kiện là "không ưu ái mẫu/nhóm nào", chứ không phải "iteration phải trúng mẫu cố định".
- **Batch lệch tỉ lệ ≠ bias.** Ví dụ chó/mèo 50/50, batch 8 chỉ ra đúng 4/4 khoảng $\binom{8}{4}/2^8\approx 27\%$. Batch riêng lẻ lệch, nhưng trung bình qua nhiều batch vẫn 50/50 → đây là **variance** (gradient nhiễu), không phải bias.
- Tương tự khi chia train/test: tổng 50/50 không đảm bảo test 30 mẫu cũng 15/15 (độ lệch chuẩn khoảng 2.3 mẫu) → nhiễu do **lấy mẫu** ([[lay-mau]]), xử lý bằng `stratify`.

| Tình huống | Bias hay variance |
|---|---|
| Shuffle đúng, batch nhỏ | variance (gradient nhiễu) |
| Không shuffle, dữ liệu xếp theo lớp | bias (kéo theo thứ tự) |
| Shuffle mẫu rời khi dữ liệu có nhóm (bệnh nhân, chuỗi thời gian) | bias/rò rỉ → đánh giá lạc quan |
| `drop_last=True` mà không shuffle | bias (mẫu cuối không bao giờ được học) |
| `WeightedRandomSampler` cân bằng lớp | bias có chủ đích (đổi mục tiêu để bắt lớp hiếm) |
| Batch cuối nhỏ, loss lấy trung bình theo batch | bias nhẹ (mẫu ở batch nhỏ nặng hơn) |

Chốt: shuffle đúng cách → **bias bằng 0 nhưng variance còn**. Variance làm kết quả mỗi lần chạy mỗi khác; bias làm mọi lần cùng lệch về một hướng. Seed khóa cho variance **lặp lại được**, không làm nó biến mất → giảm bằng tăng batch size hoặc chạy nhiều seed.

## ⚙️ Khi nào quan trọng / Cách xử lý
1. **Báo cáo phân phối**, không báo một con số: trung bình ± độ lệch chuẩn qua 5–10 seed hoặc qua [[cross-validation]].
2. **Thêm dữ liệu**: giảm cả tầng 1 và 2, hiệu quả nhất.
3. Giảm độ phức tạp model hoặc dùng [[regularization]].
4. **Ensemble** ([[ensemble-learning]], bagging) để triệt nhiễu thuật toán.
5. So hai phương pháp: chỉ tin nếu chênh lệch **lớn hơn độ lệch chuẩn qua các seed**; có thể dùng [[kiem-dinh-gia-thuyet]].
6. Dùng `stratify` khi chia, đặc biệt khi [[class-imbalance]].

## ⚠️ Lỗi thường gặp / Điều dễ nhầm
- "Đã cố định split rồi mà vẫn lệch" → vẫn còn seed khởi tạo, shuffle, dropout, augmentation, GPU. Xem [[tai-lap-ket-qua]].
- Coi chênh 2–3% trên test 30 mẫu là "model tốt hơn" → thường chỉ là nhiễu.
- Dao động giữa các lần chạy là **thông tin** (dữ liệu chưa đủ để model và phép đo ổn định), không chỉ là lỗi cần dập.

## 🔗 Liên kết
- **Tiền đề:** [[bias-variance]], [[cross-validation]]
- **Dẫn tới:** [[tai-lap-ket-qua]]
- **Liên quan:** [[overfitting]], [[sgd]], [[ensemble-learning]], [[kiem-dinh-gia-thuyet]]

## ❓ Câu hỏi mở
- Bao nhiêu seed là đủ để ước lượng độ lệch chuẩn đáng tin?
- Với dữ liệu rất nhỏ, nested CV có đáng chi phí không?

## 📚 Nguồn
- Ghi chú tự học 2026-12-05
