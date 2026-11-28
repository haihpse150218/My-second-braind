---
slug: cace-entanglement
title: CACE — Changing Anything Changes Everything
vault: mlops
type: concept
branch: A
order: 4
status: learning
tags: [mlops, technical-debt]
prev: [cac-thanh-phan-he-thong-ml]
next: [feedback-loop]
related: [hidden-technical-debt]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# CACE — Changing Anything Changes Everything

> Tóm tắt 1 câu: trong model ML **không có "module độc lập"**. Thêm, bớt hay đổi phân phối của **một** feature làm trọng số của **mọi** feature khác dịch chuyển, nên không thể sửa cục bộ như code thường.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh A · #4 ← cần [[cac-thanh-phan-he-thong-ml]] · → kế tiếp [[feedback-loop]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #technical-debt

---

## 💡 Ý chính

- Code thường có **đóng gói (encapsulation)**: sửa hàm A thì hàm B không đổi.
- Model ML học **trọng số cùng lúc** cho các feature. Các feature tương quan với nhau "chia nhau" tín hiệu, nên bỏ một feature thì các feature còn lại phải gánh phần của nó. Đổi **bất kỳ** thứ gì (feature, hyperparameter, cách lấy mẫu, ngưỡng) cũng làm hành vi tổng thể đổi theo.

## 🧩 Trực giác / Ví dụ

- Hồi quy tuyến tính với `x1` và `x2` tương quan 0,9: bỏ `x2` thì hệ số của `x1` nhảy vọt. Ai đó đang đọc hệ số `x1` để giải thích kết quả sẽ hiểu sai.
- Đổi scaler từ MinMax sang Standard: model kNN hay SVM phía sau hành xử khác hẳn dù "chỉ sửa một dòng".

## ⚙️ Khi nào dùng / Ứng dụng

- Mọi thay đổi, dù nhỏ, đều phải **retrain + đánh giá lại toàn bộ**, không được "vá nóng" một feature.
- Đây là lý do cần **version hoá cả data, code, config** cùng nhau ([[nguyen-tac-swe-cho-ml]]).
- Giảm thiểu bằng cách: tách model nhỏ theo bài, ensemble có ranh giới rõ, theo dõi **slice metric** thay vì một con số tổng.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Nghĩ "feature này importance thấp, bỏ đi chắc không sao". Importance thấp có thể là vì một feature khác đang gánh thay nó.

---

## 🔗 Liên kết
- **Tiền đề:** [[cac-thanh-phan-he-thong-ml]] · [[hidden-technical-debt]]
- **Dẫn tới:** [[feedback-loop]]
- **Liên môn:** [[ml/tuong-quan]] (feature tương quan là gốc của entanglement) · [[ml/feature-selection]] · [[ml/regularization]]

## 📚 Nguồn
- L1 slide 12
- Sculley et al. 2015, mục 2.1 *Entanglement*
