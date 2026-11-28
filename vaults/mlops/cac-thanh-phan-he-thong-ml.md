---
slug: cac-thanh-phan-he-thong-ml
title: 6 thành phần của một ML-enabled system
vault: mlops
type: concept
branch: A
order: 3
status: learning
tags: [mlops, kien-truc, he-thong]
prev: [hidden-technical-debt]
next: [cace-entanglement]
related: [vong-doi-ml-production, nguyen-tac-swe-cho-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# 6 thành phần của một ML-enabled system

> Tóm tắt 1 câu: một hệ ML tối thiểu cần **6 khối**: Data Pipeline → Feature Store → Training Pipeline → Model Registry → Serving → Monitoring. Monitoring nối ngược về đầu để khép vòng.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh A · #3 ← cần [[hidden-technical-debt]] · → kế tiếp [[cace-entanglement]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #kien-truc #he-thong

---

## 💡 Ý chính

| # | Khối | Làm gì (slide 11) | Công cụ hay gặp* |
|---|---|---|---|
| 1 | **Data Pipeline** | Thu thập, xử lý, lưu trữ dữ liệu | Airflow, Spark, dbt |
| 2 | **Feature Store** | Quản lý và phục vụ feature, **cùng một định nghĩa cho cả train lẫn serve** | Feast, Tecton |
| 3 | **Training Pipeline** | Huấn luyện và validate model | MLflow, Kubeflow |
| 4 | **Model Registry** | **Version control cho model** | MLflow Registry |
| 5 | **Serving Infrastructure** | Deploy và trả prediction | FastAPI, BentoML, KServe, Docker/K8s |
| 6 | **Monitoring System** | Theo dõi hiệu năng và **drift** | Prometheus, Grafana, Evidently |

\* Cột công cụ là bổ sung, không có trong slide L1. Cột "Tools" ở slide 37 có nêu Docker, K8s, MLflow, Spark, Airflow.

## 🧩 Trực giác / Ví dụ

- Giống **nhà hàng**: data pipeline là nhập nguyên liệu, feature store là kho sơ chế sẵn, training là bếp thử món, registry là sổ công thức có ghi phiên bản, serving là ra món cho khách, monitoring là đọc phản hồi của khách để sửa công thức.
- Feature store giải quyết **training–serving skew**: lúc train tính "số đơn 7 ngày qua" bằng SQL, lúc serve tính lại bằng Python, hai bên lệch nhau một chút và model sai âm thầm.

## ⚙️ Khi nào dùng / Ứng dụng

- Thiết kế project cuối kỳ: vẽ đủ 6 khối, dù khối nào đó chỉ là một script đơn giản.
- Không phải hệ nào cũng cần feature store thật. Hệ nhỏ có thể dùng một module Python tính feature, import chung cho cả train lẫn serve.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Bỏ **Model Registry**: không biết model đang chạy production là bản nào, train từ data nào, nên không rollback được (xem [[checklist-deploy-an-toan]]).
- Bỏ **Monitoring**: model hỏng mà không ai biết. Đây chính là lỗi "97 email không ai đọc" của [[knight-capital]].

---

## 🔗 Liên kết
- **Tiền đề:** [[hidden-technical-debt]]
- **Dẫn tới:** [[cace-entanglement]]
- **Liên quan:** [[vong-doi-ml-production]] (6 khối là hạ tầng cho 5 pha) · [[nguyen-tac-swe-cho-ml]] · [[kien-truc-netflix]]
- **Liên môn:** [[dl/chong-ro-ri-du-lieu]] (feature store phải tính feature **tại thời điểm dự đoán**, đúng nguyên tắc point-in-time)

## 📚 Nguồn
- L1 slide 11, 37
