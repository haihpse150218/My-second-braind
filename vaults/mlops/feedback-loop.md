---
slug: feedback-loop
title: Feedback loop — model tự đầu độc dữ liệu của mình
vault: mlops
type: concept
branch: A
order: 5
status: learning
tags: [mlops, technical-debt, du-lieu]
prev: [cace-entanglement]
next: [vong-doi-ml-production]
related: [hidden-technical-debt, data-drift-model-decay, multi-armed-bandit]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Feedback loop — model tự đầu độc dữ liệu của mình

> Tóm tắt 1 câu: khi **dự đoán của model quyết định dữ liệu được thu về**, lần train sau model học lại chính thiên kiến của mình. Kết quả là vòng lặp tự củng cố, và nhìn offline thì không thấy.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh A · #5 ← cần [[cace-entanglement]] · → kế tiếp [[vong-doi-ml-production]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #technical-debt #du-lieu

---

## 💡 Ý chính

```
model dự đoán → hệ thống hành động (hiển thị, duyệt, từ chối)
      ↑                                   ↓
  train lại  ←  log chỉ có dữ liệu của những gì model ĐÃ chọn
```

- **Direct loop**: model chọn chính dữ liệu train tương lai của nó, ví dụ recommender chỉ log click trên các phim **nó đã gợi ý**.
- **Hidden loop**: hai hệ ảnh hưởng nhau qua thế giới thật, ví dụ model giá của hai công ty cùng phản ứng với nhau.

## 🧩 Trực giác / Ví dụ

- **Recommender:** gợi ý phim hành động nhiều thì user click phim hành động nhiều (vì chỉ thấy loại đó). Model kết luận "user thích hành động" và gợi ý càng nhiều hơn. Các thể loại khác **không bao giờ có cơ hội** sinh dữ liệu.
- **Duyệt tín dụng:** người bị từ chối không bao giờ có nhãn "trả được nợ hay không", nên model không bao giờ biết mình từ chối sai.
- **Policing dự báo:** cử thêm cảnh sát tới khu A thì ghi nhận thêm tội ở khu A, model càng dự báo khu A.

## ⚙️ Khi nào dùng / Ứng dụng

- Thuốc giải: **dành một phần lưu lượng để khám phá (exploration)**. Đây chính là [[multi-armed-bandit]] mà Netflix dùng cho artwork.
- Log thêm **xác suất model đã chọn** (propensity) để sau này hiệu chỉnh off-policy.
- A/B test có nhóm **holdout** không bị model can thiệp.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Feedback loop **không phải** data drift. Drift là thế giới tự đổi ([[data-drift-model-decay]]). Feedback loop là **chính model** làm thế giới (dữ liệu) đổi.
- Đánh giá offline trên log cũ không phát hiện được loop, vì log đó đã bị model cũ lọc rồi.

---

## 🔗 Liên kết
- **Tiền đề:** [[cace-entanglement]] · [[hidden-technical-debt]]
- **Dẫn tới:** [[vong-doi-ml-production]]
- **Liên quan:** [[multi-armed-bandit]] · [[data-drift-model-decay]]
- **Liên môn:** [[ml/he-goi-y-recommender]] (nơi feedback loop xảy ra nhiều nhất) · [[ml/lay-mau]] (dữ liệu bị model lọc là **mẫu thiên lệch**)

## 📚 Nguồn
- L1 slide 12 ("Model predictions affect future training data")
- Ví dụ tín dụng, policing: bổ sung, không có trong slide
