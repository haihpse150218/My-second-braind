---
slug: final-project-credit-risk
title: Final Project — đề đã chốt #4 Credit Risk Assessment
vault: mlops
type: concept
branch: G
order: 2
status: learning
tags: [mlops, final-project, credit-risk, fairness, shap, imbalance, drift]
prev: [final-project-ddm501]
next: []
related: [vai-tro-ds-mle-de, data-drift-model-decay, khi-nao-dung-ml, on-tap-hyperparameter, on-tap-imbalance-anomaly]
sources: ["DDM501_Final_Project -full.docx", "thảo luận chọn đề 2026-11-29"]
created: 2026-11-29
---

# Final Project — đề đã chốt #4 Credit Risk Assessment

> Tóm tắt 1 câu: hồ sơ vay → API trả **xác suất vỡ nợ + lý do (SHAP)** → ngưỡng chọn theo **chi phí** → Duyệt / Xem lại / Từ chối. Chọn đề này vì dữ liệu bảng nhẹ (dư thời gian cho phần MLOps 55%) và **fairness là bản chất bài toán** (phần Responsible AI có sẵn chất liệu).

**Ngày tạo:** 2026-11-29 · **Chốt đề:** 2026-11-29
**Trạng thái:** 🟡 Đang làm
**📖 Lộ trình:** Nhánh G · #2 ← cần [[final-project-ddm501]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #final-project #credit-risk #fairness

---

## 🎯 Vì sao chọn #4

| Phần chấm | Đề #4 làm được thế nào |
|---|---|
| **C + D (55%)** | Dữ liệu bảng, XGBoost train vài giây, Docker Compose nhẹ, CI nhanh. Dư thời gian làm kỹ MLOps |
| **E. Responsible AI (10%)** | Đề **duy nhất** mà fairness là bản chất: ngân hàng không được phân biệt giới tính / tuổi. Có cột để phân tích bias, SHAP giải thích vì sao bị từ chối |
| **A. Bài toán (10%)** | Metric 3 cấp rõ ràng (bảng dưới) |
| **Demo** | Rủi ro thấp: nhập hồ sơ → điểm + SHAP → Grafana cập nhật ngay |

Phương án dự phòng: #3 Churn (an toàn hơn, fairness gượng) · #5 Fraud (khoe drift, khó hơn) · #8 Sentiment (tận dụng BERT, nặng).

## 💡 Bài toán

```
Hồ sơ vay ──▶ API ──▶ model ──▶ P(vỡ nợ) = 0,23 ──▶ ngưỡng ──▶ Duyệt / Xem lại / Từ chối
                                        └──▶ SHAP: "bị trừ điểm vì thu nhập thấp, nợ cũ nhiều"
```

Phân loại **nhị phân**: vỡ nợ / không vỡ nợ.

## 🗃️ Dữ liệu

| Dataset | Kích thước | Ưu | Nhược |
|---|---|---|---|
| **Home Credit Default Risk** (Kaggle) ✅ chọn | ~307.000 hồ sơ, ~120 cột ở bảng chính | Giống thực tế, có giới tính + tuổi, nhiều dữ liệu thiếu để luyện kiểm tra dữ liệu | Bảng chính khoảng 150MB |
| German Credit (UCI) | 1.000 hồ sơ, 20 cột | Nhẹ, kinh điển cho fairness | Quá ít, metric dao động |
| LendingClub | Hàng triệu khoản vay | Có thời gian nên mô phỏng drift được | Rất nặng, cột lộn xộn |

**Quyết định:** Home Credit, **chỉ bảng `application_train.csv`**, không join 7 bảng. Chia lô để mô phỏng "dữ liệu mới đổ về" cho phần monitoring.

## 📏 Metric 3 cấp

| Cấp | Metric | Mục tiêu mẫu |
|---|---|---|
| **Business** | Tỉ lệ nợ xấu trong số được duyệt · tỉ lệ duyệt · tiền lời − tiền mất | Giảm nợ xấu X%, giữ tỉ lệ duyệt ≥ Y% |
| **System** | Độ trễ p95 · throughput · uptime | p95 < 200ms, lỗi < 1% |
| **Model** | **AUC-ROC** · PR-AUC · recall lớp vỡ nợ · chênh fairness giữa nhóm | AUC ≥ 0,75 · chênh tỉ lệ duyệt nam/nữ < 0,1 |

🚩 **Không dùng accuracy:** chỉ ~8% vỡ nợ, đoán "ai cũng trả được" đã 92% accuracy ([[ml/class-imbalance]]).

## ⚔️ Thách thức = chỗ ăn điểm

