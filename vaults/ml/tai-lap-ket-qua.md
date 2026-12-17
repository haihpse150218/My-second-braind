---
slug: tai-lap-ket-qua
title: Tái lập kết quả (reproducibility) — khoá từng nguồn ngẫu nhiên
vault: ml
type: concept
branch: D
order: 9
status: learning
tags: [ml, reproducibility, seed, thuc-nghiem, debug, mini-batch]
prev: [phuong-sai-ket-qua-thuc-nghiem]
related: [sgd, overfitting, cross-validation, ensemble-learning, lay-mau, class-imbalance]
sources: ["ghi chú tự học"]
created: 2026-12-05
updated: 2026-12-05
---

# Tái lập kết quả — khoá từng nguồn ngẫu nhiên

> Tóm tắt 1 câu: Hiệu suất khác nhau sau mỗi lần train vì có **nhiều nguồn ngẫu nhiên** chồng nhau; seed chỉ khoá được **một phần** trong đó, nên phải khoá từng nguồn một và chấp nhận phần dao động còn lại.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #9 ← cần [[phuong-sai-ket-qua-thuc-nghiem]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #reproducibility #seed #mini-batch

---

## 💡 Ý chính
- Cố định split chỉ khoá **dữ liệu**. Còn nhiều nguồn ngẫu nhiên bên trong lúc train.
- Seed khoá được số ngẫu nhiên, nhưng **không** khoá được thứ tự cộng số thực trên GPU/đa luồng, và không sửa được lỗi quy trình.
- Khoá hết mà hai lần chạy giống nhau là đã tái lập. Phần dao động còn lại giữa các seed khác nhau mới là variance thật.

## 🧩 Danh sách nguyên nhân hiệu suất khác nhau giữa các lần train

| # | Nguyên nhân | Seed khoá được? | Cách xử lý |
|---|---|---|---|
| 1 | **Trọng số khởi tạo khác nhau** (và dropout, augmentation) | ✅ có | `torch.manual_seed`, `tf.random.set_seed` |
| 2 | **Chia mini-batch + shuffle** (do RAM, và để cập nhật nhanh): mỗi lần xáo ra các batch khác nhau → gradient **nhiễu** (variance), đường đi trọng số khác nhau. Shuffle đúng cách thì **không bias** | ✅ có (khoá thứ tự xáo); batch nhỏ thì nhiễu lớn hơn | seed cho DataLoader/`generator`, tăng batch size |
| 3 | **Chia train/test và lệch class do lấy mẫu**: tổng 50/50 nhưng test 30 mẫu hay từng batch vẫn dao động quanh 50/50 | ✅ khoá một lần chia, nhưng vẫn là một lần chia may rủi | `stratify`, stratified K-fold, sampler cân bằng |
| 4 | **Tập test nhỏ** (30 mẫu): nhiễu đo lớn, 1 mẫu = 3.3% | ❌ không | cross-validation, nhiều seed, thêm dữ liệu |
| 5 | **Thứ tự cộng số thực không tất định** (GPU, đa luồng) | ❌ không | chế độ tất định, hoặc chấp nhận |
| 6 | **Chạy lại mà chưa khởi tạo lại** model/optimizer (notebook) | ❌ không (lỗi quy trình) | restart kernel, đóng gói `train(seed)` |
| 7 | **Khác môi trường** (thư viện, CUDA, phần cứng) | ❌ không | ghi lại phiên bản, dùng cùng môi trường |

### Chi tiết mục 1 và 2

**Mục 1.** Khởi tạo trọng số ngẫu nhiên là điểm xuất phát khác nhau trên mặt loss không lồi → nghiệm cuối khác nhau. "Argument" (augmentation) cũng ngẫu nhiên: áp lật, xoay, cắt ngẫu nhiên mỗi lần lấy mẫu.

**Mục 2.** Mini-batch chia dữ liệu thành các lô nhỏ vì thiếu RAM, nhưng cũng vì cập nhật nhanh hơn và nhiễu giúp thoát cực tiểu xấu. Phải xáo mỗi epoch, nên mỗi lần chạy có chuỗi batch khác.
- Nhiều iteration → nhiễu có nhiều cơ hội cộng dồn → kết quả cuối khác nhau giữa các lần chạy.
- Đây là **variance**, không phải bias: $\mathbb{E}[\nabla L_B]=\nabla L$ khi mini-batch được lấy ngẫu nhiên đồng đều. Xem [[phuong-sai-ket-qua-thuc-nghiem]].

### Thuật ngữ vòng lặp train (70 mẫu, batch size 10)

| Thuật ngữ | Nghĩa | Ví dụ |
|---|---|---|
| Batch size | số mẫu mỗi lô | 10 |
| Mini-batch | một lô nhỏ dùng để tính một lần gradient | 10 mẫu |
| Iteration (step) | một lần cập nhật trọng số, ứng với một mini-batch | 1 lần |
| Epoch | đi qua toàn bộ tập train một lần | $\lceil 70/10\rceil=7$ iteration |

Batch cuối có thể nhỏ hơn (70 mẫu, batch 32 → 32, 32, 6), dễ gây nhiễu; có thể dùng `drop_last=True`.

### Vì sao 32-bit vẫn lệch (mục 5)
Mỗi phép cộng làm tròn theo cùng quy tắc, nhưng $(a+b)+c\ne a+(b+c)$. Ví dụ fp32 với $16777216=2^{24}$:
- $(16777216+1)+1=16777216$ (mỗi lần $+1$ bị làm tròn mất).
- $16777216+(1+1)=16777218$.

