# Báo cáo Day 21 · DMS (Nhóm g01)

## 1. Số liệu trước và sau sửa nhãn

| Lượt | States | Events | Unknown | Landmarks | Faces | Tổng flags | Blocker | Error | Review |
|---|---|---|---|---|---|---|---|---|---|
| **Before** | 1440 | 6 | 15 | 600 | 12 | 48 | 0 | 12 | 36 |
| **After** | 1440 | 3 | 6 | 600 | 12 | 39 | 0 | 11 | 28 |

- Số lượng `events` giảm từ `6` xuống `3`, `unknown` giảm từ `15` xuống `6`.
- Tổng số flags giảm từ `48` xuống `39` (không còn `blocker`).

## 2. Các ca khó & quyết định phân xử

1. **Clip `g01-c1`:**
   - Sự kiện `eyes_closed` ở biên clip (frame `468–479`, 12 frames) giữ nguyên trạng thái `pending` do bị biên clip cắt.
   - Cụm mắt phải (`matphai`) bị che khuất hoàn toàn bởi tay được chuyển sang `outside` thay vì nội suy.
2. **Clip `g01-c2`:**
   - Bổ sung `driver_id` theo guideline phần 4.1.
   - Frame `119–125`: ca khó khuôn mặt không xuất hiện trong ảnh.
   - Frame `143–161`: điều chỉnh bounding box bao phủ toàn bộ khuôn mặt (`face`).
3. **Clip `g01-c3`:**
   - Frame `282–310` (29 frames): có biểu hiện ngáp nhưng chưa đạt `>= 30 frames` nên không gán `yawn_event = true`.

## 3. Hạn chế

- Một số cờ `BAD_GROUP`, `UNKNOWN_NO_REASON` và `EVENT_UNKNOWN` vẫn còn ở mức `review`/`error` do đặc thù khung hình chuyển tiếp và che khuất một phần.
