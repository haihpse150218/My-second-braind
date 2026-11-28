---
slug: ml-decision-framework
title: ML Decision Framework — 4 câu hỏi có/không
vault: mlops
type: concept
branch: D
order: 2
status: learning
tags: [mlops, quyet-dinh, checklist]
prev: [khi-nao-dung-ml]
next: [vai-tro-ds-mle-de]
related: [dinh-nghia-bai-toan-ml]
sources: ["FSB_Lesson_01_Introduction_ML_Production.pptx"]
created: 2026-11-28
---

# ML Decision Framework — 4 câu hỏi có/không

> Tóm tắt 1 câu: hỏi lần lượt 4 câu, **chỉ cần một câu "Không" là dừng**: dùng giải pháp đơn giản hơn. **Cả 4 đều "Có"** thì mới *cân nhắc* ML.

**Ngày tạo:** 2026-11-28
**Trạng thái:** 🟡 Đang học
**📖 Lộ trình:** Nhánh D · #2 ← cần [[khi-nao-dung-ml]] · → kế tiếp [[vai-tro-ds-mle-de]]
**Chủ đề cha:** [[SECOND_BRAIN_MLOPS]]
**Tags:** #mlops #quyet-dinh #checklist

---

## 💡 Ý chính (slide 28)

```
Định nghĩa được success metric?      ── Không ──►┐
        │ Có                                     │
Dữ liệu có sẵn & đủ?                 ── Không ──►┤
        │ Có                                     ├──► ❌ Đừng dùng ML
Quá phức tạp cho rule đơn giản?      ── Không ──►┤      (dùng cách đơn giản hơn)
        │ Có                                     │
Sai sót có chấp nhận được?           ── Không ──►┘
        │ Có (cả 4)
        ▼
  ✅ Cân nhắc giải pháp ML
```

## 🧩 Trực giác / Ví dụ

| Bài | Metric? | Data? | Phức tạp? | Sai ok? | Kết luận |
|---|---|---|---|---|---|
| Gợi ý phim | ✓ CTR, giờ xem | ✓ log | ✓ | ✓ | ML |
| Tính thuế | ✓ | ✓ | ✗ có công thức | ✗ | Rule |
| Chẩn đoán ung thư từ X-quang | ✓ | 🟡 ít nhãn | ✓ | ✗ | ML **hỗ trợ** bác sĩ, không tự quyết |
| Startup mới, chưa có user | ✓ | ✗ | ✓ | ✓ | Rule hoặc heuristic trước, **thu data**, ML sau |

## ⚙️ Khi nào dùng / Ứng dụng

- Đặt sơ đồ này vào slide 1 của proposal project để trả lời câu "vì sao dùng ML".
- Kết quả "✅" chỉ có nghĩa là **cân nhắc**. Vẫn phải qua bước so chi phí với giá trị (ô "Cost of ML system exceeds business value" ở [[khi-nao-dung-ml]]).

## ⚠️ Lỗi thường gặp / Điều dễ nhầm

- 🚩 Sơ đồ của slide **thiếu 2 tiêu chí** mà chính slide 27 nêu: **chi phí so với giá trị** và **có người bảo trì không**. Nên coi đó là câu 5 và câu 6.
- Câu "sai sót có chấp nhận được" thường bị trả lời "Không" quá vội. Hãy hỏi lại: **có thiết kế được để sai thì sửa được không?** (human-in-the-loop, ngưỡng tin cậy, fallback về rule)

---

## 🔗 Liên kết
- **Tiền đề:** [[khi-nao-dung-ml]]
- **Dẫn tới:** [[vai-tro-ds-mle-de]]
- **Liên quan:** [[dinh-nghia-bai-toan-ml]]
- **Liên môn:** [[ml/chon-mo-hinh]] (sau khi đã quyết dùng ML thì chọn model nào)

## 📚 Nguồn
- L1 slide 28
