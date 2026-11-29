# 🏠 MASTER — Second Brain tổng hợp

> Trang chủ của toàn bộ kho kiến thức. Từ đây đi tới mọi môn, mọi project, mọi ghi chú.

**Cập nhật:** 2026-11-28 · **Tổng:** 454 note · 9 vault · 9 project · 215 cạnh liên môn
**Sức khoẻ kho:** [[tong-hop-kho|🩺 Tổng hợp & sức khoẻ toàn kho]] (quét 2026-11-28)
**Chạy web:** `cd app && npm start` → http://localhost:5173

---

## 📚 Các vault

| Vault | Môn | Note | Tiến độ | Nhánh | Hub |
|---|---|---:|---|---:|---|
| `ml` | Machine Learning | **86** | ⬜18 · 🟡68 | 6 | [[../vaults/ml/SECOND_BRAIN_ML\|→ vào]] |
| `dl` | Deep Learning | **124** | ✅123 · 🟡1 | 9 | [[../vaults/dl/SECOND_BRAIN_DL\|→ vào]] |
| `nckh` | Nghiên cứu khoa học | **51** | ✅51 | 10 | [[../vaults/nckh/SECOND_BRAIN_NCKH\|→ vào]] |
| `dsp` | Digital Signal Processing | **21** | 🟡21 | 5 | [[../vaults/dsp/SECOND_BRAIN_DSP\|→ vào]] |
| `ivp` | Image & Video Processing | **65** | 🟡65 | 10 | [[../vaults/ivp/SECOND_BRAIN_IVP\|→ vào]] |
| `iot` | IoT Application Development | **57** | ✅3 · 🟡54 | 8 | [[../vaults/iot/SECOND_BRAIN_IOT\|→ vào]] |
| `triet` | Triết học Mác–Lênin | **21** | 🟡21 | 10 (5 có note) | [[../vaults/triet/SECOND_BRAIN_TRIET\|→ vào]] |
| `tamly` | Tâm lý học | **2** | 🟡2 | 13 (2 có note) | [[../vaults/tamly/SECOND_BRAIN_TAMLY\|→ vào]] |
| `mlops` | MLOps — ML in Production (DDM501) | **27** | 🟡27 | 7 | [[../vaults/mlops/SECOND_BRAIN_MLOPS\|→ vào]] |

> `dl` và `nckh` toàn ✅ vì được viết một mạch rồi đánh dấu xong.
> `ml` có 0 note ✅, 68 🟡 và 18 ⬜. Đây là chỗ đáng ôn lại nhất, vì nó là nền của `dl`, `mlops`, `dsp`.
> `iot` là môn **đang học** (kỳ 2026-10): đã có Part 1, Part 2, Practice 6.5 và textbook ch. 1, 6. Nhánh G (MQTT) chờ slide Part 3.
> `triet` và `tamly` mới có khung: 26 link gãy của toàn kho đều là note dự kiến viết ở hai vault này.
> `mlops` là môn **đang học** (từ 2026-11-28): mới có Lesson 01 (Intro to ML in Production). Mỗi bài mới sẽ thêm nhánh. Repo slide là private `haihpse150218/mlops`.

## 📦 Project

**9 thẻ** → [[../projects/INDEX|xem bảng tổng]]

Nổi bật: [[../projects/viic-image-captioning|ViIC]] (CIDEr 119.95) · [[../projects/image-super-resolution|Siêu phân giải x4]] (8 phương pháp × 4 benchmark) · [[../projects/harness-eval-nckh|HarnessEval]] (luận văn, đang làm) · [[../projects/nullpet|NullPet]] (robot pet ESP32 + MCP, đang làm)

## 🗺️ Bản đồ liên môn

[[map-lien-mon|→ Cầu nối giữa các môn]] — chỗ cùng một ý xuất hiện ở nhiều môn dưới tên khác nhau.

## 🧭 Lộ trình học xuyên môn

[[lo-trinh-tong|→ Học theo thứ tự nào]] — từ toán nền → ML → DL → chuyên ngành → NCKH.

## 📥 Còn dở

