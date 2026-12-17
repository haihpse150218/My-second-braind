---
slug: contrastive-loss
title: Contrastive Loss (2006)
vault: dl
type: concept
branch: D
order: 3
status: done
tags: [dl, metric-learning, loss, self-supervised, contrastive-learning]
prev: [face-verification-vs-recognition]
next: [triplet-loss]
created: 2026-08-02
updated: 2026-12-17
related: [ml/foundation-model, infonce-ntxent, barlow-twins, vicreg, vit, mlops/on-tap-imbalance-anomaly]
sources: ["Hadsell, Chopra & LeCun 2006", "Chen et al. 2020 — SimCLR", "Wang & Isola 2020 — Alignment & Uniformity"]
---

# Contrastive Loss (2006)

> Tóm tắt 1 câu: Đơn vị là **CẶP** — cùng lớp kéo về 0, khác lớp đẩy ra tới bán kính `m` rồi thôi.

**Ngày tạo:** 2026-08-02
**Trạng thái:** ✅ Đã nắm
**📖 Lộ trình:** Nhánh D · #3 ← cần [[face-verification-vs-recognition]] · → kế tiếp [[triplet-loss]]
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #metric-learning #loss

---

## 🔢 Công thức (Hadsell, Chopra & LeCun)

```
L = y · D²  +  (1 − y) · max(0, m − D)²

  y = 1  CÙNG lớp   → chỉ còn D²        → KÉO VỀ 0
  y = 0  KHÁC lớp   → max(0, m − D)²    → ĐẨY RA cho tới khi D ≥ m rồi THÔI
  D = ‖f(x₁) − f(x₂)‖ ,  m = margin
```

## 🧩 Hình học

```
   cùng lớp                        khác lớp
   ●──►◄──●                     ●◄──      ──►●
   kéo sát nhau                 đẩy ra tới bán kính m
   (không có đáy)               |←──── m ────→|
                                vượt m rồi thì KHÔNG đẩy nữa (loss = 0)
```

## ⚠️ Nhược điểm — chính là lý do triplet ra đời

| ✅ Ưu | ❌ Nhược |
|---|---|
| Đơn giản nhất, ít siêu tham số (chỉ `m`) | **Margin TUYỆT ĐỐI** — ép mọi cặp khác lớp cách đúng `m`, **không quan tâm ngữ cảnh** |
| | Cặp cùng lớp bị kéo về **0 tuyệt đối** → **mất biến thiên tự nhiên trong lớp** |
| | Không so sánh **tương đối** giữa positive và negative của cùng một anchor |

## 🕰️ Dòng thời gian: từ loss 2006 tới "contrastive learning"

Ý **kéo cặp giống lại, đẩy cặp khác ra** không mới. Cái đổi qua từng thời kỳ là **lấy positive ở đâu** và **lấy bao nhiêu negative**.

| Năm | Mốc | Đổi gì |
|---|---|---|
| 2006 | **Contrastive loss** (note này) | Cặp có **nhãn**, margin tuyệt đối. Dùng cho giảm chiều, mạng siamese |
| 2015 | [[triplet-loss]] (FaceNet) | So sánh **tương đối** anchor–positive–negative. Nhận diện khuôn mặt |
| 2016 | [[n-pair-loss]] | 1 positive, **N−1 negative** cùng lúc |
| 2018 | CPC → loss **InfoNCE** ([[infonce-ntxent]]) | Biến thành bài **chọn đúng positive trong N ứng viên** (softmax) |
| 2019–20 | **MoCo**, **SimCLR** | Positive = **2 bản augment của cùng 1 ảnh** ⇒ **không cần nhãn**. Lần đầu self-supervised tiến sát supervised trên ImageNet |
| 2020–22 | BYOL, SimSiam, [[barlow-twins]], [[vicreg]] | **Bỏ hẳn negative**, chống collapse bằng cách khác |
| 2021 | **CLIP** | Positive = cặp **ảnh ↔ câu mô tả**. Contrastive đa phương thức |
| 2021–23 | DINO / DINOv2, MAE | Self-distillation và **che patch rồi vẽ lại** dần chiếm ưu thế cho feature ảnh ([[vit]]) |

⇒ Tính đến nay contrastive là **kỹ thuật nền** (SimCLR ra năm 2020), không còn là kỹ thuật mới. Nơi còn dùng nhiều nhất là **CLIP** và các model ảnh ↔ chữ.

## 🧲 Vì sao lực "đẩy ra" quan trọng: chống collapse

Nếu chỉ có số hạng **kéo vào** (`y · D²`), nghiệm rẻ nhất là map **mọi input về cùng 1 điểm**: mọi `D = 0`, loss = 0, mà feature vô dụng. Đó là **representation collapse**. Số hạng **đẩy ra** của cặp khác lớp chính là thứ chặn đường tắt này.

Wang & Isola (2020) tách contrastive thành 2 lực:
- **Alignment:** cặp positive nằm gần nhau.
- **Uniformity:** mọi điểm trải **đều** trên mặt cầu, không dồn cục.

Bài one-class có đúng bệnh này: Deep SVDD chỉ kéo về tâm nên dễ sụp. Contrastive là một cách chữa, nhưng uniformity lại ngược với việc muốn dữ liệu bình thường **gom gọn**, xem [[mlops/on-tap-imbalance-anomaly]].

⚠️ **Contrastive ≠ contractive.** *Contractive* autoencoder phạt độ nhạy của feature theo input, tức là **ép co lại**, không phải loss đối sánh cặp ([[ml/foundation-model]]).

---

## 🔗 Liên kết
- **Xem thêm (mới):** [[ml/foundation-model]]
- **Tiền đề:** [[face-verification-vs-recognition]]
- **Dẫn tới:** [[triplet-loss]]
- **Liên quan tới:** [[negative-sampling]] · [[infonce-ntxent]] (SimCLR chi tiết) · [[vit]]
- **Liên môn:** [[mlops/on-tap-imbalance-anomaly]] (collapse trong deep one-class)

## 📚 Nguồn
- Hadsell, Chopra & LeCun 2006, *Dimensionality Reduction by Learning an Invariant Mapping* (CVPR)
- Schroff et al. 2015, *FaceNet* · van den Oord et al. 2018, *CPC* (InfoNCE)
- He et al. 2020, *MoCo* · Chen et al. 2020, *SimCLR* (ICML) · Radford et al. 2021, *CLIP*
- Wang & Isola 2020, *Understanding Contrastive Representation Learning through Alignment and Uniformity on the Hypersphere* (ICML)
