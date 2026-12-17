---
slug: vicreg
title: VICReg — chống collapse bằng 3 số hạng, không cần negative
vault: dl
type: concept
branch: D
order: 13
status: learning
tags: [dl, self-supervised, representation-collapse, vicreg, barlow-twins]
prev: [barlow-twins, infonce-ntxent, contrastive-loss]
next: []
related: [data-augmentation, vit, mlops/on-tap-imbalance-anomaly, ml/foundation-model]
sources: ["Bardes, Ponce & LeCun 2022 — VICReg", "Zbontar et al. 2021 — Barlow Twins", "Jing et al. 2022 — Dimensional collapse"]
created: 2026-12-17
---

# VICReg — chống collapse bằng 3 số hạng, không cần negative

> Tóm tắt 1 câu: **V**ariance – **I**nvariance – **C**ovariance **Reg**ularization. Kéo 2 bản augment của cùng ảnh lại gần (**invariance**), và chặn collapse **trực tiếp** bằng cách giữ **độ lệch chuẩn từng chiều** feature không tụt (**variance**) và ép các chiều **không tương quan** (**covariance**). Không cần negative, batch lớn, momentum encoder hay stop-gradient.

**Ngày tạo:** 2026-12-17
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #13 ← cần [[barlow-twins]] · [[infonce-ntxent]] · [[contrastive-loss]] (mục chống collapse)
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #self-supervised #representation-collapse

---

## 💡 Vấn đề VICReg giải

Self-supervised kiểu "2 bản augment của cùng ảnh phải ra feature giống nhau" có **đường tắt**: cho **mọi ảnh** ra cùng 1 vector. Hai bản giống nhau tuyệt đối, loss = 0, feature vô dụng. Đó là **representation collapse**.

| Cách chặn | Model | Nhược |
|---|---|---|
| Đẩy các ảnh khác ra (negative) | SimCLR, MoCo ([[infonce-ntxent]]) | Cần **nhiều negative**: batch lớn hoặc hàng đợi |
| Mẹo kiến trúc bất đối xứng | BYOL, SimSiam | Chạy được nhưng **khó giải thích** vì sao không sụp |
| **Phạt thẳng vào thống kê của feature** | Barlow Twins, **VICReg** | Phải chỉnh 3 hệ số |

VICReg chọn cách thứ ba và làm nó **tường minh**: mỗi kiểu sụp có một số hạng riêng chặn lại.

## 🔢 Kiến trúc và loss

```
           ┌─ augment ─▶ x  ─▶ encoder f ─▶ y  ─▶ expander h (MLP 3 tầng, 8192 chiều) ─▶ Z  ─┐
ảnh ───────┤                                                                                  ├─▶ loss
           └─ augment ─▶ x' ─▶ encoder f'─▶ y' ─▶ expander h'                            ─▶ Z' ─┘
Train xong: vứt expander, giữ encoder, dùng y làm feature (giống projection head của SimCLR).
```

Với một batch `n` ảnh, `Z` là ma trận `n × d`:

