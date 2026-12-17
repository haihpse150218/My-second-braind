---
slug: barlow-twins
title: Barlow Twins — ép ma trận tương quan chéo về ma trận đơn vị
vault: dl
type: concept
branch: D
order: 12
status: learning
tags: [dl, self-supervised, representation-collapse, barlow-twins, redundancy-reduction]
prev: [infonce-ntxent, contrastive-loss]
next: [vicreg]
related: [data-augmentation, batch-normalization, vit, mlops/on-tap-imbalance-anomaly, ml/foundation-model]
sources: ["Zbontar, Jing, Misra, LeCun & Deny 2021 — Barlow Twins", "Barlow 1961 — redundancy reduction", "Bardes et al. 2022 — VICReg"]
created: 2026-12-17
---

# Barlow Twins — ép ma trận tương quan chéo về ma trận đơn vị

> Tóm tắt 1 câu: Cho 2 bản augment của cùng một batch qua cùng một mạng, tính **ma trận tương quan chéo** `d × d` giữa feature của 2 nhánh, rồi ép nó về **ma trận đơn vị**: đường chéo = 1 (mỗi chiều **bất biến** với augmentation), ngoài đường chéo = 0 (các chiều **không trùng lặp** nhau). Không cần negative, batch lớn, momentum encoder hay stop-gradient.

**Ngày tạo:** 2026-12-17
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #12 ← cần [[infonce-ntxent]] · [[contrastive-loss]] (mục chống collapse) · → kế tiếp [[vicreg]]
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #self-supervised #representation-collapse

---

## 💡 Ý tưởng gốc: nguyên lý giảm dư thừa của Barlow

Tên lấy từ nhà thần kinh học **Horace Barlow** (1961). Ông cho rằng hệ thần kinh cảm giác mã hoá tín hiệu sao cho các nơ-ron **ít trùng lặp thông tin** với nhau nhất có thể (*redundancy reduction*). Hai nơ-ron luôn bật tắt cùng lúc thì một trong hai là thừa.

Bài Barlow Twins đem đúng ý đó vào self-supervised:
- Một **feature tốt** thì **không đổi** khi ảnh bị augment (cắt, đổi màu).
- Và các chiều của feature **không lặp lại** thông tin của nhau.

"Twins" là **2 bản augment** của cùng ảnh, đi qua 2 nhánh giống hệt nhau.

## 🔢 Kiến trúc và loss

```
           ┌─ augment ─▶ Y^A ─▶ encoder f ─▶ projector (MLP 3 tầng, 8192) ─▶ Z^A ─┐
batch X ───┤                    (chung trọng số)                                  ├─▶ ma trận C (d×d) ─▶ loss
           └─ augment ─▶ Y^B ─▶ encoder f ─▶ projector                       ─▶ Z^B ─┘
Train xong: vứt projector, giữ encoder.
```

**Bước 1 — chuẩn hoá theo batch:** mỗi chiều của `Z^A`, `Z^B` được trừ trung bình và chia độ lệch chuẩn **trên batch** (mean 0, std 1).

**Bước 2 — ma trận tương quan chéo** giữa 2 nhánh, `n` là batch size:

$$C_{ij} = \frac{1}{n}\sum_{b} z^{A}_{b,i}\, z^{B}_{b,j} \qquad (\text{giá trị trong } [-1, 1])$$

`C_ij` đo chiều `i` của nhánh A tương quan với chiều `j` của nhánh B tới đâu, tính trên cả batch.

**Bước 3 — loss:**

$$\mathcal{L} = \underbrace{\sum_i (1 - C_{ii})^2}_{\text{invariance}} \;+\; \lambda \underbrace{\sum_i \sum_{j \ne i} C_{ij}^2}_{\text{giảm dư thừa}}$$

| Số hạng | Ép gì | Nghĩa |
|---|---|---|
| **Invariance** (đường chéo → 1) | Chiều `i` của bản A và chiều `i` của bản B **tương quan hoàn toàn** | Feature không đổi khi augment |
| **Giảm dư thừa** (ngoài chéo → 0) | Chiều `i` và chiều `j ≠ i` **không tương quan** | Mỗi chiều mang thông tin riêng |

