---
slug: data-drift-model-decay
title: Data drift & model decay
vault: mlops
type: concept
branch: B
order: 5
status: learning
tags: [mlops, monitoring, drift]
prev: [deployment-va-monitoring]
next: [netflix-prize]
related: [feedback-loop, deployment-va-monitoring]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Data drift & model decay

> Tóm tắt 1 câu: model được train trên **ảnh chụp quá khứ** của thế giới. Thế giới đổi nên phân phối dữ liệu lệch đi (**drift**), và model **mục dần** (decay) dù code không đổi một dòng.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #5 ← cần [[deployment-va-monitoring]] · → kế tiếp [[netflix-prize]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #monitoring #drift

---

## 💡 Ý chính

Slide 17 chỉ nói *"Models degrade over time due to data drift"*. Phần tách loại dưới đây là bổ sung theo Huyen ch. 8:

| Loại | Cái gì đổi | Ví dụ |
|---|---|---|
| **Covariate shift** (data drift) | $P(X)$ đổi, $P(Y\mid X)$ giữ | App ra mắt ở tỉnh mới, độ tuổi user khác |
| **Label shift** | $P(Y)$ đổi | Mùa dịch, tỉ lệ ca dương tính tăng vọt |
| **Concept drift** | $P(Y\mid X)$ **đổi** | Cùng hành vi, nhưng kẻ gian đổi chiêu nên ý nghĩa đã khác |

| Ký hiệu | Ý nghĩa |
|---|---|
| $P(X)$ | Phân phối của input/feature |
| $P(Y)$ | Phân phối của nhãn |
| $P(Y\mid X)$ | Quan hệ input → nhãn, tức thứ model học |

## 🧩 Trực giác / Ví dụ

- Model dự báo nhu cầu train trước 2020 gặp COVID thì cả 3 loại drift xảy ra cùng lúc.
- Netflix: chuyển từ DVD sang streaming là **concept drift ở cấp bài toán**. "User thích phim này" không còn đo bằng rating mà đo bằng thời gian xem ([[netflix-prize]]).

## ⚙️ Khi nào dùng / Ứng dụng

- Phát hiện drift của input: so phân phối theo cửa sổ (PSI, KS test, KL divergence) giữa dữ liệu train và dữ liệu production gần đây.
- Concept drift **chỉ thấy khi có nhãn thật**, nên phải giữ một luồng nhãn, kể cả khi nó về muộn.
- Đặt **retraining trigger** dựa trên các chỉ số này ([[deployment-va-monitoring]]).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Nhầm drift với [[feedback-loop]]: drift là **thế giới** tự đổi, feedback loop là **model** làm dữ liệu đổi.
- Drift của input không có nghĩa là model chắc chắn hỏng. Nếu feature bị drift không quan trọng thì metric có thể vẫn ổn. Cần theo dõi cả hai.

---

## 🔗 Liên kết
- **Tiền đề:** [[deployment-va-monitoring]]
- **Dẫn tới:** [[netflix-prize]] (case study đầu tiên)
- **Liên quan:** [[feedback-loop]]
- **Liên môn:** [[ml/overfitting]] (mẫu ≠ tổng thể; drift là khi tổng thể **dịch đi** sau khi lấy mẫu) · [[ml/phan-phoi-xac-suat]] · [[ml/kiem-dinh-gia-thuyet]] (KS test)

## 📚 Nguồn
- L1 slide 17, 39 (takeaway 5)
- Chip Huyen, *Designing ML Systems*, ch. 8 (phân loại drift; bổ sung ngoài slide)
