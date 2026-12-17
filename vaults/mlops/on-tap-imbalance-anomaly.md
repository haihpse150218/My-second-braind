---
slug: on-tap-imbalance-anomaly
title: Ôn tập — Lớp hiếm: Reconstruction vs One-class vs SMOTE
vault: mlops
type: concept
branch: F
order: 6
status: learning
tags: [mlops, on-tap, class-imbalance, anomaly-detection, autoencoder, one-class-svm, isolation-forest, smote, deep-svdd, representation-collapse, contrastive-learning]
prev: [on-tap-transfer-learning]
next: []
related: [final-project-credit-risk, on-tap-hyperparameter]
sources: ["ghi chép trên lớp", "Ruff et al. 2018 — Deep SVDD", "Tack et al. 2020 — CSI", "Reiss et al. 2021 — PANDA", "Bardes et al. 2022 — VICReg", "Jing et al. 2022 — Dimensional collapse"]
created: 2026-11-29
updated: 2026-12-17
---

# Ôn tập — Lớp hiếm: Reconstruction vs One-class vs SMOTE

> Tóm tắt 1 câu: khi lớp cần bắt **quá hiếm** (gian lận, vỡ nợ, máy hỏng), có 3 hướng khác nhau ở chỗ **học từ đâu**: **Reconstruction** và **One-class** chỉ học **dữ liệu bình thường** rồi bắt cái "lạ" (anomaly detection, gần như không cần nhãn). **SMOTE** **đẻ thêm mẫu lớp hiếm** rồi phân loại có giám sát như thường (cần nhãn).

**Ngày tạo:** 2026-11-29
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #6 ← cần [[on-tap-transfer-learning]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #class-imbalance #anomaly-detection

---

## 💡 Ý chính

| | **Reconstruction** (tái tạo) | **One-class** (một lớp) | **SMOTE** |
|---|---|---|---|
| Loại bài toán | Phát hiện bất thường | Phát hiện bất thường | Phân loại có giám sát |
| Học từ đâu | **Chỉ dữ liệu bình thường** | **Chỉ dữ liệu bình thường** | **Cả 2 lớp**, lớp hiếm được **đẻ thêm** |
| Cần nhãn lớp hiếm? | Không (chỉ cần ít để chọn ngưỡng) | Không | **Có** |
| Mô hình tiêu biểu | Autoencoder ([[ml/autoencoder]]), PCA ([[ml/pca]]) | One-Class SVM ([[ml/svm]]), Isolation Forest | SMOTE + XGBoost / RF / LR |

**1. Reconstruction: "nén rồi vẽ lại, vẽ sai nhiều là bất thường"**

```
x ──▶ [Encoder] ──▶ z (nút cổ chai, ít chiều) ──▶ [Decoder] ──▶ x̂
                 lỗi tái tạo = ‖x − x̂‖²   →  lỗi > ngưỡng  ⇒  bất thường
```

- Chỉ train trên dữ liệu **bình thường**: autoencoder học tái tạo mẫu bình thường. Gặp mẫu lạ thì tái tạo kém, nên lỗi lớn.
- **Mạnh:** dữ liệu phức tạp (ảnh, chuỗi cảm biến, log); lớp bất thường quá ít hoặc **chưa từng thấy**.
- **Yếu:** autoencoder quá mạnh thì tái tạo được cả mẫu bất thường; phải chọn ngưỡng lỗi; khó giải thích.

**2. One-class: "vẽ đường biên quanh vùng bình thường"**

```
        ·  ·  ·
     ·  ┌─────────┐  ·          ✗ ← nằm ngoài biên ⇒ bất thường
        │ ● ● ● ● │
        │ ● ● ●   │   ← vùng "bình thường"
        └─────────┘
```

- **One-Class SVM:** tìm biên nhỏ nhất bao dữ liệu bình thường, ngoài biên là bất thường.
- **Isolation Forest:** cắt dữ liệu ngẫu nhiên; điểm bất thường **bị cô lập sau rất ít lần cắt** vì đứng lẻ loi.
- **Mạnh:** dữ liệu bảng, nhanh, ít hoặc không có nhãn. Isolation Forest gần như không phải tinh chỉnh.
- **Yếu:** One-Class SVM chậm và nhạy với scale khi nhiều chiều. Chỉ bắt được cái **"lạ"**, mà lạ chưa chắc là xấu.

**3. SMOTE: "đẻ thêm mẫu lớp hiếm, rồi phân loại như thường"**

```
  ● (mẫu hiếm A) ─────── ◐ ─────── ● (mẫu hiếm B, láng giềng gần nhất của A)
                        ↑ mẫu mới = A + λ·(B − A),  λ ∈ [0, 1]
```

- Lấy một mẫu lớp hiếm, chọn một **láng giềng gần** ([[ml/knn]]) cũng thuộc lớp hiếm, **nội suy** ra điểm mới ở giữa. Lặp đến khi cân bằng hơn, rồi train bộ phân loại thường.
- **Mạnh:** **có nhãn** lớp hiếm và cái xấu có **khuôn mẫu lặp lại**. Lúc đó supervised gần như luôn thắng anomaly detection.
- **Yếu:** điểm sinh ra là **giả**, nhân bản cả nhiễu; điểm mới có thể lấn sang vùng lớp kia làm biên mờ; biến phân loại phải dùng biến thể **SMOTENC**.