`λ ≈ 5·10⁻³`. Nhỏ vì số ô ngoài đường chéo (`d² − d` ≈ 67 triệu với `d = 8192`) nhiều hơn số ô trên đường chéo (`d`) tới hàng nghìn lần. Không có `λ` nhỏ thì số hạng giảm dư thừa át hẳn.

```
        Mục tiêu: C → I
   ┌                     ┐
   │ 1   0   0   …   0   │   đường chéo = 1  → bất biến với augmentation
   │ 0   1   0   …   0   │
   │ 0   0   1   …   0   │   ngoài chéo = 0  → các chiều không trùng lặp
   │ …               …   │
   │ 0   0   0   …   1   │
   └                     ┘
```

## 🧲 Vì sao không sụp

| Kiểu collapse | Cái gì chặn |
|---|---|
| **Toàn phần** (mọi ảnh ra cùng 1 vector) | Chuẩn hoá theo batch ép mỗi chiều có std = 1. Feature hằng số thì không thể có tương quan bằng 1 trên đường chéo |
| **Theo chiều** (8192 chiều chỉ là bản sao của vài chiều) | Số hạng ngoài đường chéo: hai chiều giống nhau thì `C_ij` lớn và bị phạt |

So với SimCLR: SimCLR chống collapse bằng cách **so các mẫu với nhau** (đẩy ảnh khác ra). Barlow Twins chống bằng cách **so các chiều feature với nhau**. Vì không so mẫu với mẫu nên **không cần nhiều negative**, kéo theo không cần batch lớn.

## 🧩 Trực giác

Hai anh em sinh đôi cùng xem một bức ảnh, nhưng mỗi người thấy một bản bị cắt và đổi màu khác nhau. Cả hai điền cùng một bảng hỏi 8192 câu. Sau khi làm vậy với cả trăm bức ảnh:
- **Đường chéo = 1:** với **câu thứ i**, câu trả lời của anh luôn khớp với của em, dù hai người thấy hai bản khác nhau. Câu đó đo đúng nội dung ảnh chứ không đo màu hay cách cắt.
- **Ngoài chéo = 0:** câu 5 và câu 17 không được luôn trả lời theo cùng một kiểu. Nếu thế thì một câu là thừa, phí một chỗ trên bảng hỏi.

## ⚖️ So với SimCLR, BYOL, VICReg

| | **SimCLR** | **BYOL** | **Barlow Twins** | **VICReg** ([[vicreg]]) |
|---|---|---|---|---|
| Chống collapse bằng | Negative trong batch | Predictor + EMA teacher + stop-gradient | Ma trận tương quan **chéo giữa 2 nhánh** → I | 3 số hạng **trong từng nhánh** |
| Batch lớn | **Cần** (4096) | Không nhiều | Không nhiều; batch 256 chỉ tụt nhẹ | Không nhiều |
| Mạng bất đối xứng | Không | **Cần** | Không | Không |
| Chiều projector lớn hơn | Bão hoà sớm | Bão hoà sớm | **Càng lớn càng tốt** (tới 16384) | Càng lớn càng tốt |
| 2 nhánh chung trọng số | Có | Gần như (EMA) | **Có** (vì C so chiều `i` của 2 nhánh) | **Không bắt buộc** |
| Linear eval ImageNet, ResNet-50 | ~69% | ~74% | ~73% | ~73% |

**Barlow Twins → VICReg:** VICReg giữ ý "phạt thống kê của feature" nhưng tách thành 3 số hạng rời: invariance (MSE), variance (std mỗi chiều ≥ γ), covariance (ngoài chéo của ma trận hiệp phương sai **trong một nhánh**). Nhờ vậy không cần chuẩn hoá theo batch và hai nhánh có thể khác nhau, ví dụ ảnh ↔ âm thanh.

## ⚙️ Code (PyTorch)

