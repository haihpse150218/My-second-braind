---
slug: explainable-ai
title: Explainable AI (XAI) — hai hướng giải thích
vault: ml
type: concept
branch: E
order: 13
status: learning
tags: [ml, xai, interpretability, post-hoc, intrinsic]
prev: [danh-gia-mo-hinh]
next: [grad-cam, shap, mo-hinh-tu-giai-thich]
related: [decision-tree, linear-regression, dl/filter-va-feature-map]
sources: ["ghi chú tự học"]
created: 2026-12-05
---

# Explainable AI (XAI) — hai hướng giải thích

> Tóm tắt 1 câu: XAI trả lời câu hỏi **"vì sao model ra dự đoán này?"** — có hai cách: **giải thích sau** model đã train (post-hoc) hoặc **chọn model vốn đã tự giải thích được** (intrinsic).

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #13 ← cần [[danh-gia-mo-hinh]] · → kế tiếp [[grad-cam]] · [[shap]] · [[mo-hinh-tu-giai-thich]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #xai #interpretability

---

## 💡 Ý chính
- Model càng mạnh (deep net, boosting) càng thành **black-box**: đúng nhưng không biết vì sao đúng. Y tế, tài chính, pháp lý cần biết lý do.
- Hai hướng:
  - **Hướng 1 — Post-hoc (giải thích từ bên ngoài, "FE"):** model đã train xong, giữ nguyên, rồi dùng công cụ soi nó. Ví dụ [[grad-cam]], [[shap]], LIME.
  - **Hướng 2 — Intrinsic (tự giải thích từ bên trong, "BE"):** thiết kế model sao cho cấu trúc của nó **chính là** lời giải thích. Xem [[mo-hinh-tu-giai-thich]].

## 🧩 Trực giác / Ví dụ
- Post-hoc = **thẩm vấn nghi phạm**: không biết trong đầu nó nghĩ gì, nên hỏi nhiều tình huống rồi suy ra.
- Intrinsic = **nghi phạm tự khai** từng bước: không cần thẩm vấn, vì lý do nằm sẵn trong cách nó ra quyết định.

## 🔢 So sánh

| | Post-hoc (FE) | Intrinsic (BE) |
|---|---|---|
| Đụng vào model? | Không | Có — chọn/thiết kế model ngay từ đầu |
| Áp cho model nào | Gần như mọi model | Chỉ model thuộc loại đó |
| Độ chính xác | Giữ nguyên model mạnh | Có thể thấp hơn black-box |
| Độ tin cậy lời giải thích | Xấp xỉ, có thể sai lệch | Trung thực — là chính model |
| Ví dụ | Grad-CAM, SHAP, LIME | Decision tree nông, linear model, concept bottleneck |

## ⚙️ Khi nào dùng
- Đã có model black-box tốt, cần giải thích/debug → post-hoc.
- Quyết định rủi ro cao, luật yêu cầu giải thích → ưu tiên intrinsic.

## ⚠️ Điều dễ nhầm
- Post-hoc cho ra **lời giải thích về model**, chưa chắc là **sự thật về dữ liệu** (tương quan ≠ nhân quả).
- Giải thích "nghe hợp lý" chưa chắc đúng — cần kiểm bằng thử nghiệm (xoá feature, che vùng ảnh).
- Tên "FE/BE" là cách gọi riêng của mình, không phải thuật ngữ chuẩn; thuật ngữ chuẩn là **post-hoc** vs **intrinsic/ante-hoc**.

## 🔗 Liên kết
- **Dẫn tới:** [[grad-cam]], [[shap]], [[mo-hinh-tu-giai-thich]]
- **Liên quan:** [[decision-tree]] (white-box), [[linear-regression]]

## ❓ Câu hỏi mở
- "FM enable" trong ghi chú gốc là gì? Foundation Model giải thích bằng ngôn ngữ, hay ý khác? (chưa xác minh)

## 📚 Nguồn
- Ghi chú tự học 2026-12-05
