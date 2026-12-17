---
slug: vit
title: Vision Transformer (ViT) — ảnh là một chuỗi patch
vault: dl
type: concept
branch: H
order: 12
status: learning
tags: [dl, transformer, vit, vision, fine-tuning, inductive-bias]
prev: [transformer-block, transformer-encoder-vs-decoder, phep-tich-chap]
next: []
related: [bert, positional-encoding, multi-head-attention, transfer-learning, data-augmentation]
sources: ["Dosovitskiy et al. 2021 — ViT", "Touvron et al. 2021 — DeiT", "Raghu et al. 2021 — Do ViTs See Like CNNs?", "Liu et al. 2021 — Swin", "He et al. 2022 — MAE"]
created: 2026-12-17
---

# Vision Transformer (ViT) — ảnh là một chuỗi patch

> Tóm tắt 1 câu: Cắt ảnh thành các **patch** 16×16, coi mỗi patch là **một token** như một từ trong câu, rồi đưa nguyên chuỗi đó vào **Transformer encoder** giống [[bert]]. Không có conv nhìn cục bộ nên ViT phải **tự học** cấu trúc không gian từ data, vì vậy cần **pretrain rất lớn** mới thắng CNN.

**Ngày tạo:** 2026-12-17
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh H · #12 ← cần [[transformer-block]] · [[transformer-encoder-vs-decoder]] · [[phep-tich-chap]] (để so sánh)
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #transformer #vit

---

## 🔢 Pipeline từ ảnh tới nhãn

```
Ảnh 224×224×3
  │  cắt thành lưới 14×14 = 196 patch, mỗi patch 16×16×3 = 768 số
  ▼
Patch embedding: Linear 768 → D            (thực chất là Conv kernel=16, stride=16)
  │  thêm 1 token [CLS] học được ở đầu chuỗi  → 197 token
  │  cộng position embedding (học được, 197×D)
  ▼
L × Transformer encoder block               (không mask: mọi patch nhìn mọi patch)
  │  mỗi block: LN → Multi-head Self-Attn → +skip → LN → MLP(GELU) → +skip
  ▼
Lấy vector của [CLS] → LayerNorm → Linear → softmax → nhãn
```

- **Số token** `N = (H/P) × (W/P)`. `P` là kích thước patch, chính là con số sau dấu `/` trong tên model: `ViT-B/16` nghĩa là patch 16.
- ViT dùng **Pre-LN** (LayerNorm đặt **trước** attention và MLP), khác Transformer gốc đặt sau ([[transformer-block]]). Pre-LN giúp mạng sâu train ổn định hơn.
- `[CLS]` mượn đúng ý của [[bert]]: một token không ứng với patch nào, đi qua các tầng để **gom thông tin cả ảnh**, cuối cùng dùng để phân loại. Một số bản thay bằng **trung bình mọi token** (global average pooling).
- Position embedding là **1D, học được**. Model không được dạy patch nào nằm cạnh patch nào, nhưng sau khi train, embedding của các patch gần nhau tự trở nên giống nhau: model **tự học ra lưới 2D** ([[positional-encoding]]).

**Các cỡ chuẩn**

| Model | Số block `L` | `D` | Số head | Tham số |
|---|---|---|---|---|
| ViT-B/16 | 12 | 768 | 12 | ~86M |
| ViT-L/16 | 24 | 1024 | 16 | ~307M |
| ViT-H/14 | 32 | 1280 | 16 | ~632M |

## 💡 Vì sao ViT cần nhiều data hơn CNN

CNN có **hai giả định cài sẵn**: nhìn cục bộ và dùng chung trọng số ([[phep-tich-chap]]). ViT gần như bỏ hết, chỉ giữ việc cắt patch. Giả định đúng thì **thay được cho data**. Bỏ giả định thì model linh hoạt hơn nhưng phải học nhiều hơn.

| Pretrain trên | Kết quả trong bài ViT gốc |
|---|---|
| ImageNet-1k (~1,3M ảnh) | **Thua** ResNet cùng cỡ |
| ImageNet-21k (~14M ảnh) | Ngang ResNet |
| JFT-300M (~300M ảnh) | **Vượt** ResNet, mà tốn ít compute hơn để đạt cùng độ chính xác |