## 🧨 Deep one-class và representation collapse

Với ảnh, chuỗi, log thì One-Class SVM trên pixel thô không chạy nổi. Ý tưởng tự nhiên là cho **mạng nơ-ron học feature** rồi vẽ biên trong không gian feature đó. Đại diện là **Deep SVDD** (Ruff 2018):

```
loss = trung bình ‖φ(x) − c‖²      chỉ train trên dữ liệu bình thường
điểm bất thường = ‖φ(x) − c‖²       xa tâm c ⇒ bất thường
```

**Bệnh: representation collapse (sụp biểu diễn)**

Loss chỉ có lực **kéo vào** tâm `c`, không có lực nào **đẩy ra**, vì không có mẫu bất thường nào để đẩy. Nghiệm rẻ nhất là mạng **bỏ qua input**, map **mọi ảnh** (kể cả bất thường) về đúng `c`. Loss bằng 0 mà model vô dụng: điểm bất thường của mọi mẫu như nhau, AUROC khoảng 0,5.

```
  Trước                     Collapse
  ●  ●    ●                    
    ●  c   ●      ──▶         ●●●●● ✗  ← tất cả đè lên c, kể cả ✗
  ●    ●  ✗                    
```

Có 2 mức:
- **Collapse toàn phần:** mọi feature về đúng 1 điểm.
- **Collapse theo chiều** (dimensional collapse): feature không về 1 điểm nhưng chỉ nằm trong **vài chiều**, các chiều còn lại chết. Mất thông tin âm thầm, khó thấy hơn. Ngay contrastive learning cũng có thể bị (Jing 2022).

**Cách chữa: hoặc chặn đường tắt, hoặc thêm lực đẩy ra**

| Hướng | Cách | Ý |
|---|---|---|
| **Chặn đường tắt bằng kiến trúc** (chính bài Deep SVDD) | Cố định `c` (lấy trung bình feature ở lần chạy đầu, không cho học) · **bỏ hết bias** · không dùng activation bị chặn (sigmoid) | Mạng không còn cách nào dễ dàng xuất ra một hằng số |
| **Đừng train từ đầu** (PANDA, Reiss 2021) | Lấy feature **pretrain** sẵn (ResNet trên ImageNet), chỉ chỉnh nhẹ với compactness loss + dừng sớm | Feature pretrain đã giàu thông tin; chỉnh ít thì chưa kịp sụp |
| **Không train gì cả** | **kNN trên feature pretrain**: điểm bất thường = khoảng cách tới các mẫu bình thường gần nhất | Không có loss thì không có collapse. **Baseline mạnh, nên thử đầu tiên** |
| **Contrastive** ([[dl/contrastive-loss]]) | Hai bản augment của cùng ảnh kéo lại gần, các ảnh khác **đẩy ra xa** | Lực đẩy ra chính là thứ chống collapse |
| **CSI** (Tack 2020), contrastive cho one-class | Như trên, và coi chính ảnh bị **xoay 90°/180°/270°** là mẫu âm | Tự **chế ra** dữ liệu "bất thường" để có cái mà đẩy |
| **Không cần mẫu âm** (VICReg [[dl/vicreg]], Barlow Twins [[dl/barlow-twins]]) | VICReg: thêm số hạng giữ **độ lệch chuẩn từng chiều feature** không tụt dưới ngưỡng. Barlow Twins: ép các chiều **không tương quan** | Đúng nghĩa đen "bắt feature tán ra", chống cả collapse theo chiều |

**⚖️ Cái giá của "tán ra":** contrastive đẩy mọi điểm trải **đều** trên mặt cầu (*uniformity*), trong khi one-class cần dữ liệu bình thường **gom gọn** để cái lạ nổi lên. Hai lực ngược nhau. Mục tiêu là **tán đủ để giữ thông tin, nhưng vẫn gom quanh vùng bình thường**. Vì vậy các bản cho one-class (CSI, Mean-Shifted Contrastive) đều chỉnh lại contrastive gốc chứ không dùng nguyên xi.

**Cách phát hiện collapse khi train**
- Đo **độ lệch chuẩn của từng chiều feature** trên một batch. Nhiều chiều gần 0 là đang sụp.
- Đo **hạng hiệu dụng** (effective rank) của ma trận hiệp phương sai feature. Tụt mạnh là collapse theo chiều.
- Loss giảm rất đẹp nhưng điểm bất thường của mọi mẫu gần bằng nhau, AUROC trên tập validation có vài mẫu bất thường quanh 0,5.

## 🧭 Chọn cách nào?

```
Có nhãn lớp hiếm (đủ vài trăm mẫu trở lên)?
├─ Có ──▶ Supervised: class_weight / scale_pos_weight trước; thử SMOTE (chỉ trên train) nếu cần
│         + chọn ngưỡng theo chi phí, đánh giá bằng PR-AUC
└─ Không / cái xấu luôn thay đổi, chưa từng thấy
     ├─ Dữ liệu bảng ───────▶ Isolation Forest / One-Class SVM
     └─ Ảnh / chuỗi / log ──▶ kNN trên feature pretrain (baseline) → Autoencoder
                              hoặc deep one-class (nhớ chống collapse)
```