GPU chia tổng cho nhiều luồng, thứ tự gộp thay đổi giữa các lần chạy → lệch ở chữ số cuối, rồi bị khuếch đại qua nhiều layer và nhiều bước SGD. Chọn fp64 chỉ giảm độ lệch, không xoá. Muốn tái lập từng bit: `torch.use_deterministic_algorithms(True)`, tắt `cudnn.benchmark`.

## 🎓 Lưu ý bắt buộc khi làm luận văn
> **Kết quả trong luận văn phải tái lập được.** Người đọc/hội đồng chạy lại phải ra cùng kết luận.

**Nguyên tắc:** cái gì có sinh số ngẫu nhiên thì **gắn seed**. Ngoại lệ seed không khoá được (GPU, môi trường, lỗi quy trình) thì xử lý riêng.

**Checklist trước khi đưa kết quả vào luận văn**
- [ ] Gắn seed ở **đầu chương trình**: Python `random`, NumPy, framework (PyTorch/TensorFlow)
- [ ] Seed cho khởi tạo trọng số, dropout, augmentation (kể cả `worker_init_fn`)
- [ ] Seed cho shuffle / thứ tự mini-batch (`generator` của DataLoader)
- [ ] `random_state` + `stratify` khi chia train/test; `random_state` riêng cho model sklearn
- [ ] Bật chế độ tất định cho GPU (`use_deterministic_algorithms(True)`, tắt `cudnn.benchmark`)
- [ ] Khởi tạo lại model, optimizer, dữ liệu trước mỗi lần chạy (không train tiếp từ trọng số cũ)
- [ ] **Ghi lại môi trường:** phiên bản Python/thư viện (`requirements.txt`), CUDA, loại GPU/CPU
- [ ] **Ghi lại seed đã dùng** và cấu hình (siêu tham số, phiên bản dữ liệu) cùng với kết quả
- [ ] Chạy **nhiều seed** (5–10), báo cáo **trung bình ± độ lệch chuẩn**, không báo một lần chạy
- [ ] Dữ liệu nhỏ → dùng cross-validation; so sánh phương pháp chỉ kết luận khi chênh lệch lớn hơn độ lệch chuẩn
- [ ] Lưu mã nguồn, seed, checkpoint, log để người khác chạy lại được

⚠️ Một seed "may mắn" không phải bằng chứng. Báo cáo seed tốt nhất mà giấu các seed còn lại là sai phương pháp.

## 🔢 Các nguồn ngẫu nhiên và cách khoá

| Nguồn | Cách khoá |
|---|---|
| Chia train/test | `random_state` + `stratify` |
| Khởi tạo trọng số | `torch.manual_seed`, `tf.random.set_seed` |
| Shuffle mỗi epoch, mini-batch | seed của DataLoader / `generator` |
| Dropout | cùng seed framework |
| Data augmentation | seed riêng; PyTorch cần `worker_init_fn` |
| Cây, tâm k-means (sklearn) | `random_state` của model |
| GPU không tất định (cuDNN) | `torch.use_deterministic_algorithms(True)` (chậm hơn) |
| Suy luận | `model.eval()`; LLM thì temperature = 0 |

```python
import random, numpy as np, torch
random.seed(42); np.random.seed(42); torch.manual_seed(42)
```

## ⚙️ Quy trình chẩn đoán: khoá từng nguồn
1. Restart kernel, chạy lại từ đầu hai lần (loại mục 6).
2. Khoá seed khởi tạo → hết lệch? Nguyên nhân là khởi tạo.
3. Thêm khoá shuffle → hết lệch? Thứ tự dữ liệu.
4. Thêm khoá augmentation và dropout → hết lệch? Augmentation/dropout.
5. Loss epoch 1 đã lệch → khởi tạo/dữ liệu chưa khoá. Epoch 1 giống mà về sau lệch dần → nghi thứ tự cộng số thực.
6. Thử CPU một luồng: giống hệt mà GPU lệch → thủ phạm là GPU. Rồi bật chế độ tất định.

## ⚠️ Lỗi thường gặp / Điều dễ nhầm
- Augmentation áp lên cả tập **test** làm kết quả test ngẫu nhiên. Chỉ áp cho train.
- Quên `model.eval()` nên dropout và batch norm vẫn chạy kiểu train.
- Seed đặt thiếu: chỉ `np.random.seed` mà model sklearn có `random_state` riêng; hoặc đặt seed **sau** khi model đã khởi tạo.
- DataLoader có `num_workers>0` thì mỗi worker có RNG riêng.
- Tái lập được **không** có nghĩa model tốt: một seed "may mắn" vẫn có thể là nhiễu. Vẫn cần chạy nhiều seed ([[phuong-sai-ket-qua-thuc-nghiem]]).
- Nhầm "nhiều iteration → bias". Nhiều iteration cộng dồn **variance**, không tạo bias nếu shuffle đúng.

## 🔗 Liên kết
- **Tiền đề:** [[phuong-sai-ket-qua-thuc-nghiem]]
- **Liên quan:** [[sgd]], [[cross-validation]], [[lay-mau]], [[class-imbalance]], [[ensemble-learning]]

## ❓ Câu hỏi mở
- Khoá seed theo từng worker của DataLoader cho chuẩn thế nào trong PyTorch?
- Nguyên nhân thứ 8, 9... còn lại của bạn là gì? (danh sách đang được bổ sung)

## 📚 Nguồn
- Ghi chú tự học 2026-12-05
