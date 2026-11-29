---
slug: khi-nao-dung-ml
title: Khi nào nên (và không nên) dùng ML
vault: mlops
type: concept
branch: D
order: 1
status: learning
tags: [mlops, quyet-dinh, checklist]
prev: [knight-capital]
next: [ml-decision-framework]
related: [dinh-nghia-bai-toan-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# Khi nào nên (và không nên) dùng ML

> Tóm tắt 1 câu: dùng ML khi pattern **quá phức tạp để viết rule**, **thay đổi theo thời gian**, có **đủ dữ liệu**, và **sai được thì sửa được**. Đừng dùng khi rule đơn giản đã giải được, khi cần giải thích tuyệt đối, khi sai là thảm hoạ, hoặc khi **không có người bảo trì**.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #1 ← cần [[knight-capital]] · → kế tiếp [[ml-decision-framework]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #quyet-dinh #checklist

---

## 💡 Ý chính

| ✓ Nên dùng ML (slide 26) | ✗ Không nên (slide 27) |
|---|---|
| Pattern quá phức tạp để lập trình tường minh | **Rule đơn giản** đã giải tốt |
| Dự đoán từ dữ liệu lịch sử | Dữ liệu **thiếu hoặc kém** |
| Môi trường **thay đổi**, cần thích nghi | Cần **giải thích tuyệt đối** (quy định pháp lý) |
| Quy mô quá lớn cho xử lý thủ công | Sai thì **hậu quả thảm khốc** |
| Có đủ dữ liệu **có nhãn** | Bài đã có **lời giải biết trước** |
| **Sai được, sửa được** | Chi phí hệ ML **> giá trị kinh doanh** |
| Định nghĩa được metric thành công | **Không có người bảo trì** |
| *VD: recommendation, fraud, nhận diện ảnh, NLP, dự báo nhu cầu* | *VD: tính thuế, sắp xếp, validate đơn giản, workflow tất định* |

## 🧩 Trực giác / Ví dụ

- **Tính thuế TNCN:** luật đã ghi rõ công thức, nên viết `if` là xong. Dùng ML ở đây là tự tạo ra sai số.
- **Lọc spam:** kẻ spam đổi chiêu mỗi tuần, rule không theo kịp, có hàng tỉ email có nhãn (người dùng bấm "spam"), lọt một cái thì không chết ai. Mọi tiêu chí ✓ đều thoả.
- **"Không có người bảo trì"** là tiêu chí hay bị quên nhất. Theo [[vong-doi-ml-production]], 70–80% công sức nằm **sau** deploy. Không có người thì model mục dần ([[data-drift-model-decay]]).

## ⚙️ Khi nào dùng / Ứng dụng

- Trước mọi proposal: đi qua cột ✗ trước. Một ô ✗ đúng đã đủ để dừng, hoặc ít nhất phải bắt đầu bằng baseline rule.
- Gộp các tiêu chí thành cây quyết định 4 câu: [[ml-decision-framework]].

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- "Cần giải thích được" **không** có nghĩa là cấm ML. Nó có nghĩa là chọn model giải thích được (logistic regression, cây quyết định nông), hoặc dùng ML để hỗ trợ con người quyết định chứ không để ML quyết định thay.
- "Sai là thảm hoạ" (y tế, phanh xe tự lái) vẫn có ML trong đó, nhưng phải có **con người trong vòng lặp** và **lớp rule an toàn** bọc bên ngoài.

## 🏷️ "Đủ dữ liệu có nhãn": đủ NHIỀU chưa đủ, phải đủ ĐÚNG

Bàn trên lớp (2026-11-29): tiêu chí này hiện **rất nguy hiểm**. Người gán nhãn thường không phải chuyên gia, nên không ai dám train trên nhãn đó. Còn thuê chuyên gia thì đắt. Đây là hạn chế "thiếu chuyên gia, chi phí cao" của ML ([[tu-ml-den-dl]]), chỉ dời từ khâu chọn feature sang khâu **gán nhãn**.

- **Garbage in, garbage out:** nhãn sai (*label noise*) thì model học thuộc luôn cái sai.
- 🚩 Kết luận "vậy nên dùng unsupervised" **chưa đúng**. Unsupervised chỉ tìm **cấu trúc** (gom cụm, phát hiện bất thường), không biết **tên** của cụm. Bài toán cần đầu ra "bệnh / không bệnh" thì vẫn phải có nhãn ở một bước nào đó.

| Cách | Ý tưởng | Đỡ được gì |
|---|---|---|
| **Transfer learning** | Mượn model đã train sẵn, fine-tune với ít nhãn ([[on-tap-transfer-learning]]) | Cần **ít nhãn** hơn |
| **Self-supervised** | Model tự tạo bài tập từ data chưa có nhãn (che chữ rồi đoán, như [[dl/bert]]), sau đó fine-tune | Tận dụng **data chưa nhãn** |
| **Semi-supervised** | Ít nhãn chuẩn + nhiều data chưa nhãn; model gán nhãn tạm (*pseudo-label*) | Giảm số nhãn phải thuê |
| **Active learning** | Model chọn mẫu **nó phân vân nhất**, chỉ gửi mẫu đó cho chuyên gia | Chỉ trả tiền cho mẫu đáng gán |
| **Kiểm soát chất lượng nhãn** | Nhiều người gán cùng mẫu, đo độ đồng thuận (*inter-annotator agreement*); chuyên gia chỉ duyệt mẫu bất đồng; có tập đáp án chuẩn để chấm người gán | Dùng người không chuyên mà vẫn tin được nhãn |
| **LLM gán nhãn trước** | LLM gán nháp, người sửa | Rẻ, nhanh, vẫn phải kiểm tra |

**Chốt:** nhãn kém thì **đừng bỏ supervised**. Hãy **giảm số nhãn cần có** (transfer / self-supervised / semi-supervised) và **tăng chất lượng nhãn** (active learning, kiểm tra chéo). Unsupervised dùng khi bài toán vốn **không cần nhãn** (phân nhóm khách hàng, phát hiện bất thường).

**Góc MLOps:** nhãn cũng là dữ liệu phải **quản lý version**: ai gán, theo hướng dẫn nào, sửa lần nào. Không thì model tệ đi mà không biết lỗi ở model hay ở nhãn.

---

## 🔗 Liên kết
- **Tiền đề:** [[dinh-nghia-bai-toan-ml]] (câu hỏi "ML Necessity")
- **Dẫn tới:** [[ml-decision-framework]]
- **Liên quan:** [[on-tap-transfer-learning]] · [[tu-ml-den-dl]] (chất lượng nhãn)
- **Liên môn:** [[ml/xac-dinh-van-de]] · [[ml/ai-ml-dl]] · [[ml/logistic-regression]] · [[ml/decision-tree]] (model giải thích được) · [[dl/bert]] (self-supervised)

## 📚 Nguồn
- L1 slide 25–27
- Bài đọc thêm: *Google's Rules of ML*, Rule #1: "Don't be afraid to launch a product without machine learning"
