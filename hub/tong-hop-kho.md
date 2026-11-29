# 🩺 Tổng hợp & sức khoẻ toàn kho

> Ảnh chụp toàn bộ Second Brain tại một thời điểm: có gì, học tới đâu, chỗ nào hỏng, nên làm gì tiếp.
> Số liệu lấy từ `npm run check` cộng với một lần quét sâu (tên file, frontmatter, prev/next hai chiều, link liên môn).

**Quét lúc:** 2026-11-28 · **Quay lại:** [[MASTER|🏠 MASTER]] · [[map-lien-mon|🗺️ Bản đồ liên môn]] · [[nguon-chua-xu-ly|📥 Backlog]]

---

## 1. Toàn cảnh

**452 note · 9 vault · 9 project · 2561 cạnh đồ thị · 215 cạnh liên môn**

| Vault | Môn | Note | ✅ | 🟡 | ⬜ | Nhánh có note | Hub cập nhật | Note viết trong khoảng |
|---|---|---:|---:|---:|---:|---|---|---|
| `ml` | Machine Learning | 86 | 0 | 68 | 18 | 6/6 | 2026-07-05 | 06-14 → 08-10 |
| `dl` | Deep Learning | 124 | 123 | 1 | 0 | 9/9 | 2026-11-28 | 08-02 → 11-28 |
| `nckh` | Nghiên cứu khoa học | 51 | 51 | 0 | 0 | 10/10 | 2026-08-09 | — |
| `dsp` | Digital Signal Processing | 21 | 0 | 21 | 0 | 5/5 | 2026-08-10 | 08-10 |
| `ivp` | Image & Video Processing | 65 | 0 | 65 | 0 | 10/10 | 2026-08-10 | 08-10 |
| `iot` | IoT Application Dev (IAD591) | 57 | 3 | 54 | 0 | 8/8 | 2026-11-15 | 10-24 → 11-15 |
| `triet` | Triết học Mác–Lênin | 21 | 0 | 21 | 0 | **5/10** | 2026-09-20 | 09-12 → 09-20 |
| `tamly` | Tâm lý học | 2 | 0 | 2 | 0 | **2/13** | 2026-09-12 | 09-12 |
| `mlops` | MLOps (DDM501) | 25 | 0 | 25 | 0 | 6/6 | 2026-11-29 | 11-28 → 11-29 |
| **Tổng** | | **452** | **177** | **257** | **18** | | | |

**Đọc bảng thế nào:**
- Chỉ **40%** note ở trạng thái ✅, và gần như toàn bộ số đó thuộc `dl` + `nckh` (hai vault được viết một mạch rồi đánh dấu xong).
- **`ml` là chỗ yếu nhất**: 0 note ✅, 18 note ⬜. Đây lại là nền của `dl`, `mlops`, `dsp`, nên là chỗ **đáng ôn nhất**.
- `dsp`, `ivp` đã dựng đủ nhánh nhưng toàn 🟡, nghĩa là đã chưng cất xong mà chưa ôn lại.
- `triet` mới phủ 5/10 nhánh, `tamly` mới phủ 2/13 nhánh, tức hai vault này **mới có khung**.
- Ba môn **đang học**: `iot`, `mlops`, `nckh` (luận văn).

---

## 2. Sức khoẻ kỹ thuật

| Chỉ số | Kết quả | Đánh giá |
|---|---|---|
| Tên file sai quy ước `^[a-z0-9-]+\.md$` | **0** | ✅ |
| Note không có frontmatter | **0** | ✅ |
| Note thiếu `branch`/`order` | **6** | 🟡 xem §2.3 |
| Link gãy | **26 link → 22 đích** | 🟡 toàn bộ ở `triet`/`tamly`, xem §2.1 |
| `prev`/`next` không hai chiều | **32 cặp** | 🟡 xem §2.2 |
| Note mồ côi | **1** — `dl/bon-muc-nlp` | 🟡 |
| Test app | **69/69 pass** | ✅ |

### 2.1 Link gãy: 26 link, đều là note **dự kiến viết** ở `triet` và `tamly`

Đây không phải lỗi gõ sai. Mỗi link là một khái niệm đã cắm chỗ trong lộ trình nhưng chưa viết note.

