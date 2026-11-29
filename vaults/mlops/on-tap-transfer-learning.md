---
slug: on-tap-transfer-learning
title: Ôn tập — Transfer Learning & 2 kiểu fine-tuning
vault: mlops
type: concept
branch: F
order: 5
status: learning
tags: [mlops, on-tap, transfer-learning, fine-tuning, freeze, feature-extraction]
prev: [on-tap-hyperparameter]
next: [on-tap-imbalance-anomaly]
related: [tu-ml-den-dl, on-tap-mlp-backprop]
sources: ["ghi chép trên lớp"]
created: 2026-11-29
---

# Ôn tập — Transfer Learning & 2 kiểu fine-tuning

> Tóm tắt 1 câu: **mượn** một model đã train sẵn trên dữ liệu khổng lồ (**source task**), rồi **chỉnh tiếp weight** của nó (**fine-tuning**) cho bài toán của mình (**target task**). Có 2 kiểu: **train lại toàn bộ** layer, hoặc **đóng băng** phần lớn và chỉ train vài layer cuối.

**Ngày tạo:** 2026-11-29
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #5 ← cần [[on-tap-hyperparameter]] · → kế tiếp [[on-tap-imbalance-anomaly]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #transfer-learning #fine-tuning

---

## 💡 Ý chính

**1. Ba khái niệm**

| Khái niệm | Nghĩa | Ví dụ |
|---|---|---|
| **Source task** (bài toán gốc) | Bài toán model đã được train sẵn, trên một tập dữ liệu **lớn, có nhãn** | ResNet train trên ImageNet (khoảng 1,2 triệu ảnh, 1000 loại vật) |
| **Target task** (bài toán đích) | Bài toán mình cần giải | Phân loại ảnh X-quang phổi bệnh / không bệnh, chỉ có 2.000 ảnh |
| **Fine-tuning** | Lấy weight pretrained rồi **chỉnh tiếp** cho target task | Thay lớp output 1000 lớp bằng 2 lớp, train tiếp trên ảnh X-quang |

**2. Vì sao dùng lại được?**

Trong CNN, **layer đầu** học thứ **chung** (cạnh, góc, màu, texture), ảnh nào cũng có. Chỉ **layer cuối** mới học thứ **riêng** của bài toán ("đây là con mèo"). Nên phần đầu là một bộ **auto feature extraction** dùng lại được, đúng với ý ở [[tu-ml-den-dl]].

**3. Hai kiểu fine-tuning**

```
[Conv1][Conv2][Conv3][Conv4] [FC mới]
  ❄️     ❄️     ❄️     🔥      🔥     ← Cách 2: chỉ train phần 🔥
  🔥     🔥     🔥     🔥      🔥     ← Cách 1: train hết
```

| | **Cách 1: Full fine-tuning** | **Cách 2: Freeze + mở vài layer cuối** |
|---|---|---|
| Làm gì | Mở khóa **toàn bộ**, mọi weight đều được cập nhật, nhưng **bắt đầu từ weight pretrained** chứ không phải số ngẫu nhiên | Layer đầu giữ nguyên (`requires_grad = False`), chỉ train vài layer cuối + lớp output mới |
| Dùng khi | **Nhiều data**, hoặc data **khác xa** source (ví dụ ảnh y tế so với ảnh đời thường) | **Ít data**, và data **giống** source |
| Ưu | Thích nghi tốt nhất | Nhanh, nhẹ, ít overfit |
| Nhược | Tốn tài nguyên, dễ overfit nếu ít data | Kém linh hoạt nếu data khác xa |

**Trường hợp đặc biệt** của cách 2: đóng băng **toàn bộ** backbone, chỉ train lớp output mới. Cách này gọi là **feature extraction**.

**4. Mẹo chọn nhanh**

| | Data giống source | Data khác source |
|---|---|---|
| **Ít data** | Freeze gần hết, chỉ train lớp cuối | Freeze ít hơn, mở thêm vài layer |
| **Nhiều data** | Mở vài layer cuối | Train toàn bộ (cách 1) |

"Mở bao nhiêu layer" chính là một **hyperparameter** phải dò trên tập validation ([[on-tap-hyperparameter]]).

## 🧩 Trực giác / Ví dụ

- **Đầu bếp:** một người đã giỏi nấu món Âu, muốn nấu món Việt thì không cần học lại từ cách cầm dao. Chỉ học thêm phần gia vị và cách nêm riêng. Kỹ năng dao thớt là layer đầu (freeze), cách nêm là layer cuối (train).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **Full fine-tuning với learning rate lớn.** Model sẽ "quên" hết những gì đã học từ source, gọi là **catastrophic forgetting**. Phải dùng learning rate **nhỏ**, có khi cho layer đầu nhỏ hơn layer cuối (*discriminative learning rate*).
- Nghĩ "full fine-tuning = train từ đầu". Không: train từ đầu là khởi tạo **ngẫu nhiên**, còn fine-tuning khởi tạo bằng **weight pretrained**.
- Quên **tiền xử lý giống source**: input phải cùng kích thước và cùng cách chuẩn hoá (mean/std của ImageNet) với lúc pretrain.

## 🏭 Góc MLOps

Transfer learning là lý do thực tế ít ai train từ đầu: tiết kiệm data, GPU và thời gian. Khi đưa vào production, phải ghi lại **model gốc + version weight pretrained** cùng với code fine-tune, vì đổi weight gốc là ra model khác.

---

## 🔗 Liên kết
- **Tiền đề:** [[on-tap-hyperparameter]] · [[tu-ml-den-dl]]
- **Liên quan:** [[on-tap-mlp-backprop]] (transfer learning là một cách chữa overfit khi ít data)
- **Liên môn:** [[dl/transfer-learning]] · [[ml/fine-tuning]] · [[dl/pretrained-embedding]] · [[dl/resnet]] · [[dl/filter-va-feature-map]] · [[ml/overfitting]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp (`D:\MSA-FPT\MLOps\note.md`)
