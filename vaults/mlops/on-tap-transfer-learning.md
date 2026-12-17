---
slug: on-tap-transfer-learning
title: Ôn tập — Transfer Learning & 2 kiểu fine-tuning
vault: mlops
type: concept
branch: F
order: 5
status: learning
tags: [mlops, on-tap, transfer-learning, fine-tuning, freeze, feature-extraction, yolo]
prev: [on-tap-hyperparameter]
next: [on-tap-imbalance-anomaly]
related: [tu-ml-den-dl, on-tap-mlp-backprop]
sources: ["ghi chép trên lớp", "Yosinski et al. 2014", "Zeiler & Fergus 2013", "CS231n — Transfer Learning"]
created: 2026-11-29
updated: 2026-12-17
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

Đằng sau câu đó là **3 giả định** ngầm:

| Giả định | Bằng chứng | Khi nào sai |
|---|---|---|
| Đặc trưng đi từ **chung → riêng** theo độ sâu (cạnh → bộ phận → vật thể) | Filter layer 1 của AlexNet giống bộ lọc Gabor; Zeiler & Fergus 2013 vẽ ra đúng thứ bậc này; Yosinski 2014: layer đầu gần như giống nhau dù train trên dataset nào | CNN train trên ImageNet dựa nhiều vào **texture** hơn hình dạng (Geirhos 2019), nên domain mà texture mang nghĩa khác thì layer "chung" cũng hết chung |
| Data gốc **đủ đa dạng** để phủ được ảnh mới | ImageNet/COCO rất đa dạng với ảnh đời thường | Ảnh X-quang (ảnh xám), vệ tinh, spectrogram: thống kê cấp thấp đã khác, cả thống kê BatchNorm cũng lệch |
| Ranh giới **chung \| riêng** nằm ở chỗ hết backbone | Chỉ là quy ước cho tiện | Thật ra **không có vạch cắt**, độ "riêng" tăng dần. Cắt ở giữa mạng còn có thể hỏng vì các layer kề nhau đã học để khớp nhau (*co-adaptation*, Yosinski 2014) |

**Model detection** (YOLO, Faster R-CNN) có thêm **neck** (FPN/PAN) nằm giữa backbone và head. Neck trộn feature map ở nhiều tỷ lệ để bắt được cả vật nhỏ lẫn vật to. Model phân loại (ResNet, ViT) chỉ có backbone → head. LLM gọi là body → head.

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
| **Ít data** | Freeze gần hết, chỉ train lớp cuối | ⚠️ **Ô khó nhất**, xem dưới |
| **Nhiều data** | Mở vài layer cuối | Train toàn bộ (cách 1) |

**Ô "ít data + khác source"** bị kẹt giữa hai lực: data khác nên phải chỉnh layer, nhưng data ít nên chỉnh nhiều thì overfit. Có 2 hướng, phải thử cả hai:

- **Hướng A — mở thêm vài layer** (freeze ít hơn) với learning rate nhỏ. Rủi ro: overfit.
- **Hướng B — cắt bớt layer sâu** (CS231n): bỏ phần cuối backbone vì nó đã quá riêng cho bài gốc, chỉ lấy đặc trưng từ layer **nông** (thứ còn chung), rồi train một bộ phân loại nhỏ ở trên. Ít tham số phải học nên ít overfit hơn.

"Mở bao nhiêu layer" (hay "cắt ở đâu") chính là một **hyperparameter** phải dò trên tập validation ([[on-tap-hyperparameter]]):

- Val tụt trong khi train loss vẫn giảm → **overfit** → freeze nhiều hơn.
- Cả train lẫn val đều thấp → **underfit** → mở thêm layer.

**5. Áp vào YOLO (Ultralytics)**

