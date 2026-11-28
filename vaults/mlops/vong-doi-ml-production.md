---
slug: vong-doi-ml-production
title: Vòng đời ML production (5 pha)
vault: mlops
type: concept
branch: B
order: 1
status: learning
tags: [mlops, lifecycle]
prev: [feedback-loop]
next: [dinh-nghia-bai-toan-ml]
related: [ml-model-vs-ml-system, cac-thanh-phan-he-thong-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Vòng đời ML production (5 pha)

> Tóm tắt 1 câu: Problem Definition → Data Engineering → Model Development → Deployment & Serving → Monitoring & Maintenance, rồi **quay lại đầu**. Đây là một **vòng tròn chứ không phải đường thẳng**, và **70–80% công sức nằm sau lần deploy đầu tiên**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #1 ← cần [[feedback-loop]] · → kế tiếp [[dinh-nghia-bai-toan-ml]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #lifecycle

---

## 💡 Ý chính

```
 ┌──────────────────── Continuous Feedback & Iteration ◄───────────────────┐
 ▼                                                                         │
 1. Problem    →  2. Data       →  3. Model       →  4. Deployment  →  5. Monitoring
    Definition      Engineering      Development       & Serving         & Maintenance
```

| Pha | Câu hỏi chính | Note |
|---|---|---|
| 1 | Có đáng làm không? Thắng thì đo bằng gì? | [[dinh-nghia-bai-toan-ml]] |
| 2–3 | Dữ liệu sạch chưa, có version chưa? Thử nghiệm có ghi lại không? | [[data-engineering-va-model-development]] |
| 4–5 | Đưa ra thế nào, rollback được không? Khi nào biết model đã hỏng? | [[deployment-va-monitoring]] |

**Hai câu "đóng đinh" của slide 14:**
1. ML development is **iterative and cyclical, not linear**.
2. **70–80% effort goes into maintenance** after initial deployment.

## 🧩 Trực giác / Ví dụ

- Phần mềm thường: viết xong, test xong, ship, rồi chủ yếu sửa bug. ML: ship xong là **bắt đầu** mất dần chính xác, vì thế giới đổi ([[data-drift-model-decay]]) nên phải đi lại vòng.
- [[netflix-prize]] là ví dụ **pha 1 đổi giữa chừng**: bài toán chuyển từ "đoán rating DVD" sang "giữ chân người xem streaming", nên kết quả pha 3 thành vô dụng.

## ⚙️ Khi nào dùng / Ứng dụng

- Lập kế hoạch project: đừng dành 90% thời gian cho pha 3. Phân bổ lại cho pha 1 (đúng bài) và pha 4–5 (chạy được, đo được).
- Mỗi pha nên có **output được version hoá** để vòng sau quay lại được.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 Slide 8 nói "70–80% effort vào **data preparation & infrastructure**", slide 14 lại nói "70–80% effort vào **maintenance sau deploy**". Hai câu dùng cùng con số cho hai thứ khác nhau. Cả hai đều là ước lượng ngành, không đo cùng một thứ, nên đừng cộng hay so chúng.
- Vẽ vòng đời thành thác nước (waterfall). Mũi tên quay lại mới là thứ quan trọng nhất.

---

## 🔗 Liên kết
- **Tiền đề:** [[ml-model-vs-ml-system]] · [[feedback-loop]]
- **Dẫn tới:** [[dinh-nghia-bai-toan-ml]]
- **Liên quan:** [[cac-thanh-phan-he-thong-ml]]
- **Liên môn:** [[dl/quy-trinh-9-buoc]] (vòng đời **pha 2–3** phóng to, chỉ ở mức model) · [[ml/xac-dinh-van-de]] (pha 1)

## 📚 Nguồn
- L1 slide 13, 14