```python
import torch

def off_diagonal(m):
    return m - torch.diag(torch.diag(m))

def barlow_twins_loss(z1, z2, lambd=5e-3, eps=1e-5):
    n, d = z1.shape

    # Bước 1: chuẩn hoá theo batch (mean 0, std 1 mỗi chiều)
    z1 = (z1 - z1.mean(dim=0)) / (z1.std(dim=0) + eps)
    z2 = (z2 - z2.mean(dim=0)) / (z2.std(dim=0) + eps)

    # Bước 2: ma trận tương quan chéo d × d
    c = (z1.T @ z2) / n

    # Bước 3: đường chéo → 1, ngoài chéo → 0
    on_diag = (torch.diagonal(c) - 1).pow(2).sum()
    off_diag = off_diagonal(c).pow(2).sum()
    return on_diag + lambd * off_diag
```

Bản chính thức chuẩn hoá bằng `nn.BatchNorm1d(d, affine=False)` rồi tính `c = bn(z1).T @ bn(z2) / n`, cùng ý như trên.

## 🏭 Góc thực chiến

- **Ít phải chỉnh:** chỉ có `λ` và chiều projector. Bài gốc cho thấy kết quả khá ổn định khi đổi `λ` trong một khoảng rộng.
- **Projector càng rộng càng tốt** nhưng tốn bộ nhớ: ma trận `C` có `d²` ô (8192² ≈ 67 triệu số), và tầng cuối projector cũng lớn.
- **Augmentation vẫn quyết định** như SimCLR: cắt ngẫu nhiên + đổi màu ([[data-augmentation]]).
- **Theo dõi collapse:** log giá trị trung bình trên đường chéo của `C` (nên tiến về 1) và trung bình bình phương ngoài chéo (nên tiến về 0). Đường chéo đứng yên thấp là feature chưa bất biến; ngoài chéo không giảm là các chiều đang trùng lặp.
- **Deep one-class:** cùng ý như [[vicreg]]: pretrain trên dữ liệu bình thường rồi chấm điểm bằng kNN trên feature, xem [[mlops/on-tap-imbalance-anomaly]]. Đây là hướng thử, chưa phải công thức có sẵn.

## ⚠️ Lỗi thường gặp

- **Quên chuẩn hoá theo batch trước khi tính `C`.** Lúc đó `C` không còn là tương quan (giá trị không nằm trong [−1, 1]), đường chéo = 1 mất nghĩa và mạng có thể sụp.
- **Đặt `λ = 1`.** Số hạng ngoài đường chéo có hàng chục triệu ô nên át hết số hạng invariance; model chỉ lo làm các chiều không tương quan mà không học bất biến.
- **Batch quá nhỏ** (vài chục). `C` là thống kê trên batch nên rất nhiễu. Không cần 4096 nhưng vài trăm là hợp lý.
- **Lấy `Z` sau projector làm feature cho bài sau.** Phải lấy đầu ra của encoder, như SimCLR vứt projection head.
- **Nghĩ ngoài chéo = 0 nghĩa là các chiều độc lập.** Chỉ là **không tương quan tuyến tính**; các chiều vẫn có thể phụ thuộc phi tuyến.

---

## 🔗 Liên kết
- **Tiền đề:** [[infonce-ntxent]] · [[contrastive-loss]] (collapse, alignment, uniformity) · [[batch-normalization]] (chuẩn hoá theo batch)
- **Dẫn tới:** [[vicreg]] (tách thành 3 số hạng, bỏ ràng buộc chung trọng số)
- **Liên quan:** [[data-augmentation]] · [[vit]]
- **Liên môn:** [[mlops/on-tap-imbalance-anomaly]] · [[ml/foundation-model]]

## 📚 Nguồn
- Zbontar, Jing, Misra, LeCun & Deny 2021, *Barlow Twins: Self-Supervised Learning via Redundancy Reduction* (ICML)
- Barlow 1961, *Possible Principles Underlying the Transformations of Sensory Messages*
- Bardes, Ponce & LeCun 2022, *VICReg* (ICLR) — bản kế thừa
- Chen et al. 2020, *SimCLR* · Grill et al. 2020, *BYOL* — số liệu linear eval để so sánh
