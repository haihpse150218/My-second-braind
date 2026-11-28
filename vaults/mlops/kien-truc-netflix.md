---
slug: kien-truc-netflix
title: Kiến trúc Netflix — tách train (AWS) khỏi serve (CDN)
vault: mlops
type: concept
branch: C
order: 2
status: learning
tags: [mlops, case-study, netflix, kien-truc]
prev: [netflix-prize]
next: [multi-armed-bandit]
related: [cac-thanh-phan-he-thong-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Kiến trúc Netflix — tách train (AWS) khỏi serve (CDN)

> Tóm tắt 1 câu: Netflix tách **tính toán nặng** (train batch, feature, experiment) lên **AWS**, còn **phục vụ cần độ trễ cực thấp** (stream nội dung) đặt trên CDN riêng **Open Connect** sát người dùng. Với 230M+ thuê bao, mỗi người là **một sản phẩm riêng**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh C · #2 ← cần [[netflix-prize]] · → kế tiếp [[multi-armed-bandit]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #case-study #netflix #kien-truc

---

## 💡 Ý chính

**Quy mô (slide 19):** 230M+ thuê bao (2024) · **80%** nội dung xem đến từ gợi ý · **75 tỉ** event/ngày · mục tiêu **100 ms** để dựng trang.

> *"We don't have one product but over 200 million different products, one for each of our members."* (Netflix Tech Blog)

**Hai nửa (slide 22):**

| AWS Cloud: nặng, không vội | Open Connect CDN: nhẹ, phải nhanh |
|---|---|
| Train model (batch) | Phân phối nội dung |
| Feature engineering | Edge caching |
| Experiment tracking | Stream độ trễ thấp |
| Xử lý dữ liệu người dùng | Phân phối toàn cầu |
| Business logic | 15M người dùng đồng thời |

**Key insight:** tách **compute-intensive training** khỏi **ultra-low-latency serving**.

**Kỹ thuật ML dùng (slide 23):** collaborative filtering · matrix factorization (SVD) · deep NN (sequential, transformer) · [[multi-armed-bandit]] · contextual bandit · reinforcement learning (tối ưu hài lòng dài hạn).

**5 bài học (slide 24):** ① System thinking > accuracy · ② Bối cảnh kinh doanh đổi · ③ Cá nhân hoá ở quy mô 200M trang chủ · ④ **A/B test mọi thứ**, kể cả thumbnail · ⑤ Đầu tư hạ tầng tách train khỏi serve.

## 🧩 Trực giác / Ví dụ

- Giống bếp trung tâm với quầy bán: bếp trung tâm nấu chậm, nấu nhiều, nấu trước (batch). Quầy chỉ hâm nóng rồi đưa ra trong vài giây (serve).
- **Offline / nearline / online**: phần lớn gợi ý được tính **trước** (batch) rồi cache lại. Lúc user mở app chỉ cần xếp lại một chút theo ngữ cảnh.

## ⚙️ Khi nào dùng / Ứng dụng

- Thiết kế project: hỏi **phần nào tính trước được** (batch prediction, rẻ) và **phần nào phải tính lúc request** (online, đắt, cần nhanh).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 Slide 22 nói hơi gộp: **Open Connect là CDN phân phối video**, không phải nơi chạy model gợi ý. Phần serve gợi ý vẫn chạy trên AWS (online/nearline). Bài học "tách train khỏi serve" vẫn đúng, chỉ là ví dụ CDN là về **nội dung**, không phải về **model**.
- 🚩 Nguồn slide là GeeksforGeeks và BrainForge AI, tức nguồn thứ cấp. Muốn trích số liệu, hãy dùng Netflix Tech Blog gốc.

---

## 🔗 Liên kết
- **Tiền đề:** [[netflix-prize]]
- **Dẫn tới:** [[multi-armed-bandit]]
- **Liên quan:** [[cac-thanh-phan-he-thong-ml]] (Serving Infra vs Training Pipeline)
- **Liên môn:** [[ml/he-goi-y-recommender]] · [[ml/huan-luyen-vs-suy-luan]] (train và inference có nhu cầu hạ tầng ngược nhau)

## 📚 Nguồn
- L1 slide 18, 19, 22, 23, 24
