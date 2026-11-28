---
slug: data-engineering-va-model-development
title: Pha 2–3 — Data Engineering & Model Development
vault: mlops
type: concept
branch: B
order: 3
status: learning
tags: [mlops, lifecycle, du-lieu, experiment-tracking]
prev: [dinh-nghia-bai-toan-ml]
next: [deployment-va-monitoring]
related: [cac-thanh-phan-he-thong-ml, nguyen-tac-swe-cho-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Pha 2–3 — Data Engineering & Model Development

> Tóm tắt 1 câu: pha 2 biến dữ liệu thô thành dữ liệu **sạch, có version, có kiểm chất lượng**. Pha 3 biến dữ liệu đó thành model **có ghi lại mọi thử nghiệm** để lặp lại được. Điểm khác so với làm bài tập là chữ **version** và **tracking**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #3 ← cần [[dinh-nghia-bai-toan-ml]] · → kế tiếp [[deployment-va-monitoring]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #lifecycle #du-lieu #experiment-tracking

---

## 💡 Ý chính (slide 16)

| Data Engineering (pha 2) | Model Development (pha 3) |
|---|---|
| Thu thập & ingest dữ liệu | **Experiment tracking** |
| Làm sạch & **validate** | Train & tune |
| Feature engineering | **Offline evaluation** |
| **Data versioning** | Chọn model |
| **Quality monitoring** | **Documentation** (model card) |

Chữ đậm là phần bài tập trên lớp thường bỏ qua nhưng production bắt buộc phải có.

## 🧩 Trực giác / Ví dụ

- **Không có data versioning:** tháng sau metric tụt, không biết là do code đổi hay data đổi.
- **Không có experiment tracking:** "cái run hôm thứ 3 đạt 0,87 dùng lr bao nhiêu nhỉ?" Đồ án ViIC đã phải tự làm bảng log tay cho việc này.

## ⚙️ Khi nào dùng / Ứng dụng — checklist tối thiểu

- [ ] Dữ liệu có **hash hoặc version** (DVC, hoặc ít nhất là tên file kèm ngày và checksum)
- [ ] Có bước **validate schema + range** trước khi train (cột thiếu, kiểu sai, giá trị lạ)
- [ ] Mỗi run log: commit code, version data, hyperparameter, metric, seed (MLflow / W&B)
- [ ] Chia train/val/test **trước** khi fit bất kỳ bước tiền xử lý nào
- [ ] Model được chọn có **model card**: dữ liệu train, metric theo nhóm, giới hạn đã biết

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 *"Data Scientists spend 80% of time on data preparation (Forbes, 2019)"*: con số này gốc từ khảo sát CrowdFlower 2016, tự báo cáo và đã bị tranh cãi. Ý đúng, số thì đừng trích như sự thật.
- Tiền xử lý toàn bộ dữ liệu rồi mới chia train/test là rò rỉ. Production còn khó hơn vì pipeline serve phải **dùng lại đúng scaler đã fit**.

---

## 🔗 Liên kết
- **Tiền đề:** [[dinh-nghia-bai-toan-ml]]
- **Dẫn tới:** [[deployment-va-monitoring]]
- **Liên quan:** [[cac-thanh-phan-he-thong-ml]] (Data Pipeline, Feature Store, Training Pipeline) · [[nguyen-tac-swe-cho-ml]]
- **Liên môn:** [[dl/chong-ro-ri-du-lieu]] · [[dl/chia-train-val-test]] · [[ml/feature-engineering]] · [[ml/xu-ly-du-lieu]] · [[ml/hyperparameter-tuning]]

## 📚 Nguồn
- L1 slide 16
