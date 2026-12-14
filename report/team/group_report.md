# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: N01 (đối chiếu lại tên hiển thị trong `TEAM.md`)
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm triển khai theo 5 mốc trong [CHECKPOINTS.md](https://github.com/ThanhSon2903/K5-L2L3-Lab-Day26-N01-Sequence-Tracking-ID/blob/main/CHECKPOINTS.md#checkpoints) trên chuỗi 25 frame (0–24), 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), phạm vi 40 m và ≥ 10 điểm LiDAR. Ở buổi hiệu chỉnh **frame 0** và **frame 12** (CP2), các thành viên gán độc lập rồi đối chiếu số lượng vật, lớp, kích thước và hướng mũi khối; các quy ước bổ sung được chốt trong `QUYET_DINH.md` (căn đáy chạm mặt đường, quy tắc gối 1 frame giữa hai khúc kề nhau, phân biệt ID tự đánh của CVAT với `gid` chung, và cách dùng `Occluded (Q)`, `Outside (O)`, `occlusion (0/1/2)`).

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 12 | 0 | Lệch/thiếu khối ở frame gối (ví dụ frame 9 chỉ có người 2 gán) |
| Phase 2 (`khac_biet_p2.csv`) | <điền số> | 0 | Thiếu `gid`, khác `gid`, một `gid` cho hai khối hoặc một `gid` có nhiều lớp |

## 4. Ba ca khó nhất

1. **Frame 9 — 12 khối (`Pedestrian`, `Car`, `Cyclist`) chỉ có người 2 gán trong `khac_biet_p1.csv`:** Ý kiến chia giữa việc giữ nguyên khối của người 2 hay loại bỏ vì khúc lân cận không thấy rõ. Nhóm đối chiếu `KIEM_CHEO.md`, thống nhất giữ các khối đạt ngưỡng LiDAR/khung nhìn và ghi nhận vào `QUYET_DINH.md` để tránh mất vật qua vùng gối.
2. **Vùng gối frame 4, 9, 15 — đồng bộ cuboid sang Track & `gid` (CP4):** Dễ phát sinh lệch ID CVAT nội bộ với `gid` chung của nhóm hoặc đổi màu khi bật *Color by → Instance*. Nhóm chốt cấp `gid` theo `SO_ID.csv` từ người 1 sang người cuối (kể cả vật 1-frame chưa `Merge` được) và kiểm tra lại `nhom_p2.zip` đủ 25 frame.
3. **Vật bị che khuất / ra khỏi khung nhìn — `Occluded (Q)`, `Outside (O)` và `occlusion (0/1/2)`:** Nhầm lẫn giữa đánh dấu tạm khuất trong track và xóa/tách track mới. Nhóm thống nhất dùng `Q`/`O` đúng trạng thái track thay vì tạo `gid` mới khi vật chỉ che khuất ngắn.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung checklist vùng gối bắt buộc vào [GUIDELINE.md](https://github.com/ThanhSon2903/K5-L2L3-Lab-Day26-N01-Sequence-Tracking-ID/blob/main/GUIDELINE.md) và [PHOI_HOP.md](https://github.com/ThanhSon2903/K5-L2L3-Lab-Day26-N01-Sequence-Tracking-ID/blob/main/PHOI_HOP.md): kiểm tra đủ khối + `gid` trước khi chạy `tools/ghep.py` ở cả hai phase.
- Chuẩn hóa quy ước đặt tên file xuất/chép (`nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json` và bản gốc trong `goc/`) để tránh nhầm đường dẫn khi chạy `kiem_tra.py`.
- Giữ quy trình kiểm chéo theo vòng tròn kết hợp rà `git status --short` trước mỗi lần push (không để `.zip` tạo thêm ngoài `cvat/` hay thư mục giải nén).