| Vault | Đích chưa có note (← note đang trỏ tới) |
|---|---|
| `triet` (9) | `thuc-tien` · `hai-giai-doan-nhan-thuc` · `giao-dieu-va-xet-lai` (← `chan-ly`, `vai-tro-cua-thuc-tien`) · `bien-chung-va-sieu-hinh` (← `chan-ly`) · `duy-vat-va-duy-tam` · `khai-niem-triet-hoc` · `nguon-goc-triet-hoc` · `van-de-co-ban-cua-triet-hoc` · `hai-chuc-nang-the-gioi-quan-va-phuong-phap-luan` (← `the-gioi-quan`) |
| `tamly` (8) | `khung-hoang-tai-lap` · `mo-hinh-sinh-tam-xa` · `quy-gian-luan-va-toan-the-luan` · `thuc-chung-va-dien-giai` (← `da-nguyen-luan-ly-thuyet`) · `vygotsky-van-hoa-lich-su` · `leontiev-thuyet-hoat-dong` · `noi-hoa` · `weird-samples` (← `tam-ly-la-su-phan-anh`) |
| Liên môn (5 link) | `triet/chan-ly`, `triet/vai-tro-cua-thuc-tien` → `tamly/khung-hoang-tai-lap` · `tamly/da-nguyen-luan-ly-thuyet` → `triet/thuc-tien` · `tamly/tam-ly-la-su-phan-anh` → `triet/ban-chat-cua-y-thuc`, `triet/bien-chung-ttxh-ytxh` |

> 💡 Chỉ cần viết **`triet/thuc-tien`** và **`triet/hai-giai-doan-nhan-thuc`** là gỡ được 5 link cùng lúc. Hai note này cũng đã được ghi là việc dở của P15. Viết thêm **`tamly/khung-hoang-tai-lap`** là gỡ thêm 3 link nữa.

### 2.2 `prev`/`next` lệch: 32 cặp

Quy ước §12 của `CONVENTIONS.md` là *"nối prev/next **hai chiều**"*. Có 32 chỗ note A ghi `next: [B]` nhưng B không ghi `prev: [A]`.

| Vault | Số cặp | Ví dụ |
|---|---:|---|
| `ml` | 19 | `adam-optimizer → loss-function` · `bias-variance → regularization` · `dinh-ly-bayes → naive-bayes` · `entropy → xac-suat`… |
| `triet` | 8 | 3 trong số đó trỏ tới note chưa tồn tại (`chan-ly → giao-dieu-va-xet-lai`, `the-gioi-quan → khai-niem-triet-hoc`, `vai-tro-cua-thuc-tien → hai-giai-doan-nhan-thuc`) |
| `dl` | 2 | `bert → show-attend-tell` · `pipeline-text-to-tensor → thuc-hanh-imdb-simplernn` |
| `ivp`, `iot`, `tamly` | 1 mỗi vault | `anh-so-la-gi → ba-tang-xu-ly-anh` · `so-do-nguon-2s → arduino-la-gi` · `tam-ly-la-su-phan-anh → vygotsky-van-hoa-lich-su` (chưa có) |

Phần lớn là **nhánh rẽ**: một note dẫn tới nhiều note, và note đích chỉ ghi lại tiền đề chính của nó. App vẫn chạy bình thường, nhưng nút "← trước" trong lộ trình sẽ bị thiếu. **Sửa được tự động**: thêm slug nguồn vào `prev` của note đích (29 cặp có đích tồn tại).

### 2.3 Note thiếu `branch`/`order`

- `ml`: `dinh-huong-hoc` · `eda-checklist` · `note` · `template-checklist`. Đây là note **meta hoặc checklist**, không thuộc nhánh kiến thức nào. Riêng `eda-checklist` còn **không có trong hub** `SECOND_BRAIN_ML`.
- `nckh`: `gap-analysis` · `table-characteristics`. Đây là note tổng hợp của đề tài, không phải tóm tắt paper.

→ Nên đặt chúng vào một nhánh "meta" riêng hoặc để như hiện tại. Thiếu `order` thì note vẫn hiển thị, chỉ không có số thứ tự trong lộ trình.

### 2.4 Field `sources` trống

| Vault | Note thiếu `sources` |
|---|---|
| `dl` | 124/124 (nguồn slide được ghi trong thân note, không ghi ở YAML) |
| `ml` | 58/86 |
| `nckh` | 49/51 (với note tóm tắt paper thì chính paper là nguồn, nên chấp nhận được) |
| `tamly` | 1/2 |
| `dsp`, `ivp`, `iot`, `triet`, `mlops` | 0 ✅ |

Trường này không làm hỏng app, nhưng thiếu nó thì **không truy được note nào đến từ slide nào**. Đó chính là lý do mục "📑 Slide gốc" được thêm vào hub ở P15.2.

---

## 3. Tài liệu bị cũ (số liệu lệch so với thực tế)

