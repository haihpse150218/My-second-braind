---
slug: tu-ml-den-dl
title: Ôn tập — từ rule → ML → DL (auto feature extraction + task adaptation)
vault: mlops
type: concept
branch: F
order: 1
status: learning
tags: [mlops, on-tap, deep-learning, feature]
prev: []
next: []
related: [khi-nao-dung-ml, vai-tro-ds-mle-de]
sources: ["ghi chép trên lớp"]
created: 2026-11-28
---

# Ôn tập — từ rule → ML → DL (auto feature extraction + task adaptation)

> Tóm tắt 1 câu: lập trình truyền thống cần **người viết rule**. ML để máy **tự học rule** nhưng vẫn cần **chuyên gia tự chọn feature**. DL bỏ nốt bước đó: model gồm **phần tự trích đặc trưng** (backbone, ví dụ CNN) và **phần thích ứng với bài toán** (task head).

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #1
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #on-tap #deep-learning #feature

---

## 💡 Ý chính

**Ba thời kỳ: ai làm ra "rules"?**

| | Đầu vào | Ai làm ra rule / feature | Đầu ra |
|---|---|---|---|
| Lập trình truyền thống | Input + **rules** (if/else do người viết) | Người viết **rule** | Output |
| Machine Learning | Input + **output** (dữ liệu có nhãn) | Máy học rule, nhưng **chuyên gia chọn feature** | **Rules** (model) |
| Deep Learning | Input thô + output | Máy học **cả feature lẫn rule** | Model end-to-end |

Sau khi có model, ta dùng nó: `Input + rules do AI tạo → Output` (inference, xem [[ml/huan-luyen-vs-suy-luan]]).

**Pipeline ML cổ điển** (ví dụ chữ viết tay 28×28, MNIST):

```
Raw data (ảnh 28×28) → Handcrafted feature extraction → Model (SVM, kNN…) → Output (0–9)
                        (HOG, đếm pixel theo vùng, độ dày nét…)
```

**2 hạn chế của ML cổ điển** (lý do DL ra đời):
1. **Scarcity of experts**: cần chuyên gia domain biết *nên giữ gì, bỏ gì*, mà người như vậy hiếm.
2. **Cost is very high**: mỗi domain mới (ảnh y tế, âm thanh, văn bản…) lại phải **thuê chuyên gia mới** để thiết kế feature lại từ đầu.

**Deep Learning gộp hai khối lại thành một model:**

```
input → [ Auto feature extraction ] → [ Task adaptation ] → output
         backbone: CNN tự học         head: lớp cuối (FC + softmax,
         cạnh → hoạ tiết → bộ phận    box regressor…) biến feature
         (thay cho chuyên gia)        thành đáp án của BÀI NÀY
```

- **Auto feature extraction**: phần trước đây chuyên gia làm, giờ **CNN tự học** từ dữ liệu ([[dl/vi-sao-can-cnn]]).
- **Task adaptation** 🔎 (lớp chưa ghi xong, phần này là bổ sung): phần **đầu ra gắn với bài cụ thể**. Cùng một backbone có thể gắn head phân loại, head detection hoặc head captioning. Đây chính là nền của **transfer learning**: giữ backbone đã train, chỉ train lại head cho bài mới ([[dl/transfer-learning]]).

### 🧭 Chọn bộ trích đặc trưng theo **cấu trúc của dữ liệu**

> Ghi trên lớp: *ảnh → CNN vì mỗi pixel liên quan mật thiết với pixel kề nó, nên dùng kernel trượt; dữ liệu bảng → MLP vì các feature không có quan hệ kề nhau.*
>
> ⚠️ **Tiêu chí là *cấu trúc vị trí*, không phải *tương quan*.** Bảng giá nhà có feature tương quan mạnh (diện tích ~ số phòng) mà MLP vẫn là lựa chọn đúng, vì MLP nối đầy đủ nên học được mọi quan hệ giữa các feature. Câu cần hỏi là: *quan hệ giữa các giá trị có phụ thuộc vào vị trí, tức kề nhau hay trước sau, không?* Không thì dùng MLP. Có, theo không gian, thì dùng CNN. Có, theo thứ tự, thì dùng RNN/Transformer. MLP dùng được cho mọi loại dữ liệu (xấp xỉ vạn năng), nhưng **lãng phí** khi dữ liệu có cấu trúc vị trí.

