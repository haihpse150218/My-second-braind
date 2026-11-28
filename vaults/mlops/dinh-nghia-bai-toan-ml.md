---
slug: dinh-nghia-bai-toan-ml
title: Pha 1 — Định nghĩa bài toán (5 câu hỏi)
vault: mlops
type: concept
branch: B
order: 2
status: learning
tags: [mlops, lifecycle, checklist]
prev: [vong-doi-ml-production]
next: [data-engineering-va-model-development]
related: [khi-nao-dung-ml, ml-decision-framework]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Pha 1 — Định nghĩa bài toán (5 câu hỏi)

> Tóm tắt 1 câu: trước khi động vào dữ liệu, trả lời đủ 5 câu: **Business Goal · Success Metrics · Constraints · Baseline · ML Necessity**. Thiếu câu nào là sau này trả giá ở pha đó.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #2 ← cần [[vong-doi-ml-production]] · → kế tiếp [[data-engineering-va-model-development]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #lifecycle #checklist

---

## 💡 Ý chính — checklist (slide 15)

- [ ] **Business Goal**: tạo ra giá trị kinh doanh gì? (tăng doanh thu, giảm churn, giảm chi phí vận hành…)
- [ ] **Success Metrics**: đo thành công bằng gì? Cần **2 tầng**:
  - metric kinh doanh, đo online (retention, CTR, số tiền gian lận chặn được)
  - metric model, đo offline (AUC, RMSE…), và phải giải thích được vì sao nó **dẫn tới** metric kinh doanh
- [ ] **Constraints**: latency, chi phí, **privacy**, **fairness**
- [ ] **Baseline**: giải pháp hiện tại là gì? (rule, heuristic, con người) ML phải thắng **cái này**, không phải thắng random
- [ ] **ML Necessity**: có thật sự cần ML, hay giải pháp đơn giản hơn là đủ? → [[ml-decision-framework]]

## 🧩 Trực giác / Ví dụ

| Câu | Ví dụ: phát hiện gian lận thẻ |
|---|---|
| Goal | Giảm tổn thất gian lận mà không chặn nhầm khách thật |
| Metric | $ gian lận chặn được / tháng; offline: recall @ precision ≥ 0,9 |
| Constraint | Quyết định trong **< 50 ms** lúc quẹt thẻ; giải thích được cho khách bị chặn |
| Baseline | 30 rule thủ công, đang bắt được 60% |
| Necessity | Kẻ gian đổi chiêu liên tục, rule không theo kịp, nên ML hợp lý |

## ⚙️ Khi nào dùng / Ứng dụng

- Viết đầu tiên trong proposal của project cuối kỳ (chiếm 40% điểm).
- Bài đọc L1: Kästner ch. 5–7 (Requirements Engineering, Setting Goals), Hulten ch. 3–4.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Chỉ ghi metric model ("đạt 95% accuracy") mà không có metric kinh doanh. Xem [[netflix-prize]]: tối ưu RMSE rất đẹp nhưng không ai cần.
- Không có baseline thì không biết model có đáng tiền không. Baseline **rule đơn giản** thường mạnh bất ngờ.
- Quên ràng buộc latency tới tận lúc deploy. [[netflix-prize]] với 800 model ensemble là quá chậm cho real-time.

---

## 🔗 Liên kết
- **Tiền đề:** [[vong-doi-ml-production]]
- **Dẫn tới:** [[data-engineering-va-model-development]] · [[khi-nao-dung-ml]]
- **Liên môn:** [[ml/xac-dinh-van-de]] (bản ML: "giải đúng bài sai còn tệ hơn không làm") · [[ml/danh-gia-mo-hinh]] (chọn metric offline) · [[ml/class-imbalance]] (gian lận là bài lệch lớp)

## 📚 Nguồn
- L1 slide 15 (SmartArt; slide gõ sai "soulution")