| File | Đang ghi | Thực tế | Xử lý |
|---|---|---|---|
| `hub/MASTER.md` | thiếu dòng `triet`, `tamly`; `iot` 32 note; `dl` 123 | `iot` 57, `dl` 124 | ✅ **đã sửa** trong lần quét này |
| `README.md` | cây thư mục thiếu `triet`, `tamly`; `iot` 32, `dl` 123 | như trên | ✅ **đã sửa** |
| `CONVENTIONS.md` | bảng vault ID thiếu `triet`, `tamly` | 9 vault | ✅ **đã sửa** |
| `hub/lo-trinh-tong.md` | "kiến thức nằm rải ở **6 vault**", chưa có `mlops` | 9 vault | ✅ **đã sửa**: thêm `mlops` vào sơ đồ |
| `hub/nguon-chua-xu-ly.md` | `iot` "3/4 xong → 26 note" | 57 note, 7 file inbox | ⬜ cần viết lại mục `iot` |
| `PROGRESS.md` › *Việc còn dở* | "ML 26 link chết: `adam-optimizer`, `svd`, `knn`…" | các note đó **đã có**; `ml` không còn link chết | ⬜ mục này từ P2, đã lỗi thời |
| `PROGRESS.md` › *RESUME* | "271 link gãy (đếm bằng Python tạm)" | đếm bằng tool thật là **26** | ⬜ cập nhật con số |
| `PROGRESS.md` › *Hai cái bẫy* | "Máy này không có Node.js" | máy hiện tại **có** Node, `npm test` chạy được | ⬜ ghi rõ là bẫy của máy khác |
| Hub `ml` | cập nhật 2026-07-05 | | 🟡 lâu nhất kho |

---

## 4. Backlog chưng cất còn lại

| Nguồn | Trạng thái |
|---|---|
| `iot/_inbox/` (7 file) | Phần lớn đã chưng cất. Textbook Andy King mới có mục lục; chương 1, 6 đã trích |
| `dsp/_inbox/`, `ivp/_inbox/` | ✅ xong từ 2026-08-10 (file thô giữ lại để đối chiếu) |
| `triet/slides/` (giáo trình + `.txt`) | 🟡 5/10 nhánh có note |
| `tamly` | 🟡 mới 2 note trên 13 nhánh dự kiến |
| `mlops` | ✅ Lesson 01 + buổi ôn tập; chờ Lesson 02 |

## 5. Project (9 thẻ)

- ✅ **Xong (6):** ViIC (CIDEr 119.95) · Super-Resolution · DSP UrbanSound · PM nhóm 4 · SEM hội thảo · Coursera Agile
- 🟡 **Đang làm (2):** HarnessEval (luận văn NCKH) · NullPet (robot ESP32 + MCP, môn IoT)
- ⏸️ **Dừng (1):** IVP enhancement suite
- 💡 Môn `mlops` **chưa có thẻ project**. Project cuối kỳ (40% điểm) nên có thẻ khi bắt đầu làm.

---

## 6. Việc nên làm tiếp (xếp theo lợi ích / công sức)

| # | Việc | Công sức | Lợi ích |
|---|---|---|---|
| 1 | Viết `triet/thuc-tien`, `triet/hai-giai-doan-nhan-thuc`, `tamly/khung-hoang-tai-lap` | 3 note | Gỡ **8/26** link gãy; nhánh E của `triet` liền mạch |
| 2 | Tự động nối `prev`/`next` hai chiều (29 cặp) | 1 script | Nút điều hướng lộ trình đủ ở `ml` |
| 3 | **Ôn `ml`**: đẩy 18 note ⬜ lên 🟡, rồi dần lên ✅ | dài | Nền của `dl`, `mlops`, `dsp` |
| 4 | Dọn `PROGRESS.md` (mục *Việc còn dở* + *RESUME*) và mục `iot` của `nguon-chua-xu-ly` | 30 phút | Session sau không bị số liệu cũ dẫn sai |
| 5 | Đặt nhánh "meta" cho 6 note thiếu `order`; đưa `eda-checklist` vào hub `ml` | 15 phút | Không còn note "lơ lửng" |
| 6 | Nối `dl/bon-muc-nlp` vào lộ trình (đang mồ côi) | 5 phút | |
| 7 | Đánh dấu ✅ cho `dsp`, `ivp` sau khi ôn | theo kỳ thi | Dashboard phản ánh đúng tiến độ |

> Chạy lại bản quét: `cd app && npm run check`, kèm `node check-links.js ../vaults/<id>` cho từng vault.
