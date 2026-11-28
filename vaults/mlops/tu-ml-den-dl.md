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
next: [on-tap-linear-regression-gd]
related: [khi-nao-dung-ml, vai-tro-ds-mle-de]
sources: ["ghi chép trên lớp"]
created: 2026-11-28
---

# Ôn tập — từ rule → ML → DL (auto feature extraction + task adaptation)

> Tóm tắt 1 câu: lập trình truyền thống cần **người viết rule**. ML để máy **tự học rule** nhưng vẫn cần **chuyên gia tự chọn feature**. DL bỏ nốt bước đó: model gồm **phần tự trích đặc trưng** (backbone, ví dụ CNN) và **phần thích ứng với bài toán** (task head).

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #1 → kế tiếp [[on-tap-linear-regression-gd]]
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
- **Task adaptation** = **giải quyết bài toán** (theo cách giảng viên định nghĩa): phần **đầu ra gắn với bài cụ thể**. Cùng một backbone có thể gắn head phân loại, head detection hoặc head captioning. Đây chính là nền của **transfer learning**: giữ backbone đã train, chỉ train lại head cho bài mới ([[dl/transfer-learning]]). Bảng chi tiết ở mục *Task adaptation theo loại bài* bên dưới.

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

### 🧱 Giới hạn của CNN → GoogLeNet

- **Mỗi kernel chỉ dò một loại đặc trưng**, trong một vùng cục bộ, và trượt khắp ảnh. Muốn bắt nhiều loại đặc trưng thì phải dùng **nhiều kernel**, tức nhiều kênh, nên tham số tăng. Muốn nhìn được vùng lớn thì phải **xếp sâu nhiều tầng** để receptive field to dần.
- **Kernel size bao nhiêu là tốt? Không ai biết trước**, phải thử sai, vì nó là hyperparameter.
- **GoogLeNet (khối Inception)** trả lời bằng cách chạy **song song 1×1, 3×3, 5×5 và max-pool**, rồi ghép kết quả theo kênh. Conv 1×1 nén kênh trước nên khối vẫn nhẹ ([[dl/googlenet]]).
  - 🚩 Ghi chép trên lớp viết "*cái nào oke thì giữ, cái nào ngu thì bỏ*". Thực tế mạng **không bỏ nhánh nào**: cả 4 nhánh luôn chạy, và trọng số học được quyết định **nhánh nào đóng góp nhiều hay ít** ở từng vị trí. Đây là **chọn mềm qua trọng số**, không phải cắt tỉa (pruning).

### 🔤 Chuỗi: RNN → LSTM → GRU → Transformer → ViT

| Bước | Giải quyết | Còn vướng |
|---|---|---|
| **RNN** | Đọc lần lượt, có "trí nhớ" | Chuỗi dài thì gradient **biến mất hoặc bùng nổ** (vanishing/exploding) ([[dl/vanishing-gradient-rnn]] · [[dl/exploding-gradient-clipnorm]]) |
| **LSTM** | Thêm cell state và 3 cổng, nhớ được lâu hơn ([[dl/lstm-cong-quen]]) | Vẫn phải tính **tuần tự**, không song song được |
| **GRU** | Gọn hơn LSTM, 2 cổng ([[dl/gru]]) | Vẫn tuần tự |
| **Transformer** | Attention nhìn **toàn cục** một lần, tính **song song** được | Chi phí attention tăng theo **bình phương** độ dài chuỗi; phụ thuộc tokenizer |
| **ViT** (Google, 2020) | Cắt ảnh thành patch 16×16 rồi coi mỗi patch như một token | Cần **rất nhiều dữ liệu** mới thắng CNN |

- 🚩 Trong ghi chép: "exploring" là **exploding** (gradient bùng nổ), "LNM" là **LSTM**.
- **Tokenize theo từ hay theo gì?** 🚩 Ghi chép nói "chưa ai giải thích được", nhưng câu hỏi này **đã có lời giải chuẩn**: hầu hết model hiện nay tách theo **subword** (BPE, WordPiece, SentencePiece). Đây là điểm cân bằng giữa:
  - tách theo **từ**: từ điển khổng lồ, gặp từ lạ thì bó tay (OOV);
  - tách theo **ký tự**: chuỗi quá dài, mỗi token mang ít nghĩa.

  Ví dụ "unhappiness" được tách thành `un` · `happi` · `ness`. Nhược điểm thật của tokenizer là: nó **cố định và không được học cùng model**; tiếng Việt tốn nhiều token hơn tiếng Anh; và model khó đếm chữ cái trong một từ. Xem [[dl/pipeline-text-to-tensor]].

### 🎯 Task adaptation theo loại bài

| Bài | ML cổ điển | Deep learning (head gắn lên backbone) |
|---|---|---|
| **Classification** | RF, SVM, kNN ([[ml/random-forest]] · [[ml/svm]]) | FC + **softmax** |
| **Object detection** | HOG + SVM, cửa sổ trượt | Head **phân loại + hồi quy bounding box**: Faster R-CNN, YOLO, DETR ([[dl/faster-rcnn]] · [[dl/yolo-ssd]] · [[dl/detr]]) |
| **Reconstruction** (khử nhiễu, siêu phân giải, sinh ảnh) | PCA, nội suy | **Decoder**: autoencoder, U-Net ([[ml/autoencoder]]) |
| **Forecasting** | ARIMA, hồi quy | Head **hồi quy** trên RNN/LSTM/Transformer |

- 🚩 Ghi chép xếp "**HOG**" vào task adaptation của object detection. HOG là **bộ trích đặc trưng thủ công**, tức thuộc phía feature extraction của ML cổ điển, không phải phần giải bài. Pipeline cổ điển là: HOG (trích đặc trưng) → SVM (giải bài).
- Tương tự, **MLP** có thể đóng vai cả hai: làm feature extractor cho dữ liệu bảng, hoặc làm **head** (các lớp FC cuối) cho mọi loại bài.

### 📉 Xếp càng nhiều tầng thì càng tốt? Không

- Càng nhiều tầng thì **tính toán càng lâu**, và tới một mức thì độ chính xác **không tăng nữa, thậm chí giảm**.
- ⚠️ Chỗ dễ nhầm: theo paper ResNet (He et al., 2015), lỗi trên **cả tập train** cũng tăng. Vì vậy đây **không phải overfitting** mà là **degradation**: mạng sâu **khó tối ưu**. Vanishing gradient là một phần nguyên nhân ([[dl/vanishing-gradient]]), nhưng paper cho thấy dù đã có BatchNorm (gradient không còn biến mất) thì vẫn bị. Vấn đề là các lớp khó học được "giữ nguyên" (hàm đồng nhất).
- **Lời giải: ResNet**, dùng skip connection `H(x) = F(x) + x`. Nếu một tầng không giúp gì thì chỉ cần học `F(x) = 0`, tầng đó thành "đi thẳng", nên thêm tầng **không làm tệ hơn** ([[dl/resnet]] · [[dl/sau-noi-so-ao-tuong]]).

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
- ~~Giảng viên định nghĩa "Task Adaptation" thế nào?~~ Đã có: "giải quyết bài toán", tức phần head theo loại bài (2026-11-28).
- Ghi chép dừng ở "vanishing gradient → ...". Bài sau nhiều khả năng là **ResNet / skip connection**, cần đối chiếu khi có slide.

## 📚 Nguồn
- Ghi chép ôn tập trên lớp ngày 2026-11-28 (`D:\MSA-FPT\MLOps\note.md`)
