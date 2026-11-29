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

## 🎓 Học xong MLOps thì làm được vai nào?

Hỏi trên lớp (2026-11-29): học xong môn này thì làm được cả 3 vai hay có vai riêng? Trả lời: **vai riêng là ML Engineer / MLOps Engineer**, không phải cả 3.

```
   Data Engineer            Data Scientist            ML Engineer
 ┌──────────────┐        ┌──────────────┐        ┌──────────────────┐
 │ pipeline dữ  │        │ phân tích,   │        │ đưa model lên    │
 │ liệu, kho dữ │        │ chọn model,  │        │ production,      │
 │ liệu, ETL    │        │ thử nghiệm   │        │ monitor, retrain │
 └──────┬───────┘        └──────┬───────┘        └────────┬─────────┘
        └──── MLOps chạm vào ───┴──── MLOps chạm vào ────┘ ← MLOps là phần lõi
```

| Vai | Môn MLOps dạy được bao nhiêu | Muốn làm được vai đó thì cần học thêm |
|---|---|---|
| **ML / MLOps Engineer** | **Phần lõi**: vòng đời model, pipeline train, đóng gói, deploy, monitoring, drift, retrain, CI/CD cho ML | Kinh nghiệm thực tế với Docker, cloud, Kubernetes |
| **Data Engineer** | **Phần giao nhau**: data pipeline, kiểm tra dữ liệu, version dữ liệu | SQL nâng cao, data warehouse, Spark, streaming, thiết kế mô hình dữ liệu |
| **Data Scientist** | **Phần giao nhau**: theo dõi thử nghiệm, tìm hyperparameter ([[on-tap-hyperparameter]]), đánh giá model | Thống kê, phân tích kinh doanh, A/B test, kiến thức sâu về model (vault `ml`, `dl`) |

- MLOps **không phải vai thứ 4 đứng một mình**. Nó là **chất keo** nối 3 vai, giúp model đi từ notebook của DS, qua dữ liệu của DE, lên production và chạy bền.
- Người học MLOps theo kiểu **T-shaped**: hiểu **rộng** để nói chuyện được với cả 3 vai, nhưng giỏi **sâu** ở phần MLE.
- **Bản thân mình:** đã có nền ML + DL (vai DS), cộng thêm MLOps (vai MLE), tức là 2/3 vai ở mức khá. Muốn đủ cả 3 thì phần còn thiếu là **Data Engineering** (SQL, warehouse, Spark).
- Một người ôm cả 3 vai thì môn này giúp **sống sót** ([[mlops-mot-nguoi]]), chứ không biến mình thành 3 người.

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
