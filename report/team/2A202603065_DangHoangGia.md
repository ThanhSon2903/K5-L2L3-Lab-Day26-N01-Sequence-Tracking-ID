# Báo cáo cá nhân — DangHoangGia-<MSSV_4>

## 1. Thông tin thành viên

- Họ tên: Đặng Hoàng Gia
- MSSV: 2A202603065
- Email: danghoanggia123@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): <frame_dau_4>–<frame_cuoi_4> (ví dụ 18–24, có gối 1 frame)
- Vai trò trong nhóm: Thành viên (đối chiếu `TEAM.md`)

## 2. Phần việc phụ trách

Gán cuboid 3D ở khúc cuối chuỗi 25 frame, đối chiếu trạng thái che khuất (`Occluded (Q)`, `Outside (O)`, `occlusion (0/1/2)`), kiểm chéo và đồng bộ `gid` ở Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu quy ước gán và ghi chú các trường hợp khuất/ra khỏi khung nhìn.
- **Phase 1 (cuboid):** Xuất `nop_bai/p1/4.json` và giữ bản gốc `nop_bai/p1/goc/4.json`.
- **Kiểm chéo & sửa lỗi:** Rà `khac_biet_p1.csv` cùng nhóm, cập nhật `KIEM_CHEO.md` và đối chiếu `QUYET_DINH.md`.
- **Phase 2 (tracking & `gid`):** Tạo Track bằng `M`, cấp/đối chiếu `gid` theo `SO_ID.csv`, kiểm tra chuyển tiếp qua 25 frame và lưu `nop_bai/p2/4.json` + `nop_bai/p2/goc/4.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Dùng đúng `Occluded (Q)` và `Outside (O)` cho vật tạm khuất ở cuối chuỗi giúp giữ mạch tracking liên tục thay vì tạo ID mới không cần thiết.