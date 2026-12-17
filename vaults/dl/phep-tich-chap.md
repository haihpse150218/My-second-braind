---
slug: phep-tich-chap
title: Phép tích chập (Convolution)
vault: dl
type: concept
branch: B
order: 2
status: done
tags: [dl, cnn, convolution, inductive-bias, vit, fine-tuning]
prev: [vi-sao-can-cnn]
next: [filter-va-feature-map]
related: [transfer-learning, data-augmentation, vit, transformer-block, googlenet]
sources: ["Dosovitskiy et al. 2021 — ViT", "Raghu et al. 2021 — Do Vision Transformers See Like CNNs?", "Cohen & Welling 2016 — Group Equivariant CNNs"]
created: 2026-08-02
updated: 2026-12-17
---

# Phép tích chập (Convolution)

> Tóm tắt 1 câu: Trượt một cửa sổ nhỏ khắp ảnh, mỗi vị trí làm **nhân từng phần tử rồi cộng lại** thành 1 số. Hai giả định cài sẵn trong phép này (**nhìn cục bộ** + **dùng chung trọng số**) là lý do CNN học tốt với ít data, và cũng là chỗ khác nhau cốt lõi với ViT.

**Ngày tạo:** 2026-08-02 · **Cập nhật:** 2026-12-17
**Trạng thái:** ✅ Đã nắm
**📖 Lộ trình:** Nhánh B · #2 ← cần [[vi-sao-can-cnn]] · → kế tiếp [[filter-va-feature-map]]
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #cnn

---

## 🧩 Trực giác

Filter là một **kính lúp nhỏ** (ví dụ 3×3) chuyên tìm một nét, chẳng hạn cạnh dọc. Đặt lên góc ảnh, xem vùng dưới kính giống cạnh dọc tới đâu, ghi ra 1 số. Trượt sang phải, ghi tiếp, đến hết ảnh. Tập các số ghi được là **feature map**: cạnh dọc xuất hiện mạnh ở đâu.

## 🔢 Cơ chế 1 bước conv

```
1. Đặt filter (kernel) lên một vùng của ảnh
2. Nhân từng phần tử tương ứng
3. Cộng tất cả lại + bias  →  1 số duy nhất
4. Trượt sang vị trí kế tiếp, lặp lại
```

$$y(i,j) = \sum_m \sum_n x(i+m,\, j+n)\, w(m,n) + b$$

Vùng ảnh khớp với hình dạng filter thì tổng ra **lớn** (kích hoạt mạnh). Không khớp thì gần 0 hoặc âm.

⚠️ Công thức trên **không lật kernel**, nên đúng ra là **tương quan chéo** (cross-correlation), không phải tích chập theo nghĩa DSP ([[dsp/tich-chap]]). Deep learning vẫn gọi là "convolution". Không sao, vì filter là thứ được **học**: lật hay không thì model cũng tự học ra bản tương ứng.

## 🔢 Ảnh nhiều kênh và số tham số

Ảnh màu có 3 kênh (RGB) nên filter thật ra là **khối** `C_in × k × k`, nhân và cộng trên **cả 3 kênh** để ra 1 số. Một tầng có `C_out` filter thì ra `C_out` feature map.

```
Số tham số = C_out × (C_in × k × k + 1)
```

Ví dụ: tầng 3×3, 64 → 128 kênh: `128 × (64×9 + 1)` ≈ **74K** tham số, **không phụ thuộc kích thước ảnh**. Dense nối ảnh 224×224×3 tới chỉ 128 neuron đã cần ~19 triệu ([[vi-sao-can-cnn]]).

**Conv 1×1** chỉ trộn các kênh tại từng pixel, không nhìn hàng xóm. Dùng để **nén/nở số kênh** cho rẻ (xem [[googlenet]]).

## 💡 Hai giả định cài sẵn (inductive bias)

