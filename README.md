# ADV_K24_S05-B8 — Số lịch trong ngày trên màn Phòng họp

Bài tập Session 05 — Bài 08 (`K24_AIDD_Session05_Ex08`).

## Cấu trúc thư mục

- `K24_AIDD_Session05_Ex08/app/`: Ứng dụng đặt phòng họp đã bổ sung ô chọn ngày (mặc định `14/12/2026`) và hiển thị số lịch chưa hủy trong ngày trên từng thẻ phòng.
- `K24_AIDD_Session05_Ex08/ai-log.md`: Nhật ký giao việc theo mẫu.
- `K24_AIDD_Session05_Ex08/evidence/`: Ảnh chụp màn hình kiểm thử đối chiếu bảng và luồng hủy/đặt lịch.

## Cách chạy ứng dụng

```text
cd K24_AIDD_Session05_Ex08/app
npm install
npm run server
npm run dev
```

Mở trình duyệt tại `http://localhost:5190`. Xem dữ liệu đặt phòng bằng `npm run show:bookings`.
