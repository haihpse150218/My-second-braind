---
slug: checklist-deploy-an-toan
title: Checklist deploy an toàn (rút từ Knight Capital)
vault: mlops
type: concept
branch: E
order: 2
status: learning
tags: [mlops, deployment, checklist, incident]
prev: [nguyen-tac-swe-cho-ml]
next: []
related: [knight-capital, deployment-va-monitoring]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Checklist deploy an toàn (rút từ Knight Capital)

> Tóm tắt 1 câu: mỗi dòng trong checklist này chặn **một** nguyên nhân gốc của vụ [[knight-capital]]. Chạy nó trước **mọi** lần đưa model hoặc code lên production.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #2 ← cần [[nguyen-tac-swe-cho-ml]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #deployment #checklist #incident

---

## 💡 Ý chính — checklist

**Trước khi deploy**
- [ ] Deploy bằng **pipeline tự động** (CI/CD), không SSH vào từng máy
- [ ] Có **review** (PR + 1 người duyệt) cho code, config **và** model mới
- [ ] Đã test trên môi trường **giống production** (dữ liệu và tải thật, hoặc shadow traffic)
- [ ] Model mới **thắng model cũ** trên tập test cố định **và** trên từng slice quan trọng
- [ ] **Dead code / feature flag cũ** đã được xoá. **Không tái dùng** tên flag hay feature cũ cho nghĩa mới

**Trong khi deploy**
- [ ] Script deploy **xác minh từng node** (version hash) và **fail to tiếng**, không fail im lặng
- [ ] Đưa ra dần: **canary / A/B** (1% → 10% → 100%), mỗi bước so metric
- [ ] Bản cũ vẫn có trong **model registry**, **rollback bằng 1 lệnh**

**Sau khi deploy**
- [ ] **Alert tự động** (latency, tỉ lệ lỗi, phân phối prediction, drift) gửi tới **người đang trực**, không phải email
- [ ] Có **kill switch**: tắt model, fallback về rule hoặc bản trước, trong vài giây
- [ ] Có **runbook** xử lý sự cố viết sẵn: ai được bấm, bấm gì, báo ai

## 🧩 Trực giác / Ví dụ

| Dòng checklist | Ở Knight nếu có thì sao |
|---|---|
| Xác minh từng node | Phát hiện ngay server thứ 8 bị sót |
| Không tái dùng flag | Power Peg không bị đánh thức |
| Alert, không email | 97 cảnh báo có người xem |
| Kill switch | 45 phút còn 45 giây |

## ⚙️ Khi nào dùng / Ứng dụng

- Dán vào template PR hoặc template release của project cuối kỳ.
- Với ML, thêm một dòng mà Knight không cần: **kiểm schema và version feature** giữa lúc train và lúc serve.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Kill switch mà **chưa từng diễn tập** thì coi như không có. Phải tập trước khi sự cố xảy ra.
- Rollback model mà **không rollback feature pipeline** thì model cũ nhận feature mới, và vẫn sai.

---

## 🔗 Liên kết
- **Tiền đề:** [[nguyen-tac-swe-cho-ml]] · [[knight-capital]]
- **Liên quan:** [[deployment-va-monitoring]] · [[cac-thanh-phan-he-thong-ml]] (Model Registry)
- **Liên môn:** [[dl/chong-ro-ri-du-lieu]] (training–serving skew là anh em của rò rỉ)

## 📚 Nguồn
- L1 slide 33, 34, 39 (takeaway 7: "Deployment and testing processes save millions")
