---
slug: mlops-mot-nguoi
title: Một người ôm cả 3 vai DS · MLE · DE — kiến trúc ML tối giản để sống sót
vault: mlops
type: concept
branch: D
order: 4
status: learning
tags: [mlops, team, vai-tro, kien-truc, thuc-chien, aws]
prev: [vai-tro-ds-mle-de]
next: []
related: [khi-nao-dung-ml, hidden-technical-debt, data-drift-model-decay, cac-thanh-phan-he-thong-ml]
sources: ["thảo luận ngoài lớp 2026-11-29"]
created: 2026-11-29
---

# Một người ôm cả 3 vai DS · MLE · DE — kiến trúc ML tối giản để sống sót

> Tóm tắt 1 câu: một người **không thể** làm bằng 3 người, nên phải **thu nhỏ bài toán**, **mua dịch vụ có sẵn thay vì tự xây**, **ưu tiên batch hơn real-time**, và dồn sức tự hiểu vào đúng chỗ AI không gánh được: **kiểm tra dữ liệu, monitoring, retrain có cổng chặn**.

**Ngày tạo:** 2026-11-29
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #4 ← cần [[vai-tro-ds-mle-de]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #team #kien-truc #thuc-chien

---

## 🩸 Vấn nạn

Ở VN, nhiều công ty nhỏ tuyển **một người** làm cả Data Engineer, Data Scientist và ML Engineer ([[vai-tro-ds-mle-de]]). Mỗi vai là một nghề mất vài năm để giỏi. Khi người đó hỏi cách làm, câu trả lời hay gặp là "đi học khoá ML của AWS", như muối bỏ biển. Cuối cùng người đó chỉ còn biết dựa vào AI để viết code.

**Gốc của vấn đề** thường không phải "một người làm 3 vai". Startup nào cũng vậy, vì chưa đủ tiền thuê 3 người. Gốc là **kỳ vọng làm được bằng 3 người**, và không ai trả giá cho phần việc không nhìn thấy: theo [[vong-doi-ml-production]], 70–80% công sức nằm **sau** deploy.

## 💡 Bốn nguyên tắc

