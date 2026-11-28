---
slug: ml-model-vs-ml-system
title: ML model vs ML-enabled system
vault: mlops
type: concept
branch: A
order: 1
status: learning
tags: [mlops, tong-quan, he-thong]
prev: []
next: [hidden-technical-debt]
related: [vong-doi-ml-production, vai-tro-ds-mle-de]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# ML model vs ML-enabled system

> Tóm tắt 1 câu: **model** là thuật toán cộng với trọng số đã train, nằm trong một notebook hoặc một file. **ML-enabled system** là model cộng hạ tầng cộng quy trình, phục vụ người dùng thật 24/7 và được chấm bằng **metric kinh doanh** chứ không phải accuracy.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh A · #1 → kế tiếp [[hidden-technical-debt]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #tong-quan #he-thong

---

## 💡 Ý chính

Bảng so sánh ở L1 slide 10:

| | ML Model | ML-Enabled System |
|---|---|---|
| Là gì | Thuật toán + tham số đã train | Model + **hạ tầng** + **quy trình** |
| Hoạt động | Nhận input → trả output | **Phục vụ người dùng thật liên tục** |
| Đo bằng | Accuracy, F1, RMSE… | **Metric kinh doanh** (doanh thu, retention, CTR…) |
| Sống ở đâu | Notebook / file `.pkl` | Production 24/7 |
| Ai làm | Data Scientist | **Đội liên chức năng** (DS + MLE + DE + DevOps) |
| Trọng tâm | Hiệu năng thống kê | **Giao giá trị kinh doanh** |

Toàn bộ môn học xoay quanh việc đi từ cột trái sang cột phải.

## 🧩 Trực giác / Ví dụ

- Model giống **động cơ xe**: chạy rất êm trên bàn thử. System là **cả chiếc xe**: có khung, phanh, đèn, đồng hồ báo xăng, có bảo dưỡng định kỳ, và phải chạy được trên đường thật lúc trời mưa.
- [[netflix-prize]]: model đạt +10,06% RMSE giành giải 1 triệu USD nhưng **không bao giờ được deploy**. Model thắng, system thì không cần nó.

## ⚙️ Khi nào dùng / Ứng dụng

- Khi viết đồ án: tự hỏi kết quả của mình là **model** hay **system**. Nếu chỉ có notebook cùng một con số val, đó mới là cột trái.
- Khi đặt metric: luôn có **2 tầng**. Metric model (offline) phải dẫn tới metric kinh doanh (online), xem [[dinh-nghia-bai-toan-ml]].

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Nghĩ "accuracy cao là xong". Ở production, chậm 100 ms hoặc model cũ đi theo thời gian ([[data-drift-model-decay]]) có thể giết sản phẩm dù accuracy vẫn cao.
- Nghĩ MLOps là "chỉ deploy". Thực ra nó bao cả vòng đời: dữ liệu → train → serve → **giám sát → train lại** ([[vong-doi-ml-production]]).

---

## 🔗 Liên kết
- **Dẫn tới (học tiếp):** [[hidden-technical-debt]]
- **Liên quan tới:** [[vong-doi-ml-production]] · [[vai-tro-ds-mle-de]] · [[netflix-prize]]
- **Liên môn:** [[ml/huan-luyen-vs-suy-luan]] (training và inference là hai mặt mà system phải tách ra phục vụ) · [[ml/danh-gia-mo-hinh]] (metric của model, tức cột trái)

## ❓ Câu hỏi mở
- Đồ án ViIC (CIDEr 119.95) mới ở cột trái. Muốn sang cột phải thì thiếu những thành phần nào trong [[cac-thanh-phan-he-thong-ml]]?

## 📚 Nguồn
- L1 slide 7, 10 (`FSB_Lesson_01_Introduction_ML_Production.pptx`)