| Dữ liệu | Quan hệ giữa các giá trị | Kiến trúc |
|---|---|---|
| Ảnh | Kề nhau theo **không gian 2D** | **CNN** (kernel trượt) |
| Text, âm thanh, chuỗi thời gian | Kề nhau theo **thứ tự** | **RNN/LSTM, Transformer**, CNN 1D |
| Bảng (giá nhà: diện tích, số phòng, quận…) | **Không có thứ tự**, đổi chỗ cột không ảnh hưởng | **MLP** |

- 🚩 Ghi chép trên lớp xếp **text vào nhóm MLP** là sai. Text là chuỗi, từ đứng cạnh nhau liên quan rất chặt ("không thích" ≠ "thích"), nên phải dùng mô hình chuỗi ([[dl/rnn-la-gi]] · [[dl/transformer-block]]).
- ⚠️ Với dữ liệu bảng, trong thực tế **gradient boosting (XGBoost/LightGBM) thường thắng MLP** ([[ml/xgboost]]). MLP hợp về mặt cấu trúc, nhưng chưa chắc là lựa chọn tốt nhất.
- **MNIST qua MLP:** ảnh 28×28 được làm phẳng thành vector **784 chiều**, rồi các lớp Dense ánh xạ dần xuống không gian ít chiều hơn, lớp cuối ra xác suất. Với 10 chữ số, lớp cuối là **10 chiều + softmax** ([[ml/softmax]]). Chỉ bài nhị phân mới ra 1 chiều + sigmoid.

### 🧩 Bản chất Transformer: xử lý **tập hợp (set)**, rồi gắn thêm vị trí

- Self-attention so **mọi cặp** token với nhau (Q·Kᵀ) và không biết token nào đứng trước, token nào đứng sau. Xáo thứ tự input thì output bị xáo y hệt, giá trị không đổi (**permutation equivariant**). Không có vị trí thì "tôi yêu em" và "em yêu tôi" là cùng một tập từ.
- Thứ tự được đưa vào bằng cách **cộng positional encoding** ([[dl/positional-encoding]]). Vì vậy có thể hiểu Transformer là **mô hình cho tập hợp, mở rộng sang chuỗi**. Trên lớp gọi là "set extension", nhưng đó không phải thuật ngữ chuẩn.

| Kiến trúc | Giả định cài sẵn (inductive bias) |
|---|---|
| CNN | Pixel gần nhau thì liên quan (lưới 2D, cục bộ) |
| RNN | Có thứ tự, đọc lần lượt từng bước |
| Transformer | **Gần như không có**: input là một tập, mọi token nhìn được mọi token |

Giả định ít thì **cần nhiều dữ liệu hơn**, đó là lý do ViT chỉ thắng CNN khi data rất lớn. Đổi lại, Transformer **linh hoạt hơn**: cùng một kiến trúc dùng được cho text, ảnh (chia thành patch), âm thanh, đồ thị. Xem [[dl/attention-qkv]] · [[dl/multi-head-attention]].

### ❓ Vì sao trích đặc trưng ảnh dùng CNN mà không dùng MLP?

