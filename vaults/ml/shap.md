---
slug: shap
title: SHAP (SHapley Additive exPlanations)
vault: ml
type: concept
branch: E
order: 15
status: learning
tags: [ml, xai, post-hoc, shapley, tabular]
prev: [explainable-ai]
next: [mo-hinh-tu-giai-thich]
related: [grad-cam, xgboost, feature-selection]
sources: ["Lundberg & Lee 2017, SHAP"]
created: 2026-12-05
---

# SHAP (SHapley Additive exPlanations)

> Tóm tắt 1 câu: Chia "công" của dự đoán cho từng feature một cách **công bằng** theo giá trị Shapley của lý thuyết trò chơi: mỗi feature đóng góp bao nhiêu so với dự đoán trung bình.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #15 ← cần [[explainable-ai]] · → kế tiếp [[mo-hinh-tu-giai-thich]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]] · [[explainable-ai]]
**Tags:** #ml #xai #post-hoc #shapley

---

## 💡 Ý chính
- Coi các feature là **cầu thủ** trong một đội, dự đoán là **tiền thưởng**. Câu hỏi: chia thưởng thế nào cho công bằng?
- Cách chia: với mọi thứ tự feature "vào đội", đo mức dự đoán tăng thêm khi feature đó vào, rồi **lấy trung bình**.
- Kết quả: mỗi feature có một **SHAP value** (+ đẩy dự đoán lên, − kéo xuống).

## 🧩 Trực giác / Ví dụ
- Dự đoán giá nhà 500k, trung bình toàn bộ 300k. Chênh +200k được chia: diện tích +150k, vị trí +80k, tuổi nhà −30k. Tổng = +200k.

## 🔢 Công thức

$$\phi_i=\sum_{S\subseteq F\setminus\{i\}}\frac{|S|!\,(|F|-|S|-1)!}{|F|!}\Big[f(S\cup\{i\})-f(S)\Big]$$

$$f(x)=\phi_0+\sum_i \phi_i$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $F$ | tập mọi feature |
| $S$ | tập con feature không chứa $i$ |
| $f(S)$ | dự đoán khi chỉ biết các feature trong $S$ |
| $\phi_0$ | dự đoán trung bình (baseline) |
| $\phi_i$ | đóng góp của feature $i$ |

## ⚙️ Khi nào dùng
- Giải thích **một** dự đoán (local) hoặc tầm quan trọng **tổng** (global, trung bình $|\phi_i|$).
- Tabular + cây (TreeSHAP nhanh, đúng) như [[xgboost]], [[random-forest]].

## ⚠️ Điều dễ nhầm
- Tính đúng tốn $2^{|F|}$ → thực tế dùng xấp xỉ (KernelSHAP, TreeSHAP).
- Feature tương quan mạnh làm việc chia công bị méo.
- SHAP giải thích **model**, không chứng minh quan hệ nhân quả.

## 🔗 Liên kết
- **Tiền đề:** [[explainable-ai]]
- **Liên quan:** [[grad-cam]], [[feature-selection]], [[xgboost]]

## ❓ Câu hỏi mở
- So với LIME: ổn định hơn ở chỗ nào, tốn hơn ở chỗ nào?

## 📚 Nguồn
- Lundberg & Lee, *A Unified Approach to Interpreting Model Predictions*, NeurIPS 2017
