---
slug: grad-cam
title: Grad-CAM
vault: ml
type: concept
branch: E
order: 14
status: learning
tags: [ml, xai, post-hoc, cnn, thi-giac]
prev: [explainable-ai]
next: [shap]
related: [dl/filter-va-feature-map, dl/backpropagation]
sources: ["Selvaraju et al. 2017, Grad-CAM"]
created: 2026-12-05
---

# Grad-CAM

> Tóm tắt 1 câu: Tô **bản đồ nhiệt** lên ảnh để cho thấy CNN nhìn vào **vùng nào** khi quyết định một lớp, bằng cách lấy gradient của điểm lớp đó theo các feature map ở lớp conv cuối.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #14 ← cần [[explainable-ai]] · → kế tiếp [[shap]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]] · [[explainable-ai]]
**Tags:** #ml #xai #post-hoc #cnn

---

## 💡 Ý chính
- Lớp conv cuối giữ thông tin **không gian** + **ngữ nghĩa**. Mỗi feature map $A^k$ là một "máy dò" một kiểu pattern.
- Không phải máy dò nào cũng quan trọng cho lớp đang xét. Gradient cho biết **máy dò nào làm điểm lớp tăng nhiều**.
- Trộn các feature map theo độ quan trọng đó → ra vùng ảnh đáng chú ý.

## 🧩 Trực giác / Ví dụ
- Ảnh con mèo: heatmap sáng ở mặt và tai mèo → model nhìn đúng chỗ. Nếu sáng ở nền cỏ → model học **lối tắt** sai.

## 🔢 Công thức

$$\alpha_k^c = \frac{1}{Z}\sum_i\sum_j \frac{\partial y^c}{\partial A^k_{ij}}, \qquad L^c = \mathrm{ReLU}\Big(\sum_k \alpha_k^c A^k\Big)$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $y^c$ | điểm (logit) của lớp $c$ trước softmax |
| $A^k$ | feature map thứ $k$ của lớp conv cuối |
| $\alpha_k^c$ | trọng số quan trọng của map $k$ = gradient trung bình (global average pooling) |
| ReLU | chỉ giữ vùng **ủng hộ** lớp $c$, bỏ vùng phản đối |
| $L^c$ | heatmap, phóng to lên bằng cỡ ảnh gốc |

## ⚙️ Khi nào dùng
- Debug CNN phân loại ảnh, kiểm model có học đúng vùng không (ảnh y tế, kiểm định chất lượng).

## ⚠️ Điều dễ nhầm
- Độ phân giải **thô** (bằng cỡ feature map, vd 7×7) nên không chỉ ra pixel chính xác.
- Chỉ cho biết **ở đâu**, không nói **vì sao** vùng đó quan trọng.
- Cần model có conv; không áp thẳng cho tabular.

## 🔗 Liên kết
- **Tiền đề:** [[explainable-ai]], [[dl/filter-va-feature-map]], [[dl/backpropagation]]
- **Liên quan:** [[shap]] (cùng post-hoc, nhưng cho tabular)

## ❓ Câu hỏi mở
- Grad-CAM++ và Score-CAM khác gì, khi nào gradient bị bão hoà?

## 📚 Nguồn
- Selvaraju et al., *Grad-CAM*, ICCV 2017