| Giả định | Nghĩa | Được gì |
|---|---|---|
| **Cục bộ** (locality) | Pixel chỉ liên quan mạnh tới **hàng xóm gần**, nên filter chỉ nhìn vùng nhỏ | Ít tham số; cạnh, góc là thứ cục bộ |
| **Dùng chung trọng số** (weight sharing) | **Cùng một filter** trượt khắp ảnh: cạnh dọc ở góc trái hay góc phải đều là cạnh dọc | Ít tham số hơn nữa, và được tính chất dưới |

Hệ quả: conv **đẳng biến với tịnh tiến** (translation equivariance). Vật dịch đi bao nhiêu thì feature map dịch theo bấy nhiêu. Thêm [[pooling]] thì gần như **bất biến** với dịch chuyển nhỏ.

Muốn nhìn rộng thì **xếp chồng** nhiều tầng: 2 tầng 3×3 có receptive field 5×5 mà ít tham số hơn một tầng 5×5 (`2×9 = 18` so với `25`), lại thêm một lần phi tuyến (xem [[filter-va-feature-map]], [[vgg]]).

## 🔄 Conv KHÔNG bất biến với phép xoay

- Xoay ảnh thì 8 ô quanh tâm trong cửa sổ 3×3 **đổi chỗ cho nhau** (trên thành phải, chéo thành ngang). Filter tìm cạnh dọc sẽ **không** nhận ra cạnh đó khi nó nghiêng 45°.
- Chỉ có **ô giữa đứng yên**, vì nó là tâm xoay. Tương tự với cả ảnh: xoay quanh tâm thì pixel ở giữa **dịch ít nhất**, pixel càng xa tâm càng dịch nhiều và càng dễ bị cắt khỏi khung.
- Một filter muốn tự bất biến với xoay thì phải **đối xứng tròn** (mọi ô cách tâm như nhau có cùng trọng số), mà như vậy thì **mất khả năng phân biệt hướng** của cạnh.
- Nên trong thực tế model **học nhiều filter cho nhiều hướng**, và [[data-augmentation]] xoay là cách đưa các hướng đó vào data. Muốn cài sẵn bất biến xoay vào kiến trúc thì có hướng nghiên cứu riêng (*group equivariant CNN*).

## ⚖️ So với fine-tune ảnh bằng Transformer (ViT)

**ViT** ([[vit]]) cắt ảnh thành các **patch** 16×16, mỗi patch thành một vector (bước này thực chất là một conv với kernel = stride = 16), cộng **position embedding**, rồi cho qua các [[transformer-block]]. Từ tầng đầu, **mỗi patch đã nhìn được mọi patch khác** qua self-attention ([[attention-qkv]]).

| | **CNN** | **ViT** |
|---|---|---|
| Giả định cài sẵn | Mạnh: cục bộ + dùng chung trọng số | Yếu: chỉ có cắt patch; quan hệ không gian phải **tự học** từ data |
| Phạm vi nhìn | Cục bộ, mở rộng dần theo độ sâu | **Toàn cục** ngay từ tầng đầu |
| Data cần để pretrain | Ít hơn. ImageNet-1k (1,2M ảnh) là đủ | Nhiều hơn hẳn. Bài ViT gốc: chỉ train trên ImageNet-1k thì **thua ResNet**, phải pretrain trên ImageNet-21k hoặc JFT-300M mới vượt |
| Thứ bậc "chung → riêng" | Rõ: tầng nông học cạnh, góc | **Kém rõ hơn**: ngay tầng đầu đã có head attention nhìn xa, và đặc trưng giống nhau hơn giữa các tầng (Raghu 2021) |
| Chi phí theo độ phân giải | Tăng tuyến tính theo số pixel | Attention tăng theo **bình phương số patch** → ảnh lớn rất đắt (Swin chia cửa sổ để chữa) |
| Đổi độ phân giải lúc fine-tune | Thoải mái | Số patch đổi nên phải **nội suy position embedding** |

**Fine-tune ViT khác fine-tune CNN ở đâu**

