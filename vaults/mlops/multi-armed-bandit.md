---
slug: multi-armed-bandit
title: Multi-armed bandit — chọn artwork cá nhân hoá
vault: mlops
type: concept
branch: C
order: 3
status: learning
tags: [mlops, case-study, netflix, bandit, ab-test]
prev: [kien-truc-netflix]
next: [knight-capital]
related: [feedback-loop, deployment-va-monitoring]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Multi-armed bandit — chọn artwork cá nhân hoá

> Tóm tắt 1 câu: bandit là cách **vừa thử vừa khai thác**. Phần lớn lượt hiển thị dành cho lựa chọn đang tốt nhất (exploit), một phần nhỏ dành để thử các lựa chọn khác (explore). Nó giống một A/B test **tự dồn lưu lượng** về phương án thắng ngay trong lúc chạy.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh C · #3 ← cần [[kien-truc-netflix]] · → kế tiếp [[knight-capital]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #case-study #netflix #bandit #ab-test

---

## 💡 Ý chính

- **Bài toán:** có K "cần gạt" (K ảnh thumbnail cho cùng một phim). Mỗi cần cho phần thưởng ngẫu nhiên (click hay play) với xác suất chưa biết. Cần tối đa hoá tổng thưởng.
- **Explore vs exploit:** chỉ exploit thì kẹt ở lựa chọn chưa chắc đã tốt nhất. Chỉ explore thì phí lượt.
- **Contextual bandit:** chọn cần theo **ngữ cảnh** (user thích hài hay lãng mạn, thiết bị gì, giờ nào). Netflix dùng loại này cho artwork.

**Ba chiến lược cơ bản** (bổ sung, không có trong slide):

| Chiến lược | Ý tưởng |
|---|---|
| ε-greedy | Xác suất $1-\varepsilon$ chọn cần tốt nhất, $\varepsilon$ chọn ngẫu nhiên |
| UCB | Chọn cần có $\hat\mu_k + c\sqrt{\ln t / n_k}$ lớn nhất, ưu tiên cần ít được thử |
| Thompson sampling | Lấy mẫu từ phân phối hậu nghiệm Beta của mỗi cần rồi chọn cái lớn nhất |

| Ký hiệu | Ý nghĩa |
|---|---|
| $\hat\mu_k$ | Tỉ lệ thưởng trung bình đã quan sát ở cần $k$ |
| $n_k$ | Số lần đã kéo cần $k$ |
| $t$ | Tổng số lượt đã chơi |

## 🧩 Trực giác / Ví dụ

- Phim *Good Will Hunting*: user hay xem phim tình cảm thấy ảnh cặp đôi, user hay xem hài thấy ảnh Robin Williams. Cùng một phim, ảnh khác nhau tuỳ người.
- Slide 23: artwork cá nhân hoá bằng bandit cho thấy **engagement tăng 200%**.

## ⚙️ Khi nào dùng / Ứng dụng

- Khi có **nhiều phương án**, phản hồi **nhanh** (click), và cái giá của việc cho user thấy phương án kém trong thời gian dài là đáng kể.
- Bandit cũng là thuốc giải [[feedback-loop]], vì phần explore tạo dữ liệu cho những lựa chọn mà model đang không chọn.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 Con số "+200% engagement" lấy từ Scale Exchange (nguồn thứ cấp), không rõ so với baseline nào. Bài Netflix Tech Blog gốc (*Artwork Personalization at Netflix*, 2017) không nêu con số đó.
- Bandit **không thay** A/B test khi cần **kết luận thống kê** (phương án nào tốt hơn bao nhiêu, khoảng tin cậy). Bandit tối ưu phần thưởng, A/B test tối ưu việc hiểu.

---

## 🔗 Liên kết
- **Tiền đề:** [[kien-truc-netflix]]
- **Dẫn tới:** [[knight-capital]]
- **Liên quan:** [[feedback-loop]] · [[deployment-va-monitoring]] (A/B testing)
- **Liên môn:** [[ml/dinh-ly-bayes]] (Thompson sampling là cập nhật hậu nghiệm) · [[ml/khoang-tin-cay]] (UCB là cận trên tin cậy) · [[ml/kiem-dinh-gia-thuyet]]

## 📚 Nguồn
- L1 slide 23
- Netflix Tech Blog, *Artwork Personalization at Netflix* (2017), phần bổ sung