**Nhưng không phải bắt buộc phải có data khổng lồ.** DeiT (2021) train ViT chỉ trên ImageNet-1k vẫn ngang CNN, nhờ augmentation và regularization rất mạnh (RandAugment, Mixup, CutMix, stochastic depth) cộng **distillation** từ một CNN teacher ([[ml/knowledge-distillation]]). Tức là data thiếu thì bù bằng augmentation và bằng giả định "mượn" từ CNN.

## 🧩 ViT "nhìn" khác CNN thế nào

| | **CNN** | **ViT** |
|---|---|---|
| Phạm vi nhìn ở tầng đầu | Vài pixel, mở rộng dần theo độ sâu | Có head nhìn **cả ảnh** ngay tầng đầu, có head nhìn gần |
| Thứ bậc đặc trưng | Rõ: cạnh → bộ phận → vật thể | Kém rõ hơn; biểu diễn **giống nhau hơn** giữa các tầng (Raghu 2021) |
| Độ phân giải bên trong | Teo dần (stride, pooling) | **Giữ nguyên** số token suốt mạng |
| Dựa vào gì để nhận dạng | Thiên về **texture** | Thiên về **hình dạng** hơn một chút, bền hơn với một số kiểu nhiễu |
| Chi phí | Tuyến tính theo số pixel | Attention tăng theo **N²**: patch 16 → 8 thì N ×4, attention ×16 |

Trong bài ViT gốc, khoảng cách attention trung bình tăng dần theo độ sâu: ở tầng đầu một số head đã nhìn xa, số khác nhìn rất gần, **gần giống conv**. Tức là ViT tự học lại một phần giả định cục bộ, nếu đủ data.

## ⚙️ Họ hàng cần biết

| Model | Đổi gì so với ViT | Dùng khi |
|---|---|---|
| **DeiT** | Công thức train + distillation token | Chỉ có ImageNet-1k |
| **Swin** | Attention trong **cửa sổ** nhỏ, dịch cửa sổ xen kẽ, gộp patch dần thành **kim tự tháp** như CNN → chi phí tuyến tính | Ảnh lớn, detection, segmentation |
| **Hybrid** | Dùng CNN làm phần đầu, ViT ở sau | Muốn lấy lại giả định cục bộ |
| **MAE** | Pretrain tự giám sát: che **75%** patch, dạy model vẽ lại pixel | Ít nhãn, nhiều ảnh thô |
| **DINO / DINOv2** | Pretrain tự giám sát bằng self-distillation | Lấy feature tốt cho mọi bài, linear probe rất mạnh |
| **CLIP** (image encoder) | Pretrain contrastive ảnh ↔ câu chữ ([[contrastive-loss]]) | Zero-shot, tìm ảnh bằng chữ |
| **DETR / RT-DETR** | Encoder–decoder Transformer cho **detection**, bỏ anchor và NMS | Detection kiểu end-to-end |

Phần pretrain tự giám sát là lý do ViT thành **model nền** cho ảnh ([[ml/foundation-model]]).

## 🏭 Fine-tune ViT

**Các mức, từ nhẹ tới nặng**

1. **Linear probing**: đóng băng toàn bộ, chỉ train head mới. Rất mạnh với DINOv2, CLIP. Yếu với MAE (feature của MAE cần fine-tune mới phát huy).
2. **PEFT**: đóng băng model, chỉ thêm và train vài tham số nhỏ: **LoRA** (ma trận hạng thấp cắm vào attention), **VPT** (thêm vài token prompt học được). Model lớn mà GPU nhỏ thì dùng cách này.
3. **Mở vài block cuối**: đóng băng `patch_embed` + các block đầu, train các block cuối + head.
4. **Full fine-tune** với **layer-wise learning rate decay**: block càng gần input thì lr càng nhỏ (mỗi tầng nhân thêm một hệ số khoảng 0,65–0,75). Đây là mặc định của BEiT, MAE.

**Khác fine-tune CNN ở đâu** (so với [[transfer-learning]] và [[mlops/on-tap-transfer-learning]])