[[nguon-chua-xu-ly|→ Backlog chưng cất]] — inbox DSP/IVP đã xong; `iot` còn textbook 420 trang chờ trích theo buổi học.

---

## 🚦 Bắt đầu từ đâu

| Bạn muốn | Đi đây |
|---|---|
| Ôn lại một khái niệm cụ thể | Mở web, gõ vào ô tìm kiếm |
| Học một môn từ đầu | Hub của vault đó → mục **🧭 Lộ trình đọc** |
| Xem mình đang hổng chỗ nào | Web → tab **Dashboard** |
| Nhớ lại một project đã làm | [[../projects/INDEX]] |
| Viết note mới | `templates/_TEMPLATE-atomic-note.md` + đọc `CONVENTIONS.md` §12 |
| Chưng cất note thô | [[nguon-chua-xu-ly]] mục 4 — quy trình 8 bước |

---

## 🏗️ Kho này tổ chức thế nào

```
Second-brain/
├── vaults/        ZONE 1 — note nguyên tử, PHẲNG 1 cấp, app đọc, lên graph
├── hub/           ZONE 2 — MOC liên môn (chính là chỗ bạn đang đứng)
├── projects/      ZONE 3 — thẻ tham chiếu project (KHÔNG chứa code)
├── templates/     5 mẫu note
├── app/           web app (Node thuần, không framework)
└── dist/          index tĩnh để deploy
```

**Ba luật quan trọng nhất** (đầy đủ ở `CONVENTIONS.md`):

1. **Tên file phải khớp `^[a-z0-9-]+\.md$`.** Sai định dạng → app bỏ qua **im lặng**, note biến mất mà không báo lỗi. Đây là lỗi số 1 dễ mắc.
2. **Vault phẳng 1 cấp.** Note nằm trong thư mục con thì app không thấy. `_inbox/` và `_archive/` cố ý nằm ngoài tầm đọc.
3. **YAML frontmatter thắng, dòng đậm là dự phòng.** Giữ cả hai để 180 note viết trước khi có schema vẫn chạy nguyên.

## 🌐 Repo liên quan

| Repo | Vai trò |
|---|---|
| [My-second-braind](https://github.com/haihpse150218/My-second-braind) | **Kho này** · bản web: https://haihpse150218.github.io/My-second-braind/ |
| [machine-learning](https://github.com/haihpse150218/machine-learning) | **Nguồn gốc kho** — `note/` → [[../vaults/ml/SECOND_BRAIN_ML\|vault ml]], `secondbrain-app/` → `app/` |
| [DSP501](https://github.com/haihpse150218/DSP501) | → [[../projects/dsp-urbansound]] |
| [Super-Resolution](https://github.com/haihpse150218/Super-Resolution) | → [[../projects/image-super-resolution]] |
| [img_video_processing](https://github.com/haihpse150218/img_video_processing) | → [[../projects/ivp-enhancement-suite]] |
| [Methods-of-Learning-and-Scientific-Research](https://github.com/haihpse150218/Methods-of-Learning-and-Scientific-Research) | → [[../projects/harness-eval-nckh]] |
| [DoAn-ViIC](https://github.com/haihpse150218/DoAn-ViIC) 🔒 | → [[../projects/viic-image-captioning]] — **private** |

Bảng đầy đủ kèm ghi chú: [[../projects/INDEX]].

## 🔗 Quy ước liên kết

| Kiểu | Cú pháp |
|---|---|
| Cùng vault | `[[gradient-descent]]` |
| Liên môn | `[[dl/attention-qkv]]` |
| Ra ngoài kho | `[Notebook](D:\MSA-FPT\...)` — đường dẫn **tuyệt đối** |

Trạng thái: ⬜ Chưa học · 🟡 Đang học · ✅ Đã nắm · 🔁 Cần ôn

---

## 📄 Tài liệu kho

| File | Nội dung |
|---|---|
| `CONVENTIONS.md` | Đặc tả schema — nguồn sự thật duy nhất |
| `PROGRESS.md` | Nhật ký dựng kho + checkpoint |
| `README.md` | Cách dùng & cách chạy |