| Vấn đề của MLP (Dense) | CNN giải quyết bằng |
|---|---|
| **Nổ tham số**: MNIST 784 → 512 là ~400 nghìn tham số cho 1 lớp; ảnh 224×224×3 → 1000 là ~150 triệu | **Kết nối cục bộ**: conv 3×3 với 32 filter chỉ có 320 tham số |
| **`Flatten` làm mất cấu trúc không gian**: xáo trộn pixel theo một thứ tự cố định thì MLP vẫn học như cũ | Giữ 2D, mỗi neuron chỉ nhìn **vùng lân cận** |
| Cùng một vật ở **vị trí khác** đi vào **trọng số khác**, phải học lại cho từng vị trí | **Chia sẻ trọng số**: một filter trượt khắp ảnh, học một lần nhận ra ở mọi chỗ |
| Không có **tầng đặc trưng** | Cạnh → nét/góc → bộ phận → vật thể, **thay cho chuyên gia** thiết kế HOG/SIFT |

⚠️ MNIST thì MLP vẫn đạt khoảng 98%, vì ảnh nhỏ, đã căn giữa và không có nền. CNN thắng rõ khi ảnh lớn, vật lệch chỗ, nền phức tạp. Ngày nay **ViT** (chia ảnh thành patch rồi dùng attention) thắng CNN khi có **rất nhiều** dữ liệu. Khi dữ liệu ít, CNN vẫn tốt hơn nhờ giả định cài sẵn "pixel gần nhau thì liên quan". Chi tiết ở [[dl/vi-sao-can-cnn]]. Về các kiến trúc CNN kinh điển dùng làm bộ trích đặc trưng: [[dl/vgg]] → [[dl/googlenet]] (khối Inception) → [[dl/resnet]].

## 🧩 Trực giác / Ví dụ

- Chuyên gia ở đây giống **người dịch**: ML cổ điển cần người dịch ảnh thành con số (feature) trước khi model đọc được. DL tự học cách dịch, nên đổi sang ngôn ngữ (domain) mới thì không phải thuê người dịch mới. Nó chỉ cần **dữ liệu mới**.

## ⚙️ Liên hệ MLOps

- Khi bỏ được chuyên gia feature, **chi phí chuyển sang dữ liệu và hạ tầng**: DL cần nhiều data có nhãn, GPU, pipeline lớn hơn. Đây là lý do có ô *Data Collection / Feature Store / ML Infra* trong [[hidden-technical-debt]].
- Mẫu backbone + head phổ biến ở production: **một backbone dùng chung, nhiều head** cho nhiều bài, nên chỉ cần serve và version một backbone ([[cac-thanh-phan-he-thong-ml]]).
- DL không phải lúc nào cũng thắng: dữ liệu bảng nhỏ thì ML cổ điển vẫn rẻ và tốt hơn ([[khi-nao-dung-ml]]).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- "DL không cần chuyên gia nữa" là **sai một nửa**. DL bỏ được chuyên gia **thiết kế feature**, nhưng vẫn cần người hiểu domain để **định nghĩa bài toán, gán nhãn và đánh giá** ([[dinh-nghia-bai-toan-ml]]).
- "ML = máy tự viết if/else": đúng về tinh thần, nhưng thứ máy học được là **tham số** của một hàm, không phải các câu if/else (trừ cây quyết định).

---

## 🔗 Liên kết
- **Liên quan tới:** [[khi-nao-dung-ml]] · [[hidden-technical-debt]] · [[cac-thanh-phan-he-thong-ml]]
- **Liên môn:** [[ml/ai-ml-dl]] (rule vs học từ dữ liệu, bài gốc) · [[dl/hoc-sau-la-gi]] (ML cổ điển vs DL) · [[ml/feature-engineering]] (bước mà DL thay thế) · [[dl/vi-sao-can-cnn]] · [[dl/transfer-learning]]

## ❓ Câu hỏi mở
- Giảng viên định nghĩa "Task Adaptation" thế nào? Cần bổ sung khi có slide. Có thể là fine-tuning/transfer, hoặc chỉ là head phân loại.

## 📚 Nguồn
- Ghi chép ôn tập trên lớp ngày 2026-11-28 (`D:\MSA-FPT\MLOps\note.md`)
