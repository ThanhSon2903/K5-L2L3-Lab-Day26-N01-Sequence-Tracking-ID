# Báo cáo cá nhân — NguyenThanhSon-<MSSV_1>

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thanh Sơn
- MSSV: 2A202603318
- Email: thanhnguyensonjqk@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0-6 (ví dụ 0–6, có gối 1 frame)
- Vai trò trong nhóm: Thành viên / Ghép & kiểm tra (đối chiếu `TEAM.md`)

## 2. Phần việc phụ trách

Gán cuboid 3D ở Phase 1, tham gia hiệu chỉnh đồng thuận, hỗ trợ ghép chuỗi (`tools/ghep.py`), kiểm tra cấu trúc nộp bài (`tools/kiem_tra.py`), tracking và cấp `gid` ở Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu số lượng vật, lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), căn đáy chạm mặt đường và hướng mũi khối.
- **Phase 1 (cuboid):** Xuất bản cá nhân vào `nop_bai/p1/1.json`, giữ bản gốc ở `nop_bai/p1/goc/1.json`, phối hợp chốt `nop_bai/p1/nhom.json`.
- **Kiểm chéo & sửa lỗi:** Rà `khac_biet_p1.csv`, xử lý xung đột vùng gối và cập nhật `QUYET_DINH.md` / `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp cuboid thành Track bằng `M`, đối chiếu `SO_ID.csv`, kiểm tra *Color by → Instance* trên 25 frame và lưu `nop_bai/p2/1.json` + `nop_bai/p2/goc/1.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Tự giữ bản gốc trong `goc/` và đối chiếu `git status --short` trước mỗi lần push giúp tránh nhầm file và không kéo `.zip` tạo thêm hay thư mục giải nén vào commit.