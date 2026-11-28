---
slug: deployment-va-monitoring
title: Pha 4–5 — Deployment & Monitoring
vault: mlops
type: concept
branch: B
order: 4
status: learning
tags: [mlops, lifecycle, deployment, monitoring]
prev: [data-engineering-va-model-development]
next: [data-drift-model-decay]
related: [checklist-deploy-an-toan, knight-capital]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Pha 4–5 — Deployment & Monitoring

> Tóm tắt 1 câu: deploy là **đóng gói → container → CI/CD → A/B → có đường rollback**. Monitoring là **đo hiệu năng → phát hiện drift → theo dõi model mục → cảnh báo → kích hoạt retrain**. Monitoring là **bắt buộc, không phải tuỳ chọn**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #4 ← cần [[data-engineering-va-model-development]] · → kế tiếp [[data-drift-model-decay]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #lifecycle #deployment #monitoring

---

## 💡 Ý chính (slide 17)

| Deployment & Serving (pha 4) | Monitoring & Maintenance (pha 5) |
|---|---|
| Model packaging | Performance monitoring |
| **Containerization (Docker)** | **Data drift detection** |
| **CI/CD pipelines** | Model decay tracking |
| **A/B testing** setup | **Alerting systems** |
| **Rollback mechanisms** | **Retraining triggers** |

Monitoring cần **3 lớp**, theo slide 38:
1. **System metrics**: latency, throughput, lỗi 5xx, CPU/RAM
2. **Model performance**: accuracy thật (khi nhãn về muộn), phân phối điểm dự đoán
3. **Data drift**: phân phối input hôm nay so với lúc train

## 🧩 Trực giác / Ví dụ

- Rollback giống **nút Undo**. [[knight-capital]] không có nút này nên mất 45 phút và 440 triệu USD.
- A/B test: chia 5% user sang model mới, so **metric kinh doanh** với 95% còn lại, thắng thì mới tăng dần (canary).

## ⚙️ Khi nào dùng / Ứng dụng

- Retraining trigger có 2 kiểu: **theo lịch** (mỗi tuần) hoặc **theo sự kiện** (drift vượt ngưỡng hoặc metric tụt). Kiểu theo sự kiện tiết kiệm hơn nhưng cần monitoring tốt.
- Nhãn thật thường **về muộn** (khách trả nợ hay không thì 6 tháng sau mới biết). Trong lúc chờ, theo dõi **drift của input** như một chỉ báo sớm.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Cảnh báo bằng **email** là không phải cảnh báo. Knight Capital nhận 97 email lỗi mà không ai đọc. Phải dùng alert tự động, có người trực, có ngưỡng.
- Chỉ theo dõi system metrics (server vẫn xanh) trong khi model đã dự đoán sai hết. Hệ ML có thể **hỏng âm thầm** mà không văng exception nào.

---

## 🔗 Liên kết
- **Tiền đề:** [[data-engineering-va-model-development]]
- **Dẫn tới:** [[data-drift-model-decay]] · [[checklist-deploy-an-toan]]
- **Liên quan:** [[knight-capital]] · [[cac-thanh-phan-he-thong-ml]] (Serving, Monitoring)
- **Liên môn:** [[ml/kiem-dinh-gia-thuyet]] (A/B test là kiểm định giả thuyết) · [[ml/p-value]]

## 📚 Nguồn
- L1 slide 17, 38
