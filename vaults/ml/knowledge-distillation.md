---
slug: knowledge-distillation
title: Knowledge Distillation (chưng cất tri thức)
vault: ml
type: concept
branch: F
order: 12
status: learning
tags: [ml, distillation, model-compression, teacher-student, soft-label]
prev: [foundation-model, softmax]
next: [explainable-ai]
related: [fine-tuning, entropy, regularization, ensemble-learning, overfitting, federated-learning, loss-function]
sources: ["Hinton, Vinyals, Dean 2015 — Distilling the Knowledge in a Neural Network"]
created: 2026-12-05
---

# Knowledge Distillation (chưng cất tri thức)

> Tóm tắt 1 câu: Dùng một model **lớn, mạnh (teacher)** để dạy một model **nhỏ, nhanh (student)**: student học bắt chước **phân phối xác suất mềm** của teacher, không chỉ học nhãn cứng.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh F · #12 ← cần [[foundation-model]] · [[softmax]] · → kế tiếp [[explainable-ai]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #distillation #model-compression #teacher-student

---

## 💡 Ý chính
- Foundation model rất mạnh nhưng quá lớn/chậm để chạy trên điện thoại hay thiết bị biên. Distillation **nén tri thức** của nó vào model nhỏ.
- Teacher đã train xong, student học từ **đầu ra của teacher**.
- **Soft label** chứa nhiều thông tin hơn nhãn cứng. Ví dụ ảnh chó: nhãn cứng chỉ là `[chó=1, mèo=0, xe=0]`. Teacher cho `[chó=0.90, mèo=0.09, xe=0.01]` → student học thêm rằng "chó giống mèo hơn giống xe". Hinton gọi đây là **dark knowledge** (tri thức ngầm).

## 🧩 Trực giác / Ví dụ
- Giáo sư (teacher) không chỉ đưa đáp án đúng mà còn giải thích "phương án B gần đúng, phương án C hoàn toàn sai". Học sinh (student) học nhanh hơn và hiểu sâu hơn so với chỉ chép đáp án.
- Ví dụ thực tế: DistilBERT nhỏ hơn BERT khoảng 40% nhưng giữ phần lớn hiệu năng (theo bài báo gốc).

## 🔢 Công thức

Softmax có **nhiệt độ** $T$ để làm mềm phân phối ([[softmax]]):

$$p_i^{(T)}=\frac{\exp(z_i/T)}{\sum_j \exp(z_j/T)}$$

Loss tổng hợp của student:

$$\mathcal{L}=\alpha\,\mathcal{L}_{\text{CE}}\big(y,\ p^{s}\big)+(1-\alpha)\,T^{2}\,\mathrm{KL}\big(p^{t,(T)}\ \Vert\ p^{s,(T)}\big)$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $z_i$ | logit (trước softmax) |
| $T$ | nhiệt độ; $T=1$ là softmax thường, $T$ lớn thì phân phối mềm hơn, lộ rõ quan hệ giữa các lớp |
| $p^{t}$, $p^{s}$ | xác suất của teacher, của student |
| $y$ | nhãn thật (cứng) |
| $\mathcal{L}_{\text{CE}}$ | cross-entropy với nhãn thật |
| $\mathrm{KL}$ | khoảng cách phân phối, liên quan [[entropy]] |
| $\alpha$ | cân bằng giữa học nhãn thật và học từ teacher |
| $T^{2}$ | bù lại độ lớn gradient bị co khi chia cho $T$ |

## ⚙️ Khi nào dùng / Các kiểu distillation

| Kiểu | Student học gì từ teacher |
|---|---|
| **Response-based** | xác suất đầu ra (soft label), kiểu Hinton ở trên |
| **Feature-based** | biểu diễn ở các lớp giữa (hint) |
| **Relation-based** | quan hệ giữa các mẫu / giữa các lớp |
| **Self-distillation** | teacher và student cùng kiến trúc, hoặc model tự dạy chính nó |

- **Triển khai trên thiết bị yếu** (di động, IoT, edge), giảm độ trễ và chi phí.
- **Dùng LLM làm teacher** để sinh dữ liệu/nhãn mềm cho model nhỏ hơn.
- **Dữ liệu ít nhãn:** teacher gán soft label cho dữ liệu chưa nhãn, student học từ đó.
- Liên quan [[ensemble-learning]]: có thể chưng cất cả một ensemble vào một model đơn.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm
- **Distillation ≠ fine-tuning.** Fine-tuning cập nhật **chính model đó** cho tác vụ mới ([[fine-tuning]]). Distillation tạo **model khác, nhỏ hơn** bắt chước teacher.
- **Student không vượt teacher** trong hầu hết trường hợp; mục tiêu là gần bằng với chi phí thấp hơn.
- Student **thừa hưởng cả sai lầm và thiên kiến** của teacher.
- Chọn $T$ và $\alpha$ sai thì hiệu quả kém; cần dò như siêu tham số.
- Đừng nhầm "distillation" (nén model) với "contrastive/contractive" ở note [[foundation-model]]: đó là các mục tiêu học biểu diễn, không phải nén model.

## 🔗 Liên kết
- **Tiền đề:** [[foundation-model]], [[softmax]], [[entropy]]
- **Liên quan:** [[fine-tuning]], [[regularization]] (soft label cũng có tác dụng chính quy hóa), [[ensemble-learning]], [[federated-learning]] (distillation dùng để trao đổi tri thức thay cho trọng số), [[overfitting]]

## ❓ Câu hỏi mở
- Distillation từ LLM cho model nhỏ: chênh lệch khả năng lớn quá thì student có học được không?
- Với ~100 mẫu, dùng teacher gán soft label có giảm variance giữa các lần chạy không? Cần đo bằng nhiều seed ([[tai-lap-ket-qua]]).
- Student có dễ giải thích hơn teacher không? (liên quan [[explainable-ai]]: chưng cất vào model "white-box" như cây quyết định.)

## 📚 Nguồn
- Hinton, Vinyals, Dean, *Distilling the Knowledge in a Neural Network*, 2015
- Ghi chú tự học 2026-12-05