| # | Nguyên tắc | Vì sao |
|---|---|---|
| 1 | **Thu nhỏ bài toán**: một bài, một metric, một người dùng | Không chốt phạm vi thì việc sẽ phình theo mọi yêu cầu của sếp |
| 2 | **Mua thay vì xây** (managed service) | Mỗi thứ tự host là thêm một thứ phải trực khi nó sập |
| 3 | **Batch trước, real-time sau** | Batch chạy hằng đêm, lỗi thì chạy lại. Real-time lỗi thì người dùng thấy ngay, phải trực 24/7 |
| 4 | **Không có ML cũng được** | Bắt đầu bằng rule / SQL / baseline ([[khi-nao-dung-ml]], Rule #1 của Google). Chỉ thêm ML khi baseline không đủ |

## 🏗️ Kiến trúc tối giản (1 người vận hành được)

```
 Nguồn dữ liệu            ① DATA (vai DE)                ② MODEL (vai DS)
 ┌──────────┐   lịch    ┌───────────────────────┐      ┌─────────────────────────┐
 │ DB app   │──chạy───▶ │ Ingest: Python/SQL     │      │ Train script (không phải │
 │ CSV/Excel│  hằng đêm │  → kiểm tra dữ liệu ✔  │─────▶│ notebook) + MLflow ghi   │
 │ API      │           │ S3: raw/ → clean/      │      │ tham số, metric, model   │
 └──────────┘           │ (parquet, chia ngày)   │      │ So với baseline + model  │
                        │ Feature = 1 bảng SQL   │      │ đang chạy → CỔNG CHẶN ✔  │
                        └───────────────────────┘      └────────────┬────────────┘
                                                                     │ chỉ thắng mới lên
                        ④ MONITORING (vai MLE)        ③ SERVING (vai MLE)
                        ┌───────────────────────┐      ┌────────────▼────────────┐
                        │ Drift report hằng tuần │◀─────│ Batch predict hằng đêm  │
                        │ Cảnh báo: job fail,    │      │ → ghi kết quả vào DB    │
                        │ data lạ, metric tụt    │      │ (cần real-time mới làm  │
                        │ → retrain theo lịch    │      │  API: FastAPI + Docker) │
                        └───────────────────────┘      └─────────────────────────┘
```

**Toàn bộ nằm trong 1 repo**, chạy bằng 1 pipeline có lịch, CI (GitHub Actions) chạy test mỗi lần push.

## 🧰 Chọn công cụ: AWS managed vs tự dựng nhẹ

| Thành phần ([[cac-thanh-phan-he-thong-ml]]) | Trên AWS (sếp muốn AWS) | Tự dựng nhẹ / rẻ | ❌ Chưa cần |
|---|---|---|---|
| Lên lịch pipeline | EventBridge + Lambda / Step Functions, hoặc Glue job | cron, Prefect | Airflow tự host |
| Lưu dữ liệu | S3 (parquet) + Athena để query | Postgres | Data lake nhiều tầng, streaming (Kafka) |
| Kiểm tra dữ liệu | Glue Data Quality | pandera / Great Expectations | — |
| Feature | 1 bảng / view SQL | 1 bảng / view SQL | **Feature store** |
| Train + theo dõi thử nghiệm | SageMaker Training + Experiments | scikit-learn / XGBoost + MLflow | Tự viết deep learning khi bảng dữ liệu đã đủ với XGBoost |
| Model registry | SageMaker Model Registry | MLflow Model Registry | — |
| Serving | SageMaker Batch Transform; real-time thì endpoint | Batch ghi DB; FastAPI + Docker trên App Runner | **Kubernetes**, microservices |
| Monitoring | SageMaker Model Monitor + CloudWatch alarm | Evidently report + cảnh báo qua email / Telegram | Dashboard tự xây |

Khóa AWS **có ích ở đúng mức này**: biết ghép các dịch vụ có sẵn. Nó không biến ai thành chuyên gia 3 vai.

## 🤖 Dùng AI chỗ nào, tự hiểu chỗ nào

| Giao cho AI được | Phải tự hiểu (AI không chịu trách nhiệm) |
|---|---|
| Viết code khung, SQL, Dockerfile, file CI | **Kiểm tra dữ liệu**: dữ liệu sai thì mọi thứ phía sau sai theo, mà không báo lỗi |
| Giải thích lỗi, đọc doc dịch vụ | **Cổng chặn trước khi deploy**: model mới phải thắng model cũ trên cùng tập validation ([[on-tap-hyperparameter]]) |
| Gợi ý model, hyperparameter | **Monitoring và drift** ([[data-drift-model-decay]]): pipeline vẫn "xanh" nhưng model đang mục |
| Viết test, viết tài liệu | **Rò rỉ dữ liệu**, feedback loop ([[feedback-loop]]): lỗi logic, chạy không báo đỏ |

Đây đúng là các loại [[hidden-technical-debt]]: hỏng mà không ai thấy, và một người làm một mình thì **không có ai review chéo**.

## 🗺️ Thứ tự làm (đừng làm hết một lúc)

1. **Tuần đầu:** chốt bài toán + metric với sếp bằng văn bản. Làm baseline rule / SQL.
2. **Data:** pipeline lấy dữ liệu có lịch + kiểm tra dữ liệu + lưu snapshot theo ngày (đây là cách version dữ liệu rẻ nhất).
3. **Model:** train script + MLflow, so với baseline. Không thắng baseline thì **dừng**, báo cáo như vậy cũng là kết quả.
4. **Serving:** batch predict ghi vào DB.
5. **Monitoring:** cảnh báo job fail + drift report hằng tuần.
6. **Retrain theo lịch** có cổng chặn. Chỉ sau khi 1–5 chạy ổn mới nghĩ tới real-time.

## 🗣️ Nói với sếp bằng rủi ro, không bằng than thở

> "Một người làm được bản đơn giản trong X tháng. Rủi ro: không ai review chéo, không người trực khi lỗi, model có thể mục dần mà không ai biết. Muốn chạy ổn định thì cần thêm người, hoặc thuê ngoài phần Y."

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **Bắt chước kiến trúc của công ty lớn** (Kubernetes, feature store, streaming). Những thứ đó giải bài toán của **100 kỹ sư**, không phải của 1 người.
- **Để notebook làm production.** Notebook chạy tay sẽ chẳng ai chạy lại được, kể cả chính mình 3 tháng sau.
- **Coi "deploy xong" là hết việc.** Không có monitoring thì đó chỉ là quả bom hẹn giờ, xem [[knight-capital]].

## 🧩 Mặt tốt

Ôm cả 3 vai thì sẽ hiểu **cả vòng đời ML từ đầu tới cuối**, đúng thứ môn này dạy. Sống sót 1–2 năm thì CV rất mạnh. Chỉ cần đừng để bị vắt kiệt sức.

## ✍️ Dàn ý bài đăng (nếu viết về vấn nạn này)

1. **Mở:** câu chuyện thật, một người bị giao cả 3 vai, hỏi sếp thì được bảo "học khoá AWS đi".
2. **Vì sao sai:** 3 vai là 3 nghề, mỗi nghề vài năm. Phần việc lớn nhất (sau deploy) là phần không nhìn thấy.
3. **Công bằng với công ty:** startup thiếu tiền là thật. Sai ở **kỳ vọng**, không ở việc gộp vai.
4. **Nếu bạn đang bị như vậy:** 4 nguyên tắc + kiến trúc tối giản + thứ tự làm.
5. **Gửi các sếp:** muốn ML chạy bền thì phải trả giá cho monitoring và bảo trì, hoặc chấp nhận rủi ro bằng văn bản.
6. **Kết:** AI giúp viết code nhanh hơn, nhưng không gánh trách nhiệm thay ai được.

---

## 🔗 Liên kết
- **Tiền đề:** [[vai-tro-ds-mle-de]]
- **Liên quan:** [[khi-nao-dung-ml]] · [[cac-thanh-phan-he-thong-ml]] · [[hidden-technical-debt]] · [[data-drift-model-decay]] · [[vong-doi-ml-production]] · [[checklist-deploy-an-toan]] · [[knight-capital]]
- **Liên môn:** [[ml/xac-dinh-van-de]]

## 📚 Nguồn
- Thảo luận ngoài lớp 2026-11-29 (chuyện thật của một người quen)
- Bài đọc thêm: *Google's Rules of ML*, Rule #1 · Sculley et al., *Hidden Technical Debt in Machine Learning Systems* (2015)
