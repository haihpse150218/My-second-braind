---
slug: federated-learning
title: Federated Learning (học liên kết)
vault: ml
type: concept
branch: E
order: 17
status: learning
tags: [ml, federated-learning, privacy, phan-tan, fedavg]
prev: [sgd, huan-luyen-vs-suy-luan]
related: [class-imbalance, explainable-ai, overfitting]
sources: ["McMahan et al. 2017, FedAvg"]
created: 2026-12-05
---

# Federated Learning (học liên kết)

> Tóm tắt 1 câu: Train một model chung từ dữ liệu nằm ở nhiều nơi mà **dữ liệu không rời khỏi nơi đó** — chỉ **cập nhật model** (trọng số/gradient) được gửi về server để gộp lại.

**Ngày tạo:** 2026-12-05
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh E · #17 ← cần [[sgd]] · [[huan-luyen-vs-suy-luan]]
**Chủ đề cha:** [[SECOND_BRAIN_ML]]
**Tags:** #ml #federated-learning #privacy #fedavg

---

## 💡 Ý chính
- Cách train thông thường: gom hết dữ liệu về một chỗ. FL **đảo ngược**: mang model tới dữ liệu, không mang dữ liệu tới model.
- Dùng khi dữ liệu nhạy cảm (y tế, tài chính), bị ràng buộc pháp lý, hoặc quá phân tán để gom.
- Vòng lặp FedAvg:
  1. Server gửi model toàn cục cho các client.
  2. Mỗi client train trên dữ liệu cục bộ vài epoch.
  3. Client gửi trọng số mới về server.
  4. Server lấy trung bình có trọng số → model toàn cục mới.
  5. Lặp lại.

## 🧩 Trực giác / Ví dụ
- Bàn phím điện thoại học gợi ý từ: chữ bạn gõ ở lại máy, chỉ bản cập nhật model được gửi lên.
- Nhiều bệnh viện cùng train model đọc X-quang mà không bên nào chia sẻ hồ sơ bệnh nhân.

## 🔢 Công thức

$$w_{t+1}=\sum_{k=1}^{K}\frac{n_k}{n}\,w_{t+1}^{k}$$

| Ký hiệu | Ý nghĩa |
|---|---|
| $K$ | số client tham gia vòng này |
| $n_k$ | số mẫu của client $k$ |
| $n=\sum n_k$ | tổng số mẫu |
| $w_{t+1}^{k}$ | trọng số client $k$ sau khi train cục bộ từ $w_t$ |
| $w_{t+1}$ | model toàn cục mới |

Client có nhiều dữ liệu hơn thì được tính trọng số lớn hơn.

## ⚙️ Khi nào dùng / Phân loại

| Kiểu | Client | Ví dụ |
|---|---|---|
| Cross-device | Hàng triệu thiết bị nhỏ | điện thoại, bàn phím |
| Cross-silo | Vài tổ chức lớn | bệnh viện, ngân hàng |

| Cách chia dữ liệu | Ý nghĩa |
|---|---|
| Horizontal | cùng feature, khác mẫu |
| Vertical | cùng mẫu, khác feature |

## ⚠️ Lỗi thường gặp / Điều dễ nhầm
- **Non-IID:** mỗi client có phân phối khác nhau → model bị kéo lệch, hội tụ chậm (liên quan [[class-imbalance]]).
- **Chi phí giao tiếp:** gửi trọng số nhiều vòng rất tốn, thường là nút thắt chính.
- **Client không đồng đều:** máy yếu, rớt mạng giữa chừng.
- **"Dữ liệu không rời máy" ≠ an toàn tuyệt đối:** từ gradient vẫn có thể suy ngược dữ liệu. Cần thêm differential privacy hoặc secure aggregation.
- FL là cách **train**, không phải cách giải thích; đừng nhầm với [[explainable-ai]].

## 🔗 Liên kết
- **Tiền đề:** [[sgd]], [[huan-luyen-vs-suy-luan]]
- **Liên quan:** [[class-imbalance]], [[overfitting]], [[explainable-ai]]

## ❓ Câu hỏi mở
- FedProx, SCAFFOLD xử lý non-IID khác FedAvg thế nào?
- Differential privacy làm giảm độ chính xác bao nhiêu?

## 📚 Nguồn
- McMahan et al., *Communication-Efficient Learning of Deep Networks from Decentralized Data*, AISTATS 2017
