---
slug: nguyen-tac-swe-cho-ml
title: 6 nguyên tắc kỹ thuật phần mềm cho ML
vault: mlops
type: concept
branch: E
order: 1
status: learning
tags: [mlops, swe, version-control, testing, ci-cd]
prev: [vai-tro-ds-mle-de]
next: [checklist-deploy-an-toan]
related: [cac-thanh-phan-he-thong-ml, knight-capital]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# 6 nguyên tắc kỹ thuật phần mềm cho ML

> Tóm tắt 1 câu: Version Control · Testing · CI/CD · Monitoring · Documentation · Code Review là các nguyên tắc **giống phần mềm thường**, nhưng mỗi cái **mở rộng thêm một chiều ML**: version cả **data và model**, test cả **dữ liệu và model**, monitor cả **drift**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #1 ← cần [[vai-tro-ds-mle-de]] · → kế tiếp [[checklist-deploy-an-toan]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #swe #version-control #testing #ci-cd

---

## 💡 Ý chính (slide 38)

| Nguyên tắc | Phần mềm thường | **Phần thêm cho ML** |
|---|---|---|
| **Version Control** | code | **data, model, config**, tất cả cùng version |
| **Testing** | unit, integration | **data validation**, **model test** (metric ≥ ngưỡng, test hành vi, test theo slice) |
| **CI/CD** | build → test → deploy | **tự động train → validate → deploy** (CT, continuous training) |
| **Monitoring** | system metrics | **model performance + data drift** |
| **Documentation** | API spec | **model card, data documentation** |
| **Code Review** | review code | review **cả model** (chọn feature, cách đánh giá) và code hạ tầng |

## 🧩 Trực giác / Ví dụ

- Vì sao phải version **cả bốn** (code, data, model, config) cùng nhau? Vì [[cace-entanglement]]: đổi một thứ là đổi tất cả. Muốn tái tạo đúng model tháng trước thì phải có **đủ bộ bốn** của tháng trước.
- Model test kiểu "behavioral" (CheckList, Ribeiro 2020): đổi tên người trong câu thì sentiment không được đổi.

## ⚙️ Khi nào dùng / Ứng dụng — tối thiểu cho project

- [ ] Git cho code + **DVC** (hoặc hash) cho data + **MLflow** registry cho model
- [ ] `pytest`: test hàm feature, test schema data, test model ≥ baseline trên tập cố định
- [ ] GitHub Actions: push code → chạy test → build Docker image
- [ ] Endpoint `/health` + log input/prediction để phân tích drift
- [ ] `README` và **model card** (dữ liệu train, metric theo nhóm, giới hạn đã biết)
- [ ] Pull request **bắt buộc 1 reviewer** cho thay đổi pipeline

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Chỉ version code, data thì "để trong Drive". Kết quả là không tái tạo được model.
- Test pass nhưng chỉ test code. **Dữ liệu xấu** đi qua được hết mọi unit test.

---

## 🔗 Liên kết
- **Tiền đề:** [[vai-tro-ds-mle-de]] · [[cac-thanh-phan-he-thong-ml]]
- **Dẫn tới:** [[checklist-deploy-an-toan]]
- **Liên quan:** [[knight-capital]] (thiếu 4/6 nguyên tắc) · [[data-engineering-va-model-development]]
- **Liên môn:** [[dl/colab-workflow]] (thực hành version và checkpoint ở mức notebook) · [[dl/chia-train-val-test]] (tập test cố định cho model test)

## 📚 Nguồn
- L1 slide 38
