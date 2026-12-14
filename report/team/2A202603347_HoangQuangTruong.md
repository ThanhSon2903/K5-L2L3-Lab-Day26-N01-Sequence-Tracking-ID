# Báo cáo cá nhân — HoangQuangTruong-<MSSV_3>

## 1. Thông tin thành viên

- Họ tên: Hoàng Quang Trường
- MSSV: 2A202603347
- Email: hqtruong@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): <frame_dau_3>–<frame_cuoi_3> (ví dụ 12–18, có gối 1 frame)
- Vai trò trong nhóm: Thành viên (đối chiếu `TEAM.md`)

## 2. Phần việc phụ trách

Gán cuboid 3D ở khúc phụ trách, kiểm chéo vùng gối kề cận, theo dõi các ca bất đồng trong `khac_biet_p1.csv` / `khac_biet_p2.csv`, tracking và gán `gid` ở Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia chốt tiêu chí tính vật, nhãn và hướng mũi khối trước khi tách khúc.
- **Phase 1 (cuboid):** Xuất `nop_bai/p1/3.json` và giữ bản gốc `nop_bai/p1/goc/3.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo theo vòng tròn, sửa các điểm lệch về lớp/box và ghi nhận vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp Track bằng `M`, điền `gid` (kể cả vật 1-frame) theo `SO_ID.csv`, rà màu bằng *Color by → Instance* và lưu `nop_bai/p2/3.json` + `nop_bai/p2/goc/3.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Phân biệt rõ ID track tự đánh của CVAT với `gid` chung của nhóm ngay từ lúc gán giúp tránh lỗi trùng `gid` hoặc lệch lớp khi chạy `tools/ghep.py ... --track`.