| Thách thức | Cách xử lý | Phần |
|---|---|---|
| **Mất cân bằng** (~8%) | `scale_pos_weight` trong XGBoost ([[ml/xgboost]]), đánh giá bằng PR-AUC; SMOTE chỉ làm thí nghiệm so sánh ([[on-tap-imbalance-anomaly]]) | C |
| **Ngưỡng theo chi phí** | Duyệt nhầm người vỡ nợ đắt hơn từ chối nhầm người tốt → chọn ngưỡng theo chi phí, không lấy 0,5. Ngưỡng là một hyperparameter chọn trên validation ([[on-tap-hyperparameter]]) | A, C |
| **Fairness** | So tỉ lệ duyệt và tỉ lệ sai **giữa các nhóm** (Fairlearn). Bỏ cột giới tính **chưa đủ**: biến đại diện (*proxy*) như nghề nghiệp vẫn lộ giới tính | **E** |
| **Giải thích** | SHAP cho từng hồ sơ: "bạn bị từ chối vì…". Nhiều nước bắt buộc phải giải thích được ([[khi-nao-dung-ml]]) | **E** |
| **Dữ liệu thiếu / lệch** | pandera: tuổi 18–100, thu nhập > 0… | C, D |
| **Drift** | Kinh tế đổi → phân phối thu nhập và tỉ lệ vỡ nợ đổi ([[data-drift-model-decay]]). Evidently / metric Prometheus | C |
| **Quyền riêng tư** | Dữ liệu tài chính nhạy cảm: ẩn danh, không log thông tin cá nhân, nhắc Nghị định 13/2023 về bảo vệ dữ liệu cá nhân | E |

## 🏗️ Kiến trúc (Docker Compose)

```
┌──────────────┐   ┌──────────────────┐   ┌───────────────┐
│ data pipeline│──▶│ training + MLflow │──▶│ MLflow        │
│ (pandera)    │   │ (XGBoost, SHAP,   │   │ registry      │
└──────────────┘   │  Fairlearn)       │   └──────┬────────┘
                   └──────────────────┘          │ tải model "Production"
┌──────────┐  /predict  ┌─────────────────────────▼──┐  /metrics  ┌────────────┐   ┌─────────┐
│ client / │──────────▶ │ FastAPI (Swagger tự sinh)  │──────────▶ │ Prometheus │──▶│ Grafana │
│ Streamlit│ ◀── điểm + │ trả về điểm + SHAP top-3   │            │ + alert    │   │dashboard│
└──────────┘    lý do   └────────────────────────────┘            └────────────┘   └─────────┘
```

- **Metric Grafana:** hệ thống (request, độ trễ, lỗi) + **model** (phân phối điểm, tỉ lệ từ chối, tỉ lệ duyệt **theo nhóm**, cảnh báo drift).
- **Alert mẫu:** p95 > 500ms · tỉ lệ từ chối tăng > 2 lần so với tuần trước.

## 👥 Chia vai (nhóm 4)

| Người | Vai ([[vai-tro-ds-mle-de]]) | Phụ trách |
|---|---|---|
| 1 | **Data Engineer** | Ingest, kiểm tra dữ liệu (pandera), feature pipeline, test chất lượng dữ liệu |
| 2 | **Data Scientist** | Train + tìm hyperparameter, MLflow, test kiểm định model, **fairness + SHAP** |
| 3 | **ML Engineer** | FastAPI, Docker, Compose, Prometheus, Grafana, alert |
| 4 | **DevOps + tài liệu** | GitHub Actions, integration test, README, `ARCHITECTURE.md`, slide |

Nhóm 3 người: CI/CD giao cho MLE, tài liệu chia đều.

## 🎬 Kịch bản demo (~5 phút)

1. Nhập hồ sơ trên Swagger / Streamlit → *"Rủi ro 23%, cần xem lại. Lý do: thu nhập thấp, đã vay nhiều."*
2. Mở Grafana: request vừa rồi hiện lên.
3. Đổ lô dữ liệu "kinh tế suy thoái" → dashboard drift đỏ, alert nổ.
4. GitHub Actions: commit mới tự test, build image, qua **cổng chặn** "AUC mới ≥ AUC cũ".
5. Báo cáo fairness: tỉ lệ duyệt nam / nữ **trước và sau** giảm bias.

## ⚠️ Rủi ro cần nhớ

- **Đề phổ biến**, nhiều nhóm có thể trùng. Nổi bật bằng **fairness + ngưỡng theo chi phí + demo drift**, không bằng AUC.
- **Fairness hời hợt:** phải có **trước / sau** và bàn trade-off (giảm bias thường làm AUC giảm chút).
- **Sa vào feature engineering:** join 7 bảng Home Credit là mất 2 tuần. Chỉ bảng chính.
- Có **video demo dự phòng** phòng khi Docker / mạng lỗi.

---

## 🔗 Liên kết
- **Tiền đề:** [[final-project-ddm501]]
- **Liên quan:** [[vai-tro-ds-mle-de]] · [[data-drift-model-decay]] · [[khi-nao-dung-ml]] · [[on-tap-hyperparameter]] · [[mlops-mot-nguoi]]
- **Liên môn:** [[ml/xgboost]] · [[ml/class-imbalance]]

## 📚 Nguồn
- Đề `DDM501_Final_Project -full.docx`, Topic 4
- Thảo luận chọn đề 2026-11-29
