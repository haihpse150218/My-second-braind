---
slug: googlenet
title: GoogLeNet / Inception (2014)
vault: dl
type: concept
branch: B
order: 11
status: learning
tags: [dl, cnn, kien-truc]
prev: [vgg]
next: [resnet]
related: [flatten-vs-gap, phep-tich-chap]
created: 2026-11-28
---

# GoogLeNet / Inception (2014)

> Tóm tắt 1 câu: thay vì phải **chọn** dùng filter 1×1, 3×3 hay 5×5, mỗi khối **Inception** chạy **cả bốn nhánh song song** rồi ghép kết quả lại. Nhờ **conv 1×1 nén kênh** trước mỗi phép tính đắt, mạng sâu 22 tầng mà chỉ có **~5–7M tham số**, ít hơn AlexNet khoảng 10 lần và VGG khoảng 20 lần.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh B · #11 ← cần [[vgg]] · → kế tiếp [[resnet]]
**Chủ đề cha:** [[SECOND_BRAIN_DL]]
**Tags:** #dl #cnn #kien-truc

---

## 💡 Ý chính

**Bài toán nó giải:** cùng năm 2014, [[vgg]] đi theo hướng "cứ xếp 3×3 cho sâu" và phình tới 138M tham số. GoogLeNet hỏi: **làm sao sâu hơn và rộng hơn mà không tốn thêm tính toán?**

**Khối Inception: 4 nhánh song song, ghép theo chiều kênh**

```
                      input (H×W×C)
       ┌──────────┬──────────┼───────────┬──────────────┐
     1×1 conv   1×1 conv   1×1 conv    3×3 max-pool
       │          │          │            │
       │        3×3 conv   5×5 conv     1×1 conv
       └──────────┴──────────┴────────────┘
                 concat theo kênh (H×W×ΣC)
```

- Nhánh 1×1 nhìn **chi tiết nhỏ**, nhánh 3×3 và 5×5 nhìn **vùng lớn dần**, nhánh pool giữ **đặc trưng nổi bật**. Mạng **tự học** nên tin nhánh nào cho từng vị trí, không cần người chọn kích thước kernel.
- Tất cả các nhánh giữ nguyên H×W (dùng padding phù hợp) nên ghép được theo chiều kênh.

**Ba mẹo làm nó nhẹ và train được:**

| Mẹo | Làm gì |
|---|---|
| **Conv 1×1 "bottleneck"** | Nén số kênh **trước** khi đưa vào 3×3 và 5×5, nên giảm chi phí khoảng 10 lần (ví dụ ở dưới) |
| **GAP thay FC** | Global Average Pooling ở cuối thay cho khối FC khổng lồ, bỏ được phần tham số làm VGG phình ([[flatten-vs-gap]]) |
| **2 auxiliary classifier** | Hai nhánh phân loại phụ gắn ở giữa mạng, loss nhân 0,3 rồi cộng vào loss chính, giúp gradient chảy về các tầng đầu (lúc đó **chưa có** BatchNorm và skip connection). **Bỏ đi khi suy luận** |

## 🔢 Vì sao conv 1×1 tiết kiệm (ví dụ kinh điển)

Input `28×28×192`, cần output `28×28×32` bằng conv 5×5:

| Cách | Số phép nhân |
|---|---|
| 5×5 trực tiếp | $28·28·32 · (5·5·192) ≈$ **120 triệu** |
| 1×1 nén về 16 kênh, rồi mới 5×5 | $28·28·16·192 + 28·28·32·(5·5·16) ≈ 2{,}4 + 10{,}0 ≈$ **12,4 triệu** |

→ **ít hơn khoảng 10 lần**, mà output cùng kích thước. Conv 1×1 = một **MLP nhỏ áp lên từng pixel theo chiều kênh**: nó trộn và nén thông tin giữa các kênh, không đụng tới không gian (ý tưởng từ *Network in Network*, 2013).

## ⚙️ Kết quả & hậu duệ

- **Vô địch ILSVRC 2014** (phân loại), top-5 error **6,67%**. VGG về nhì.
- Tên **GoogLeNet** là để tri ân **LeNet** ([[lenet]]). **Inception** là tên của khối, lấy từ meme phim *Inception*: "we need to go deeper".
- Các phiên bản sau: **Inception v2/v3** (thêm BatchNorm, tách 5×5 thành hai lớp 3×3, tách n×n thành 1×n + n×1) · **v4 / Inception-ResNet** (ghép với skip connection của [[resnet]]) · **Xception** (đẩy ý tưởng tới cực hạn bằng depthwise separable conv, tiền thân của MobileNet).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- "Inception rộng nên nặng": **ngược lại**, nhờ conv 1×1 nó **nhẹ hơn VGG khoảng 20 lần**. Rộng ở đây là rộng về **số nhánh**, không phải về tham số.
- Auxiliary classifier **không** dùng để dự đoán. Nó chỉ phụ trợ lúc train, và về sau chính tác giả thấy tác dụng nhỏ hơn dự kiến (paper v3 dùng nó chủ yếu như một bộ regularizer).
- Kiến trúc phức tạp, khó sửa tay, nên ngày nay khi cần backbone người ta thường chọn [[resnet]] hoặc EfficientNet. Ý tưởng **conv 1×1 nén kênh** thì có mặt ở khắp nơi, kể cả trong bottleneck block của ResNet-50.

---

## 🔗 Liên kết
- **Tiền đề:** [[vgg]] · [[phep-tich-chap]] · [[filter-va-feature-map]]
- **Dẫn tới:** [[resnet]]
- **Liên quan tới:** [[flatten-vs-gap]] (GAP thay FC) · [[vanishing-gradient]] (lý do cần auxiliary classifier) · [[pooling]]
- **Liên môn:** [[mlops/tu-ml-den-dl]] (CNN là bộ auto feature extraction)

## 📚 Nguồn
- Szegedy et al., *Going Deeper with Convolutions*, CVPR 2015 (arXiv 2014)
- Lin et al., *Network in Network*, 2013 (conv 1×1)