**Thực tế hay kết hợp**, nhất là gian lận: supervised bắt **chiêu cũ** đã có nhãn, anomaly detection bắt **chiêu mới** chưa ai thấy.

## 🧩 Trực giác / Ví dụ

- **Reconstruction:** họa sĩ chỉ tập vẽ mèo. Đưa con mèo thì vẽ lại giống, đưa con chó thì ra hình méo mó.
- **One-class:** bảo vệ khu phố thuộc mặt mọi cư dân. Ai lạ mặt là chặn lại hỏi, dù người đó chưa chắc là trộm.
- **SMOTE:** chỉ có 5 tấm ảnh kẻ gian, nên "ghép" hai tấm gần giống nhau thành tấm thứ 6. Nhiều ảnh hơn để học, nhưng ảnh ghép không phải người thật.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **SMOTE trước khi chia train/test.** Điểm giả sinh từ mẫu test lọt vào train → **rò rỉ dữ liệu** ([[dl/chong-ro-ri-du-lieu]]), điểm đẹp giả tạo. Chỉ SMOTE **trên train, sau khi chia**. Dùng cross-validation thì đặt SMOTE **trong** pipeline (`imblearn.pipeline.Pipeline`) để mỗi fold tự SMOTE.
- **Dùng SMOTE khi không cần.** Với XGBoost / LightGBM, `scale_pos_weight` hoặc `class_weight` (tăng trọng số lớp hiếm trong loss) thường **ngang hoặc tốt hơn**, lại không sinh dữ liệu giả.
- **Đo bằng accuracy.** Lớp hiếm 1% thì đoán "không có gì" đã 99%. Dùng PR-AUC, recall, chi phí ([[ml/class-imbalance]] · [[ml/danh-gia-mo-hinh]]).
- **Nghĩ "bất thường = xấu".** Anomaly detection chỉ bắt cái **lạ**. Khách VIP mua lớn cũng "lạ". Cần người xem lại hoặc kết hợp nhãn.
- **Tin loss của deep one-class.** Loss về gần 0 có thể chỉ là **collapse**, không phải model tốt. Luôn đo thêm độ lệch chuẩn feature và AUROC trên vài mẫu bất thường.
- **Nhầm *contrastive* với *contractive*.** *Contrastive* learning đẩy các mẫu khác nhau ra xa, **chống** collapse. *Contractive* autoencoder (Rifai 2011) phạt việc feature thay đổi theo input, tức là ép biểu diễn **co lại**, gần như ngược lại.

## 🏭 Áp vào đề #4 Credit Risk

- Có **nhãn đầy đủ** (`TARGET`), ~8% vỡ nợ: **mất cân bằng vừa**, chưa cực hiếm → **supervised** XGBoost + `scale_pos_weight`, như đã chốt ở [[final-project-credit-risk]].
- **SMOTE(NC)** làm **thí nghiệm so sánh** trên MLflow (`scale_pos_weight` vs SMOTE, đo PR-AUC): chất liệu tốt cho phần trade-off.
- **Isolation Forest** ở **monitoring**: gắn cờ hồ sơ "lạ" chưa từng thấy (dữ liệu lỗi hoặc gian lận), chuyển sang "Xem lại" thay vì để model tự quyết.

---

## 🔗 Liên kết
- **Tiền đề:** [[on-tap-transfer-learning]] · [[on-tap-hyperparameter]] (ngưỡng là hyperparameter chọn trên validation)
- **Áp dụng:** [[final-project-credit-risk]]
- **Liên môn:** [[ml/class-imbalance]] · [[ml/autoencoder]] · [[ml/pca]] · [[ml/svm]] · [[ml/knn]] · [[ml/danh-gia-mo-hinh]] · [[dl/chong-ro-ri-du-lieu]] · [[dl/contrastive-loss]] · [[dl/data-augmentation]] · [[ml/foundation-model]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp ngày 2026-11-29
- Ruff et al. 2018, *Deep One-Class Classification* (ICML) — Deep SVDD, các mẹo chống collapse
- Tack et al. 2020, *CSI: Novelty Detection via Contrastive Learning on Distributionally Shifted Instances* (NeurIPS)
- Bergman, Cohen & Hoshen 2020, *Deep Nearest Neighbor Anomaly Detection* — baseline kNN trên feature pretrain
- Reiss et al. 2021, *PANDA: Adapting Pretrained Features for Anomaly Detection and Segmentation* (CVPR) · Reiss & Hoshen, *Mean-Shifted Contrastive Loss for Anomaly Detection*
- Bardes, Ponce & LeCun 2022, *VICReg* (ICLR) · Zbontar et al. 2021, *Barlow Twins* (ICML)
- Jing et al. 2022, *Understanding Dimensional Collapse in Contrastive Self-supervised Learning* (ICLR)
- Rifai et al. 2011, *Contractive Auto-Encoders* (ICML)
