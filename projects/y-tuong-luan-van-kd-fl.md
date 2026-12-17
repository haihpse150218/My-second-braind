---
slug: y-tuong-luan-van-kd-fl
title: Ý tưởng luận văn — Knowledge Distillation × Federated Learning
type: project
domain: ml
status: idea
period: 2026-12 → ?
stack: []
repo_path: ""
artifacts: []
tags: [ml, luan-van, y-tuong, federated-learning, knowledge-distillation]
related: [ml/knowledge-distillation, ml/federated-learning, ml/foundation-model, ml/explainable-ai, ml/tai-lap-ket-qua, ml/phuong-sai-ket-qua-thuc-nghiem]
created: 2026-12-05
---

# 📦 Ý tưởng luận văn — Knowledge Distillation × Federated Learning

> Một câu: dùng **Knowledge Distillation** trong khung **Federated Learning** để nhiều bên cùng huấn luyện mà **không chia sẻ dữ liệu**, và model cuối nhỏ, nhanh, dễ triển khai.

**Môn:** Luận văn (ý tưởng, chưa chốt) · **Trạng thái:** 💡 ý tưởng · **Ghi:** 2026-12-05
**Thư mục gốc:** *(chưa có)*
**Quay lại:** [[INDEX|📦 Tất cả project]]

> ⚠️ Đây là **thẻ ý tưởng**, chưa phải project đang chạy. Đề tài luận văn hiện tại vẫn là [[harness-eval-nckh]]. Thẻ này lưu để so sánh/lựa chọn sau.

---

## 💡 Vì sao đáng làm (nhận định của bạn, cần kiểm chứng)
- Bạn ghi nhận KD và FL **đang được ứng dụng ở doanh nghiệp hiện đại**.
- ⚠️ **Chưa xác minh:** mình chưa tìm nguồn nào chứng minh mức độ ứng dụng cụ thể. Trước khi viết vào đề cương cần có **trích dẫn thật** (báo cáo ngành, bài báo khảo sát, case study của doanh nghiệp).
- Lý do kỹ thuật hợp lý (suy luận, không phải bằng chứng): FL giải quyết **quyền riêng tư / dữ liệu không được gom**; KD giải quyết **model quá lớn để chạy ở thiết bị biên** và **tốn băng thông khi gửi trọng số**.

## 🧩 Ghép hai kỹ thuật thế nào
| Hướng | Ý tưởng | Vấn đề giải quyết |
|---|---|---|
| Gửi **dự đoán** thay vì trọng số | client gửi logit/soft label trên một tập chung, server chưng cất | giảm chi phí giao tiếp, cho phép client dùng **kiến trúc khác nhau** |
| Server làm **teacher** | model toàn cục (hoặc foundation model) dạy model nhỏ ở client | client yếu vẫn chạy được model nhỏ |
| Chưng cất để **chống non-IID** | dùng soft label làm mục tiêu thống nhất giữa các client | dữ liệu mỗi client lệch nhau |
| Chưng cất cuối cùng | model toàn cục lớn → student nhỏ để triển khai | triển khai biên |

Các hướng nghiên cứu có thể có tên sẵn trong tài liệu (ví dụ *FedMD*, *FedDF*, *federated distillation*): ⚠️ **mình nhớ tên nhưng chưa kiểm lại bài gốc, cần tra và trích đúng** trước khi dùng.

## ❓ Câu hỏi nghiên cứu (nháp)
1. Với dữ liệu **non-IID**, chưng cất có cho độ chính xác tốt hơn FedAvg ở cùng ngân sách giao tiếp không?
2. Student nhỏ sau chưng cất giữ được bao nhiêu % hiệu năng của model toàn cục, và mất ở lớp nào (đặc biệt lớp hiếm — [[../vaults/ml/class-imbalance|class-imbalance]])?
3. Chưng cất có ảnh hưởng tới **khả năng giải thích** không (liên quan [[../vaults/ml/explainable-ai|explainable-ai]])?
4. Rò rỉ thông tin: soft label gửi lên có làm lộ dữ liệu client không?

> Câu hỏi 3 nối với hướng XAI bạn đang nghiên cứu.

## 🔧 Điều kiện bắt buộc cho luận văn
Theo yêu cầu **tái lập kết quả** ([[../vaults/ml/tai-lap-ket-qua|tai-lap-ket-qua]]):
- Gắn seed cho mọi nguồn ngẫu nhiên; **trong FL còn thêm**: chọn client mỗi vòng, thứ tự gộp, cách chia dữ liệu non-IID giữa các client.
- Chạy **nhiều seed**, báo cáo trung bình ± độ lệch chuẩn ([[../vaults/ml/phuong-sai-ket-qua-thuc-nghiem|phuong-sai-ket-qua-thuc-nghiem]]).
- Ghi lại phiên bản thư viện, phần cứng, cấu hình chia dữ liệu.

## 🧪 Rủi ro / việc cần làm trước khi chốt
- [ ] Tìm **3–5 paper nền** về federated distillation, đọc kỹ, ghi vào vault `nckh`.
- [ ] Tìm **nguồn thực tế** về ứng dụng ở doanh nghiệp (để lập luận động cơ).
- [ ] Xác định **bộ dữ liệu + cách mô phỏng nhiều client** (không cần FL thật ngay).
- [ ] Kiểm tra **tài nguyên**: mô phỏng FL nhiều client tốn compute, máy bạn đủ không?
- [ ] So sánh với [[harness-eval-nckh]]: chọn một hướng hay kết hợp?
- [ ] Hỏi giảng viên hướng dẫn về phạm vi và tính khả thi.

## 🔗 Liên kết
- **Note nền:** [[../vaults/ml/knowledge-distillation|knowledge-distillation]] · [[../vaults/ml/federated-learning|federated-learning]] · [[../vaults/ml/foundation-model|foundation-model]]
- **Liên quan:** [[../vaults/ml/explainable-ai|explainable-ai]] · [[../vaults/ml/tai-lap-ket-qua|tai-lap-ket-qua]] · [[../vaults/ml/phuong-sai-ket-qua-thuc-nghiem|phuong-sai-ket-qua-thuc-nghiem]]