- **Chỗ cắt freeze** không còn là backbone / neck / head mà là **số transformer block** (ViT-B có 12 block). Vì thứ bậc chung → riêng kém rõ, "freeze nửa đầu" không chắc an toàn như với CNN. Thường dùng **layer-wise learning rate decay**: block càng gần input thì learning rate càng nhỏ, thay vì đóng băng cứng.
- **Head**: thay lớp Linear trên token `[CLS]` (hoặc trên trung bình các token).
- **Optimizer**: gần như luôn **AdamW** + warmup + learning rate nhỏ ([[gradient-descent-dl]]).
- **Model lớn quá** thì không fine-tune toàn bộ mà dùng **linear probing** (chỉ train head) hoặc PEFT như **LoRA** (thêm ma trận nhỏ vào attention, đóng băng phần còn lại). Với model nền mạnh (DINOv2, CLIP), chỉ linear probing thôi đã rất tốt ([[ml/foundation-model]]).
- **Ít data mà không có ViT pretrain tốt** thì CNN thường thắng, đúng vì giả định cài sẵn thay cho data.
- ViT **cũng không bất biến với phép xoay** (position embedding gắn với vị trí cố định), nên vẫn cần augmentation.

**Áp vào detection:** YOLO là CNN (có neck FPN/PAN). Phía Transformer có DETR, RT-DETR, thường cần nhiều data và train lâu hơn. Với ~10K ảnh trở lên mà cần chạy realtime thì CNN như YOLO vẫn là lựa chọn mặc định an toàn.

## ⚙️ Quy ước thực chiến

- Filter **3×3**, nhân đôi số filter mỗi block: `32 → 64 → 128`
- **Filter lẻ** (3, 5, 7) để có tâm rõ ràng — tránh filter lớn
- Thứ tự chuẩn: **`Conv → BN → ReLU`**

## 🔢 Công thức kích thước đầu ra

```
out = ⌊(in − k + 2p) / s⌋ + 1
```
`k` = kernel size · `p` = padding · `s` = stride (chi tiết ở [[stride-padding]])

## ⚠️ Lỗi thường gặp

- ⚠️ **Preprocessing phải đồng nhất CẢ dataset**: cùng kích thước, cùng cách chuẩn hoá.
- **Resize về cùng kích thước** là bắt buộc nếu có FC layer.
- `print(model.summary())` → **đọc cột Output Shape**, kiểm tra shape teo đúng như tính.
- Nghĩ "CNN tự hiểu ảnh xoay". Không: chỉ bất biến với **tịnh tiến**, xoay phải dạy bằng augmentation.
- Nghĩ "ViT luôn mạnh hơn CNN". Chỉ đúng khi có **pretrain trên data rất lớn**. Từ đầu với data vừa phải thì CNN thắng.

## 🏭 Khi fine-tune

**Freeze một tầng conv** nghĩa là khoá cứng các con số trong những filter đó, không cho optimizer sửa. Bạn giữ lại bộ "kính lúp" đã luyện trên ImageNet/COCO. Xem [[transfer-learning]] và [[mlops/on-tap-transfer-learning]].

---

## 🔗 Liên kết
- **Tiền đề:** [[vi-sao-can-cnn]]
- **Dẫn tới:** [[filter-va-feature-map]] · [[stride-padding]]
- **Liên quan:** [[pooling]] · [[data-augmentation]] · [[googlenet]] · [[transfer-learning]] · [[vit]] · [[transformer-block]] · [[attention-qkv]]
- **Liên môn:** [[dsp/tich-chap]] · [[mlops/on-tap-transfer-learning]] · [[ml/foundation-model]]

## 📚 Nguồn
- Ghi chép môn Deep Learning (nhánh B)
- Dosovitskiy et al. 2021, *An Image is Worth 16x16 Words* (ICLR) — ViT, cần pretrain lớn, nội suy position embedding
- Raghu et al. 2021, *Do Vision Transformers See Like Convolutional Neural Networks?* (NeurIPS)
- Cohen & Welling 2016, *Group Equivariant Convolutional Networks* (ICML)