- Điểm cắt freeze là **số block**, không có backbone / neck / head kiểu YOLO.
- Thứ bậc chung → riêng kém rõ, nên "freeze nửa đầu" không chắc an toàn như CNN. **Giảm lr dần theo tầng** thường tốt hơn đóng băng cứng.
- **Fine-tune ở độ phân giải cao hơn** lúc pretrain (224 → 384) thường tăng điểm. Giữ nguyên patch 16 thì số token tăng, nên position embedding phải được **nội suy 2D** cho lưới mới.
- Optimizer: thực tế hiện nay dùng **AdamW** + warmup + cosine decay, lr nhỏ ([[gradient-descent-dl]]). Bài ViT gốc thì fine-tune bằng SGD momentum.
- Với **ít data mà không có checkpoint ViT pretrain tốt**, CNN thường thắng.

**Code mẫu (timm)**

```python
import timm

model = timm.create_model("vit_base_patch16_224", pretrained=True, num_classes=12)

# Đóng băng hết, rồi mở 2 block cuối + norm + head
for p in model.parameters():
    p.requires_grad = False
for blk in model.blocks[-2:]:
    for p in blk.parameters():
        p.requires_grad = True
for p in list(model.norm.parameters()) + list(model.head.parameters()):
    p.requires_grad = True

# Tiền xử lý PHẢI đúng mean/std và size của checkpoint
cfg = timm.data.resolve_data_config({}, model=model)
transform = timm.data.create_transform(**cfg, is_training=True)
```

Các phần của ViT trong timm: `patch_embed` → `cls_token`, `pos_embed` → `blocks[0..L-1]` → `norm` → `head`.

## 🔄 ViT cũng không bất biến với phép xoay

Position embedding gắn với vị trí cố định trong lưới. Xoay ảnh thì patch nào ở đâu đổi hết, và nội dung trong từng patch cũng xoay. Nên vẫn phải dạy bằng [[data-augmentation]], giống CNN.

## ⚠️ Lỗi thường gặp

- **Train ViT từ đầu trên vài nghìn ảnh.** Gần như chắc chắn thua CNN. Luôn bắt đầu từ checkpoint pretrain.
- **Sai mean/std**: mỗi checkpoint có chuẩn hoá riêng (có bản dùng mean = std = 0,5, có bản dùng chuẩn ImageNet). Lấy từ config của checkpoint, đừng tự đoán.
- **Đổi kích thước ảnh mà quên nội suy position embedding.** Shape không khớp, hoặc khớp nhưng sai vị trí. Trong timm truyền `img_size=` lúc tạo model để nó tự nội suy.
- **lr lớn khi full fine-tune** → catastrophic forgetting, còn nặng hơn CNN vì ViT ít giả định giữ lại.
- **Coi attention map là lời giải thích đáng tin.** Attention map (và attention rollout) cho trực giác, nhưng không đảm bảo đó là lý do model quyết định ([[ml/explainable-ai]]).
- Nghĩ ViT "nhìn toàn cục" thì luôn tốt hơn. Với ảnh lớn, N² làm chi phí bùng nổ; khi đó dùng Swin hoặc CNN.

---

## 🔗 Liên kết
- **Tiền đề:** [[transformer-block]] · [[transformer-encoder-vs-decoder]] · [[multi-head-attention]] · [[positional-encoding]]
- **So sánh:** [[phep-tich-chap]] (giả định cục bộ của CNN) · [[bert]] (cùng kiểu encoder + `[CLS]`)
- **Liên quan:** [[transfer-learning]] · [[data-augmentation]] · [[contrastive-loss]] · [[show-attend-tell]]
- **Liên môn:** [[mlops/on-tap-transfer-learning]] · [[ml/foundation-model]] · [[ml/knowledge-distillation]] · [[ml/explainable-ai]] · [[ml/fine-tuning]]

## 📚 Nguồn
- Dosovitskiy et al. 2021, *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale* (ICLR)
- Touvron et al. 2021, *Training data-efficient image transformers & distillation through attention* (ICML) — DeiT
- Raghu et al. 2021, *Do Vision Transformers See Like Convolutional Neural Networks?* (NeurIPS)
- Liu et al. 2021, *Swin Transformer: Hierarchical Vision Transformer using Shifted Windows* (ICCV)
- He et al. 2022, *Masked Autoencoders Are Scalable Vision Learners* (CVPR) — MAE
- Oquab et al. 2023, *DINOv2* · Radford et al. 2021, *CLIP* · Carion et al. 2020, *DETR*
