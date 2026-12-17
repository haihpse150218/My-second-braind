---
slug: mo-hinh-tu-giai-thich
title: Mô hình tự giải thích (intrinsic interpretability)
vault: ml
type: concept
branch: E
order: 16
status: learning
tags: [ml, xai, intrinsic, white-box]
prev: [explainable-ai]
related: [decision-tree, linear-regression, logistic-regression, shap]
sources: ["ghi chú tự học"]
created: 2026-12-05
---

# Mô hình tự giải thích (intrinsic interpretability)

> Tóm tắt 1 câu: Chọn hoặc thiết kế model sao cho **cấu trúc của nó chính là lời giải thích**, nên không cần công cụ soi từ ngoài.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #16 ← cần [[explainable-ai]] · [[shap]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]] · [[explainable-ai]]
**Tags:** #ml #xai #intrinsic #white-box

---

## 💡 Ý chính
- Giải thích **không thêm sau**, mà **có sẵn** trong model.
- Đổi lại thường mất một ít sức mạnh biểu diễn (trade-off giải thích ↔ độ chính xác).

## 🧩 Các dạng

| Dạng | Giải thích nằm ở đâu |
|---|---|
| [[linear-regression]] / [[logistic-regression]] | hệ số $w_i$: tăng feature 1 đơn vị thì kết quả đổi $w_i$ |
| [[decision-tree]] nông | đường if/else từ gốc tới lá |
| Rule list / GAM | luật rõ ràng, đóng góp từng feature tách riêng |
| Concept bottleneck | model dự đoán **khái niệm người hiểu** trước, rồi mới ra nhãn |
| Prototype network | "ảnh này giống mẫu điển hình nào" |

## ⚙️ Khi nào dùng
- Quyết định rủi ro cao (tín dụng, y tế), cần kiểm toán, dữ liệu tabular nhỏ.

## ⚠️ Điều dễ nhầm
- Cây sâu 50 tầng hay linear với 1000 feature vẫn **không** đọc nổi: "white-box" cũng cần đủ nhỏ.
- **Chưa xác minh:** ghi chú gốc nhắc "FM enable" cho hướng này. Mình chưa chắc nghĩa, có thể là foundation model tạo giải thích bằng ngôn ngữ. Sửa lại khi biết chính xác.

## 🔗 Liên kết
- **Tiền đề:** [[explainable-ai]]
- **Liên quan:** [[decision-tree]], [[shap]]

## ❓ Câu hỏi mở
- "FM enable" là gì?
- Ranh giới khi nào model đủ nhỏ để gọi là tự giải thích được?

## 📚 Nguồn
- Ghi chú tự học 2026-12-05
