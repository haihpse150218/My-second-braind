---
slug: infonce-ntxent
title: "InfoNCE / NT-Xent (SimCLR, MoCo, CLIP)"
vault: dl
type: concept
branch: D
order: 9
status: done
tags: [dl, metric-learning, self-supervised, simclr]
prev: [n-pair-loss]
next: [center-loss]
related: [contrastive-loss, data-augmentation, barlow-twins, vicreg, vit]
sources: ["Chen et al. 2020 — SimCLR", "He et al. 2020 — MoCo", "Grill et al. 2020 — BYOL"]
created: 2026-08-02
updated: 2026-12-17
---

# InfoNCE / NT-Xent (SimCLR, MoCo, CLIP)

> Tóm tắt 1 câu: Positive = **bản augment khác của chính ảnh đó** ⇒ **không cần nhãn** — nền của self-supervised và CLIP.

**Ngày tạo:** 2026-08-02
**Trạng thái:** ✅ Đã nắm
**📖 Lộ trình:** Nhánh D · #9 ← cần [[n-pair-loss]] · → kế tiếp [[center-loss]]
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #metric-learning #self-supervised

---

## 🔢 Công thức

```
                exp( sim(zᵢ, zⱼ) / τ )
L = − log ──────────────────────────────────
           Σ  exp( sim(zᵢ, z_k) / τ )
          k≠i

  sim = COSINE similarity
  τ   = TEMPERATURE (~0.07 – 0.5)  ← siêu tham số quan trọng nhất
  zⱼ  = bản augment KHÁC của CHÍNH ẢNH i  ← chỗ "không cần nhãn"
```

## ⭐ Positive lấy từ đâu khi không có nhãn

**Augment cùng một ảnh 2 lần** → 2 bản đó là **positive của nhau**. Mọi ảnh khác trong batch = **negative**.

📌 Đây là lý do [[data-augmentation]] trở thành **thành phần cốt lõi**, không còn là phụ trợ.

## 🔑 Vai trò của `τ` (nhiệt độ)

```
τ NHỎ  (0.05) → phân phối NHỌN  → dồn sức vào negative KHÓ NHẤT → giống hard mining
τ LỚN  (0.5)  → phân phối PHẲNG → đối xử mọi negative gần như nhau
```

⇒ `τ` là **núm điều khiển độ khó** — thay cho việc đào mẫu thủ công ở [[hard-negative-mining]].

## ⚠️ Ưu / nhược

| ✅ Ưu | ❌ Nhược |
|---|---|
| **Không cần nhãn** — nền của CLIP, SimCLR, MoCo | **Rất đói batch size** (SimCLR dùng batch **4096**) |
| Không phải đào mẫu | MoCo sinh ra để vá điểm này bằng **memory queue** |

🔗 **Đây chính là loss huấn luyện CLIP** — và CLIP là backbone hay dùng nhất cho **multimodal** (ảnh ↔ text), rất liên quan tới [[image-captioning]].

## ⚙️ SimCLR từng bước (Chen et al. 2020)

```
           ┌── augment t  ──▶ x̃ᵢ ──▶ encoder f (ResNet) ──▶ hᵢ (2048) ──▶ head g (MLP) ──▶ zᵢ (128) ─┐
ảnh x ─────┤                                                                                         ├─▶ NT-Xent
           └── augment t' ──▶ x̃ⱼ ──▶ encoder f (chung)  ──▶ hⱼ        ──▶ head g        ──▶ zⱼ       ─┘

Batch N ảnh → 2N bản. Mỗi bản có 1 positive (bản còn lại của chính nó) và 2(N−1) negative.
Train xong: VỨT head g, giữ encoder f, lấy h làm feature cho bài sau.
```

**4 phát hiện chính của bài**

| Phát hiện | Ý |
|---|---|
| **Augmentation quyết định** | Cặp **cắt ngẫu nhiên + đổi màu** là quan trọng nhất. Bỏ đổi màu thì model **ăn gian**: nhận ra 2 bản cùng ảnh chỉ nhờ biểu đồ màu giống nhau, không cần hiểu nội dung |
| **Projection head rồi vứt đi** | Loss ép `z` bất biến với augmentation, nên `z` vứt bớt thông tin (màu, hướng). `h` **trước** head giữ nhiều hơn nên làm feature tốt hơn |
| **Batch lớn, train lâu** | Batch càng lớn càng nhiều negative. Bài gốc dùng batch 4096, vài trăm epoch, optimizer LARS |
| **Model to hưởng lợi nhiều hơn** | ResNet-50 bản rộng ×4 đạt 76,5% top-1 linear eval trên ImageNet, ngang ResNet-50 supervised |

**Ba cách gỡ bệnh "đói batch"**

| Cách | Model | Ý |
|---|---|---|
| Hàng đợi negative | **MoCo** | Giữ negative của các batch trước trong một queue, encoder phía key cập nhật chậm (momentum) cho nhất quán |
| Bỏ negative | **BYOL**, **SimSiam** | Thêm **predictor** + **stop-gradient** (BYOL thêm EMA teacher) để không sụp về 1 điểm |
| Bỏ negative, phạt thống kê | **Barlow Twins** ([[barlow-twins]]), **VICReg** ([[vicreg]]) | Ép các chiều feature không tương quan / giữ độ lệch chuẩn mỗi chiều ⇒ **chống collapse trực tiếp** |

Vì sao không có negative mà vẫn phải lo collapse: xem [[contrastive-loss]] (mục chống collapse).

---

## 🔗 Liên kết
- **Tiền đề:** [[n-pair-loss]]
- **Dẫn tới:** [[center-loss]]
- **Liên quan tới:** [[data-augmentation]] · [[negative-sampling]] · [[hard-negative-mining]] · [[contrastive-loss]] (dòng thời gian) · [[vit]]
- **Liên môn:** [[ml/foundation-model]] · [[mlops/on-tap-imbalance-anomaly]]

## 📚 Nguồn
- Chen, Kornblith, Norouzi & Hinton 2020, *A Simple Framework for Contrastive Learning of Visual Representations* (ICML) — SimCLR
- He et al. 2020, *Momentum Contrast for Unsupervised Visual Representation Learning* (CVPR) — MoCo
- Grill et al. 2020, *BYOL* (NeurIPS) · Chen & He 2021, *SimSiam* (CVPR)
