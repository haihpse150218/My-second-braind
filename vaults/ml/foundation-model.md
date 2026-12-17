---
slug: foundation-model
title: Foundation Model (mô hình nền tảng)
vault: ml
type: concept
branch: F
order: 11
status: learning
tags: [ml, foundation-model, pretrain, self-supervised, feature-extraction, embedding]
prev: [fine-tuning, generative-ai]
next: [explainable-ai]
related: [autoencoder, deep-learning, tai-lap-ket-qua, federated-learning, overfitting, dl/contrastive-loss, dl/bert, dl/attention-qkv]
sources: ["ghi chú tự học", "CLIP, MAE, SimCLR, BERT"]
created: 2026-12-05
---

# Foundation Model (mô hình nền tảng)

> Tóm tắt 1 câu: Model rất lớn, **pre-train một lần** trên lượng dữ liệu khổng lồ bằng nhiệm vụ tự giám sát, rồi **dùng lại** cho nhiều tác vụ khác qua trích feature, fine-tune hoặc prompt.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #11 ← cần [[fine-tuning]] · [[generative-ai]] · → kế tiếp [[explainable-ai]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #foundation-model #self-supervised #feature-extraction

---

## 💡 Ý chính
- Thay vì train một model riêng cho mỗi bài toán, ta **train một model lớn dùng chung**, rồi mỗi bài toán chỉ cần chỉnh nhẹ.
- Giai đoạn 1 — **Pre-train** (tốn kém, làm một lần): học biểu diễn tổng quát bằng nhiệm vụ **tự giám sát**, không cần nhãn.
- Giai đoạn 2 — **Dùng lại** (rẻ): cho từng tác vụ cụ thể.
- Hai mục tiêu pre-train chính: **reconstruction** (dựng lại) và **contrastive** (đối sánh).

## 🧩 Hai cách học biểu diễn lúc pre-train

| | Reconstruction | Contrastive |
|---|---|---|
| Ý tưởng | che/làm hỏng một phần đầu vào, bắt model **dựng lại** | kéo cặp **giống** lại gần, đẩy cặp **khác** ra xa trong không gian embedding |
| Ví dụ | Autoencoder ([[autoencoder]]), MAE (che ~75% patch ảnh), BERT (che từ rồi đoán) | SimCLR, MoCo, CLIP (ảnh ↔ chú thích) |
| Loss | $\mathcal{L}=\lVert x-\hat x\rVert^2$ (hoặc cross-entropy trên token bị che) | InfoNCE, xem [[dl/contrastive-loss]] |
| Điểm yếu | tốn sức học chi tiết pixel không cần cho tác vụ cuối | cần nhiều mẫu âm / batch lớn, chọn cặp dương-âm quyết định chất lượng |

$$\mathcal{L}_{\text{InfoNCE}}=-\log\frac{\exp(\mathrm{sim}(z_i,z_j)/\tau)}{\sum_{k}\exp(\mathrm{sim}(z_i,z_k)/\tau)}$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $z_i, z_j$ | embedding của cặp dương |
| $z_k$ | embedding của các mẫu khác (âm) |
| $\mathrm{sim}$ | độ tương đồng, thường cosine |
| $\tau$ | nhiệt độ |

⚠️ **Contrastive ≠ contractive.** *Contractive autoencoder* là biến thể của autoencoder phạt norm Jacobian của encoder để embedding ổn định với nhiễu nhỏ. Không phải loss đối sánh cặp.

## ⚙️ Các cách dùng lại foundation model

| Cách dùng | Ý nghĩa | Ví dụ |
|---|---|---|
| **Feature extraction (frozen)** | giữ nguyên model, lấy embedding rồi train head nhỏ (linear probe, SVM, logistic regression) | embedding CLIP/DINOv2 → phân loại chó/mèo |
| **Fine-tuning** | cập nhật trọng số cho tác vụ cụ thể, hay dùng LoRA ([[fine-tuning]]) | fine-tune cho ảnh y tế |
| **Prompting / in-context** | không train, đưa chỉ dẫn và ví dụ trong prompt | LLM phân loại văn bản few-shot |
| **Generation** | dùng chính khả năng sinh | văn bản, code, ảnh, video ([[generative-ai]]) |
| **RAG** | model + kho tri thức ngoài | hỏi đáp theo tài liệu |
| **Agent** | gọi công cụ, lên kế hoạch nhiều bước | trợ lý viết code |

- Feature extraction là một cách dùng **quan trọng**, nhất là ở thị giác, âm thanh, y tế và **dữ liệu ít**. Nhưng không phải cách duy nhất: với LLM thì cách chính là prompting, generation và agent.

## 🔗 Vì sao feature extraction hợp với dữ liệu ít và luận văn
- **Ít overfit:** chỉ train head nhỏ nên ít tham số cần học trên ~100 mẫu ([[overfitting]]).
- **Dễ tái lập hơn:** backbone đóng băng nên bớt nguồn ngẫu nhiên (khởi tạo, shuffle qua backbone). Trích embedding **một lần**, lưu lại, các lần train sau chỉ còn ngẫu nhiên ở head. Xem [[tai-lap-ket-qua]].
- **Dễ giải thích hơn:** [[shap]] áp lên head nhỏ dễ hơn áp lên cả backbone.
- **Hợp với [[federated-learning]]:** client chỉ train/gửi head nhỏ, tiết kiệm giao tiếp.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm
- Nghĩ foundation model "chỉ để trích feature": đúng ở một số miền, sai nếu nói chung (LLM chủ yếu dùng prompt/generation/agent).
- Embedding là biểu diễn **chung**, có thể không bắt được đặc trưng riêng của miền bạn → khi đó fine-tune tốt hơn.
- Đổi model gốc là đổi toàn bộ feature → phải train lại head.
- Embedding vẫn là black-box; frozen không có nghĩa là giải thích được ([[explainable-ai]]).
- Nên ghi **phiên bản model gốc** (tên + checkpoint) trong luận văn, vì đổi phiên bản là đổi kết quả.

## 🔗 Liên kết
- **Tiền đề:** [[deep-learning]], [[fine-tuning]], [[generative-ai]], [[autoencoder]]
- **Liên quan:** [[dl/contrastive-loss]], [[dl/bert]], [[dl/attention-qkv]], [[explainable-ai]], [[federated-learning]], [[tai-lap-ket-qua]]

## ❓ Câu hỏi mở
- "FM enable" trong hướng intrinsic của XAI có phải là dùng **foundation model sinh giải thích bằng ngôn ngữ tự nhiên**? (chưa xác nhận)
- Với ~100 mẫu, linear probe trên embedding đóng băng có thật sự ổn định hơn fine-tune không? Cần đo bằng nhiều seed.
- Danh sách foundation model hiện hành (tính tới 12/2026) lấy từ web, chưa xác minh chi tiết: nên kiểm ở trang chính thức trước khi trích dẫn.

## 📚 Nguồn
- Ghi chú tự học 2026-12-05
- Radford et al., *CLIP*, 2021 · He et al., *MAE*, 2022 · Chen et al., *SimCLR*, 2020 · Devlin et al., *BERT*, 2019
