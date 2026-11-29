---
slug: vai-tro-ds-mle-de
title: 3 vai trò — Data Scientist · ML Engineer · Data Engineer
vault: mlops
type: concept
branch: D
order: 3
status: learning
tags: [mlops, team, vai-tro]
prev: [ml-decision-framework]
next: [nguyen-tac-swe-cho-ml]
related: [ml-model-vs-ml-system, mlops-mot-nguoi]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# 3 vai trò — Data Scientist · ML Engineer · Data Engineer

> Tóm tắt 1 câu: **DS** trả lời câu hỏi "model nào, vì sao", ra model và insight. **MLE** đưa model đó lên chạy production. **DE** lo cho dữ liệu chảy đúng và sạch. Hệ ML thành công cần **cả ba**, cộng thêm DevOps.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #3 ← cần [[ml-decision-framework]] · → kế tiếp [[nguyen-tac-swe-cho-ml]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #team #vai-tro

---

## 💡 Ý chính (slide 36–37)

| | Data Scientist | ML Engineer | Data Engineer |
|---|---|---|---|
| **Trọng tâm** | Phân tích & mô hình hoá | **Hệ thống production** | Hạ tầng dữ liệu |
| **Việc chính** | Phân tích, xây model, thiết kế thí nghiệm, thống kê, nói chuyện với stakeholder | Deploy model, hạ tầng MLOps, tự động hoá pipeline, tối ưu hiệu năng, monitoring | Data pipeline, feature store, chất lượng dữ liệu, ETL, quản lý hạ tầng |
| **Kỹ năng** | Thống kê, thuật toán ML | **Kỹ thuật phần mềm** | Big data, ETL |
| **Công cụ** | Jupyter, Pandas, Sklearn | **Docker, K8s, MLflow** | Spark, Airflow, SQL |
| **Đầu ra** | Model, insight | **Hệ thống đã deploy** | Data pipeline |
| **Làm cùng** | Business stakeholder | DevOps, Data Science | Data Science, Backend |

Map vào [[cac-thanh-phan-he-thong-ml]]: **DE** lo Data Pipeline và Feature Store · **DS** lo Training (thử nghiệm) · **MLE** lo Training Pipeline (tự động), Registry, Serving và Monitoring.

## 🧩 Trực giác / Ví dụ

- Làm phim: DE là đội hậu cần (đạo cụ, địa điểm), DS là đạo diễn kiêm biên kịch, MLE là đội kỹ thuật phát sóng để phim chiếu được ở 190 nước, mọi lúc.
- **Môn MLOps = huấn luyện vai trò MLE.** Các môn ML/DL trước đã dạy vai DS.

## ⚙️ Khi nào dùng / Ứng dụng

- Chia việc cho project nhóm (40% điểm): mỗi người nhận một cột, và **phải có người làm cột MLE**, nếu không sẽ lại ra một notebook.
- Định hướng nghề: với nền ML/DL sẵn có, MLE là con đường ngắn nhất (nối với [[ml/dinh-huong-hoc]]).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Ranh giới **mờ** ở công ty nhỏ: một người làm cả ba. Bảng này mô tả **vai trò**, không phải chức danh.
- 🚩 Slide thiếu vai **Analytics Engineer / ML Platform Engineer** (khá phổ biến từ 2023), và không nhắc **Product Manager**, người giữ câu "Business Goal" ở [[dinh-nghia-bai-toan-ml]].

---

## 🔗 Liên kết
- **Tiền đề:** [[ml-decision-framework]] · [[ml-model-vs-ml-system]]
- **Dẫn tới:** [[nguyen-tac-swe-cho-ml]]
- **Thực chiến:** [[mlops-mot-nguoi]] (khi một người phải ôm cả 3 vai)
- **Liên môn:** [[ml/dinh-huong-hoc]] (định hướng học data/MLOps)

## 📚 Nguồn
- L1 slide 35–37 (nguồn slide: Neptune.ai, Coursera, Indeed)
