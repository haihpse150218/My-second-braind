---
slug: knight-capital
title: Knight Capital — mất 440 triệu USD trong 45 phút
vault: mlops
type: concept
branch: C
order: 4
status: learning
tags: [mlops, case-study, deployment, incident]
prev: [multi-armed-bandit]
next: [khi-nao-dung-ml]
related: [checklist-deploy-an-toan, deployment-va-monitoring, hidden-technical-debt]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Knight Capital — mất 440 triệu USD trong 45 phút

> Tóm tắt 1 câu: ngày 1/8/2012, **1 trong 8 server** không nhận được bản deploy mới. Một **flag cũ được tái dùng** đánh thức đoạn **dead code** "Power Peg" bị bỏ quên 8 năm. Hệ thống tung hàng triệu lệnh ngoài ý muốn, và công ty lớn nhất thị trường cổ phiếu Mỹ gần như sụp trong 45 phút. **Không có ML ở đây, đây là lỗi vận hành thuần tuý.**

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh C · #4 ← cần [[multi-armed-bandit]] · → kế tiếp [[khi-nao-dung-ml]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #case-study #deployment #incident

---

## 💡 Ý chính

**Bối cảnh (slide 30):** Knight là trader cổ phiếu số 1 Mỹ, chiếm **17%** thị phần NYSE, giao dịch **21 tỉ USD/ngày**. NYSE mở chương trình RLP ngày 1/8/2012 nên Knight phải deploy phần mềm SMARS mới, và chỉ có khoảng **6 tuần** để chuẩn bị.

**Diễn biến (slide 31):**

| Thời điểm | Sự kiện |
|---|---|
| 27/7 | Deploy SMARS mới lên 8 server, **thủ công** |
| 27/7 | **1 server bị sót**, script **fail im lặng** |
| 1/8, 8:01 | **97 email lỗi** được gửi đi, không ai đọc |
| 9:30 | Thị trường mở cửa. Server sót chạy code cũ: flag mới nghĩa là "RLP", nhưng code cũ hiểu là "**Power Peg**" |
| 9:30–9:31 | Hàng triệu lệnh ngoài ý muốn |
| 9:34 | NYSE thấy khối lượng bất thường, gọi Knight |
| **10:15** | Mới tắt được, sau **45 phút** |

**Thiệt hại (slide 32):** **440 triệu USD** lỗ · 4 triệu lệnh khớp trên 154 mã · 397 triệu cổ phiếu · cổ phiếu Knight **mất 75%** · cần 400 triệu USD cứu trợ khẩn cấp · bị GETCO mua lại (12/2012) · SEC phạt 12 triệu USD · cái tên Knight biến mất năm 2017.

**6 nguyên nhân gốc (slide 33) và cách chữa tương ứng (slide 34):**

| Nguyên nhân | Cách chữa |
|---|---|
| Deploy thủ công, không review, không checklist | **Tự động hoá deploy** (CI/CD) |
| Script **fail im lặng** | Deploy phải **xác minh** từng node, fail thì dừng to |
| **Dead code** để lại | **Xoá dead code**: code không dùng là nợ, không phải tài sản |
| **Tái dùng flag** cũ | Không bao giờ tái dùng flag hay config key; config cũng phải version |
| Cảnh báo bằng email | **Alert tự động** có người trực |
| Không có **kill switch** | Kill switch và quy trình xử lý sự cố được **viết sẵn** |

> *"Technology breaks. It ain't good."* (Thomas Joyce, CEO Knight Capital)

## 🧩 Trực giác / Ví dụ

- Hai trong năm loại nợ của [[hidden-technical-debt]] (**pipeline jungles / dead code** và **configuration debt / flag**) đủ giết một công ty 17 năm tuổi trong chưa đầy 1 giờ.
- Bản ML của vụ này: deploy model mới lên 7/8 replica, replica còn lại vẫn dùng **feature cũ với ý nghĩa khác**. Không có exception nào, chỉ có dự đoán sai hàng loạt.

## ⚙️ Khi nào dùng / Ứng dụng

- Chuyển toàn bộ bảng trên thành checklist cho mọi lần deploy: [[checklist-deploy-an-toan]].

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- Vì sao case này nằm trong môn MLOps dù không có ML? Vì hệ ML **cũng là phần mềm**, và hỏng còn **âm thầm hơn**: model sai không làm crash, chỉ trả số sai.
- 🚩 Slide 31 ghi "97 error emails sent at 8:01am". Theo báo cáo SEC, các email này được gửi **trước giờ mở cửa** và có tiêu đề "Power Peg disabled". Chúng cảnh báo đúng chỗ lỗi nhưng không được coi là cảnh báo. Bài học: **kênh cảnh báo sai thì cũng như không có cảnh báo**.

---

## 🔗 Liên kết
- **Tiền đề:** [[deployment-va-monitoring]] · [[hidden-technical-debt]]
- **Dẫn tới:** [[checklist-deploy-an-toan]] · [[khi-nao-dung-ml]]
- **Liên quan:** [[nguyen-tac-swe-cho-ml]]

## 📚 Nguồn
- L1 slide 29–34
- SEC, *Administrative Proceeding File No. 3-15570* (10/2013)