- **Đừng đoán index layer.** In ra cấu trúc thật rồi mới chọn điểm cắt:
  ```python
  from ultralytics import YOLO
  model = YOLO("yolo26n.pt")
  for i, m in enumerate(model.model.model):
      print(i, m.__class__.__name__)
  ```
  Ví dụ ở YOLO11, backbone kéo dài tới **layer 10** (9 = SPPF, 10 = C2PSA), nên `freeze=10` (đóng băng 0–9) **vẫn để layer 10 được train**.
- `freeze=n` đóng băng layer `0` → `n-1`. Cũng nhận list index hoặc tên module. `freeze=None` là mở hết.
- **Detect head luôn phải train lại** khi số class khác bài gốc (COCO có 80 class).
- Muốn tự đặt `lr0` thì phải khai báo rõ `optimizer` (`"AdamW"`, `"SGD"`). Để `optimizer="auto"` thì YOLO **bỏ qua** `lr0` của mình.
- **Two-stage** là cách an toàn khi chưa biết chọn gì: stage 1 đóng băng backbone vài chục epoch để head mới ổn định, stage 2 load `best.pt` rồi mở hết với `lr0` nhỏ. Stage 2 mà val tụt thì quay về `best.pt` của stage 1.

## 🧩 Trực giác / Ví dụ

- **Đầu bếp:** một người đã giỏi nấu món Âu, muốn nấu món Việt thì không cần học lại từ cách cầm dao. Chỉ học thêm phần gia vị và cách nêm riêng. Kỹ năng dao thớt là layer đầu (freeze), cách nêm là layer cuối (train).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- **Full fine-tuning với learning rate lớn.** Model sẽ "quên" hết những gì đã học từ source, gọi là **catastrophic forgetting**. Phải dùng learning rate **nhỏ**, có khi cho layer đầu nhỏ hơn layer cuối (*discriminative learning rate*).
- Nghĩ "full fine-tuning = train từ đầu". Không: train từ đầu là khởi tạo **ngẫu nhiên**, còn fine-tuning khởi tạo bằng **weight pretrained**.
- Quên **tiền xử lý giống source**: input phải cùng kích thước và cùng cách chuẩn hoá (mean/std của ImageNet) với lúc pretrain.
- Coi **"hết backbone" là ranh giới thật** giữa đặc trưng chung và riêng. `freeze=10` chỉ là điểm cắt theo quy ước của file cấu hình model. Ranh giới thật phải dò bằng validation.
- Nghĩ "ít data + khác source thì cứ mở thêm layer". Mở thêm là thêm tham số phải học từ ít data, dễ overfit. Cắt bớt layer sâu cũng là một lựa chọn.

## 🏭 Góc MLOps

Transfer learning là lý do thực tế ít ai train từ đầu: tiết kiệm data, GPU và thời gian. Khi đưa vào production, phải ghi lại **model gốc + version weight pretrained** cùng với code fine-tune, vì đổi weight gốc là ra model khác.

---

## 🔗 Liên kết
- **Tiền đề:** [[on-tap-hyperparameter]] · [[tu-ml-den-dl]]
- **Liên quan:** [[on-tap-mlp-backprop]] (transfer learning là một cách chữa overfit khi ít data)
- **Liên môn:** [[dl/transfer-learning]] · [[ml/fine-tuning]] · [[dl/pretrained-embedding]] · [[dl/resnet]] · [[dl/filter-va-feature-map]] · [[ml/overfitting]]

## 📚 Nguồn
- Ghi chép ôn tập trên lớp (`D:\MSA-FPT\MLOps\note.md`)
- Yosinski et al. 2014, *How transferable are features in deep neural networks?* (NeurIPS)
- Zeiler & Fergus 2013, *Visualizing and Understanding Convolutional Networks*
- Geirhos et al. 2019, *ImageNet-trained CNNs are biased towards texture* (ICLR)
- CS231n — Transfer Learning (mục "When and how to fine-tune?")
- Ultralytics docs — tham số `freeze`, `optimizer`, `lr0` khi train
