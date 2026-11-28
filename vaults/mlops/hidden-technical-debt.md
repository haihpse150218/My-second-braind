---
slug: hidden-technical-debt
title: Hidden Technical Debt in ML Systems (Sculley 2015)
vault: mlops
type: concept
branch: A
order: 2
status: learning
tags: [mlops, technical-debt, paper]
prev: [ml-model-vs-ml-system]
next: [cac-thanh-phan-he-thong-ml]
related: [cace-entanglement, feedback-loop]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Hidden Technical Debt in ML Systems (Sculley 2015)

> Tóm tắt 1 câu: trong một hệ ML thật, **code ML chỉ là ô nhỏ ở giữa**. Phần còn lại (thu thập dữ liệu, kiểm dữ liệu, feature, cấu hình, serving, giám sát…) lớn hơn nhiều, và ML **đẻ nợ kỹ thuật nhanh hơn** phần mềm thường.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh A · #2 ← cần [[ml-model-vs-ml-system]] · → kế tiếp [[cac-thanh-phan-he-thong-ml]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #technical-debt #paper

---

## 💡 Ý chính

> *"Only a small fraction of real-world ML systems is composed of the ML code. The required surrounding infrastructure is vast and complex."* (Sculley et al., Google, NeurIPS 2015)

**Hình kinh điển (slide 9):** ô `ML Code` nhỏ xíu ở giữa, bao quanh là: Data Collection · Data Verification · Feature Store · Configuration · Data Pipeline · Serving Infra · Monitoring · Process Mgmt · Resource Mgmt · Analysis Tools · ML Infra · Machine Mgmt.

**Vì sao ML nợ nhiều hơn phần mềm thường:** nó có **mọi** vấn đề bảo trì của code thường, **cộng thêm** một bộ vấn đề riêng của ML. Năm loại nợ ở slide 12:

| Loại nợ | Là gì | Note |
|---|---|---|
| **Data dependencies** | Pipeline dữ liệu không ổn định; có "người dùng" output của model mà không ai khai báo | |
| **Feedback loops** | Dự đoán của model **làm thay đổi** dữ liệu train tương lai | [[feedback-loop]] |
| **Entanglement (CACE)** | Đổi 1 feature thì mọi thứ khác đổi theo | [[cace-entanglement]] |
| **Configuration debt** | Hyperparameter, feature flag chồng chất, không ai dám động vào | [[knight-capital]] chết vì **tái dùng flag** |
| **Pipeline jungles** | Glue code, nhánh thử nghiệm chết không ai xoá | [[knight-capital]] chết vì **dead code** |

## 🧩 Trực giác / Ví dụ

- Nợ kỹ thuật giống **vay tín dụng**: viết nhanh một notebook rồi deploy luôn là vay. Lãi được trả sau, dưới dạng mỗi lần sửa một chỗ thì gãy ba chỗ.
- "Undeclared consumers": team A dùng điểm dự đoán của model team B làm feature. Team B retrain, phân phối điểm đổi, và model của team A hỏng âm thầm.

## ⚙️ Khi nào dùng / Ứng dụng

- Đọc hình slide 9 như một **checklist kiến trúc**: system của mình đã có ô nào, còn thiếu ô nào?
- Bài đọc thêm của L1: chính paper này cùng *Google's Rules of ML* (rule 1–10).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 **Con số "ML code chỉ 5–10%" (slide 8, 39)** không có trong paper. Sculley chỉ vẽ hình, không đo phần trăm. Con số này là cộng đồng đọc ra từ diện tích ô trong hình. Dùng nó như **ẩn dụ**, đừng trích như số liệu đo được.
- 🚩 **"87% ML projects never make it to production" (VentureBeat 2019)** chỉ là một câu phát biểu tại hội thảo được báo dẫn lại, không phải một khảo sát công bố phương pháp. Số này cho thấy xu hướng, nhưng đừng đưa vào báo cáo như sự thật đã kiểm chứng.
- 🚩 **"70–80% effort cho data prep"** (slide 8) và **"80/20 Forbes 2019"** (slide 16) là cùng một loại số khảo sát tự báo cáo. Ý thì đúng (dữ liệu tốn công nhất), còn con số chính xác thì đừng tin.

---

## 🔗 Liên kết
- **Tiền đề:** [[ml-model-vs-ml-system]]
- **Dẫn tới:** [[cac-thanh-phan-he-thong-ml]] · [[cace-entanglement]] · [[feedback-loop]]
- **Liên môn:** [[dl/chong-ro-ri-du-lieu]] (một dạng *data dependency* âm thầm) · [[ml/feature-engineering]]

## ❓ Câu hỏi mở
- Paper đã 11 năm (2015). Với hệ LLM/RAG, những ô nào mới mọc thêm (prompt store, eval harness, guardrail)?

## 📚 Nguồn
- L1 slide 8, 9, 12, 39
- Sculley et al., *Hidden Technical Debt in Machine Learning Systems*, NeurIPS 2015