$$\mathcal{L} = \lambda\, s(Z, Z') + \mu\,[v(Z) + v(Z')] + \nu\,[c(Z) + c(Z')]$$

| Số hạng | Công thức | Chặn kiểu sụp nào |
|---|---|---|
| **Invariance** `s` | $\frac{1}{n}\sum_i \lVert z_i - z'_i\rVert^2$ | Không chặn gì, đây là lực **kéo** 2 bản lại gần. Đứng một mình thì sụp ngay |
| **Variance** `v` | $\frac{1}{d}\sum_j \max\big(0,\ \gamma - \sqrt{\mathrm{Var}(z^{j}) + \epsilon}\big)$ | **Collapse toàn phần**: mỗi chiều phải có độ lệch chuẩn ≥ γ trên batch, nên không thể mọi ảnh ra cùng 1 điểm |
| **Covariance** `c` | $\frac{1}{d}\sum_{i \ne j} [C(Z)]_{ij}^2$ | **Collapse theo chiều**: các chiều phải không tương quan, nên không thể 8192 chiều chỉ là bản sao của vài chiều |

Mặc định: `λ = μ = 25`, `ν = 1`, `γ = 1`, `ε = 1e-4`. Variance và covariance tính **riêng cho từng nhánh**.

**Vì sao phạt độ lệch chuẩn chứ không phạt phương sai:** khi các điểm dồn sát nhau, gradient của phương sai tiến về 0, nên mạng không còn lực để tán ra đúng lúc cần nhất. Độ lệch chuẩn (căn bậc hai) giữ gradient lớn quanh 0. `ε` để tránh chia cho 0 khi lấy căn.

**Hinge `max(0, γ − std)`:** chỉ phạt khi std **nhỏ hơn** γ. Đủ tán rồi thì thôi, không ép tán mãi. Đây là chỗ khác với uniformity của contrastive (đẩy mọi điểm ra đều khắp mặt cầu).

## 🧩 Trực giác

Lớp học 30 học sinh, mỗi em mô tả bức ảnh bằng một phiếu 8192 ô.
- **Invariance:** cùng một bức ảnh chụp 2 góc thì phiếu phải gần giống nhau.
- **Variance:** với **mỗi ô**, câu trả lời của cả lớp phải khác nhau đủ nhiều. Nếu ô nào ai cũng điền giống hệt thì ô đó vô dụng.
- **Covariance:** hai ô khác nhau không được trả lời theo cùng một kiểu. Nếu ô 5 luôn bằng ô 17 thì một trong hai là thừa.

## ⚖️ So với Barlow Twins ([[barlow-twins]]) và SimCLR

| | **SimCLR** | **Barlow Twins** | **VICReg** |
|---|---|---|---|
| Chống collapse bằng | Negative trong batch | Ma trận tương quan **chéo giữa 2 nhánh** → ép về ma trận đơn vị | 3 số hạng tách bạch, tính **trong từng nhánh** |
| Cần batch lớn | **Có** (4096) | Không nhiều | Không nhiều |
| Cần chuẩn hoá feature | Có (cosine) | Có (chuẩn hoá theo batch) | **Không bắt buộc** |
| 2 nhánh phải chung trọng số | Có | Có | **Không** ⇒ dùng được cho **2 loại dữ liệu khác nhau** (ảnh ↔ âm thanh, ảnh ↔ chữ) |
| Linear eval ImageNet, ResNet-50 | ~69% (bản 1×) | ~73% | ~73% |

Barlow Twins và VICReg gần như là anh em. VICReg tách vai trò ra từng số hạng nên dễ chỉnh và dễ hiểu hơn.

## ⚙️ Code (PyTorch)

```python
import torch
import torch.nn.functional as F

def off_diagonal(m):
    return m - torch.diag(torch.diag(m))

def vicreg_loss(z1, z2, lam=25.0, mu=25.0, nu=1.0, gamma=1.0, eps=1e-4):
    n, d = z1.shape

    # Invariance: kéo 2 bản lại gần
    inv = F.mse_loss(z1, z2)

    # Variance: mỗi chiều phải có std >= gamma trên batch
    std1 = torch.sqrt(z1.var(dim=0) + eps)
    std2 = torch.sqrt(z2.var(dim=0) + eps)
    var = F.relu(gamma - std1).mean() / 2 + F.relu(gamma - std2).mean() / 2

    # Covariance: các chiều không tương quan
    z1c, z2c = z1 - z1.mean(dim=0), z2 - z2.mean(dim=0)
    cov1 = (z1c.T @ z1c) / (n - 1)
    cov2 = (z2c.T @ z2c) / (n - 1)
    cov = off_diagonal(cov1).pow(2).sum() / d + off_diagonal(cov2).pow(2).sum() / d

    return lam * inv + mu * var + nu * cov
```

Bản chính thức chia variance cho 2 như trên; hệ số mặc định được chỉnh theo cách chia này.

## 🏭 Góc thực chiến

- **Số hạng variance chính là đồng hồ đo collapse.** Kể cả khi không train bằng VICReg, cứ log **std trung bình của từng chiều feature** trên mỗi batch. Tụt về gần 0 là đang sụp. Log thêm **hạng hiệu dụng** của ma trận hiệp phương sai để bắt collapse theo chiều.
- **Deep one-class:** bài Deep SVDD chỉ có lực kéo về tâm nên dễ sụp ([[mlops/on-tap-imbalance-anomaly]]). Một hướng thử là pretrain encoder bằng VICReg trên dữ liệu bình thường, rồi chấm điểm bất thường bằng kNN trên feature. Variance giữ cho feature không sụp, còn hinge không ép tán quá đều như contrastive.
- **Chỉnh hệ số:** thấy feature sụp thì tăng `μ`. Thấy 2 bản augment ra feature quá khác nhau thì tăng `λ`. Giữ `λ = μ` là điểm bắt đầu an toàn.
- **Expander rộng** (8192) giúp đáng kể. Expander hẹp thì covariance ít chỗ để làm việc.
- **Augmentation vẫn quyết định** như SimCLR: cắt ngẫu nhiên + đổi màu ([[data-augmentation]]).

## ⚠️ Lỗi thường gặp

- **Batch quá nhỏ.** Variance và covariance là **thống kê trên batch**. Batch 8 thì ước lượng std và hiệp phương sai rất nhiễu. Không cần 4096 như SimCLR, nhưng vài trăm là hợp lý.
- **Quên `ε`** khi lấy căn của phương sai. Chiều nào phương sai bằng 0 thì gradient thành NaN.
- **Lấy `Z` sau expander làm feature cho bài sau.** Phải lấy `y` trước expander, như SimCLR vứt projection head.
- **Nghĩ covariance = 0 là đủ.** Covariance chỉ ép **không tương quan tuyến tính**. Các chiều vẫn có thể phụ thuộc phi tuyến.

---

## 🔗 Liên kết
- **Tiền đề:** [[barlow-twins]] · [[infonce-ntxent]] · [[contrastive-loss]] (alignment, uniformity, collapse)
- **Liên quan:** [[data-augmentation]] · [[vit]] (pretrain tự giám sát cho ViT)
- **Liên môn:** [[mlops/on-tap-imbalance-anomaly]] (collapse trong deep one-class) · [[ml/foundation-model]]

## 📚 Nguồn
- Bardes, Ponce & LeCun 2022, *VICReg: Variance-Invariance-Covariance Regularization for Self-Supervised Learning* (ICLR)
- Zbontar et al. 2021, *Barlow Twins: Self-Supervised Learning via Redundancy Reduction* (ICML)
- Jing et al. 2022, *Understanding Dimensional Collapse in Contrastive Self-supervised Learning* (ICLR)
- Chen et al. 2020, *SimCLR* (ICML) — số liệu linear eval để so sánh
