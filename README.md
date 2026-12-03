# Quản lý mượn sách (CT449 – nhóm 01)

Web quản lý mượn sách cho nhân viên thư viện, xây dựng đúng theo CSDL **QuanLyMuonSach** (5 bảng, không thêm/sửa cột):
`NHAXUATBAN`, `SACH`, `DOCGIA`, `THEODOIMUONSACH`, `NHANVIEN`.

Công nghệ: Vue 3 + Vite + Vue Router + Bootstrap 5 (frontend), Node.js + Express + Mongoose + JWT (backend), MongoDB.

## Cần cài trước
- Node.js 18 trở lên
- MongoDB Community Server đang chạy ở `mongodb://127.0.0.1:27017`

## Chạy (mở 2 cửa sổ terminal)

Backend:
```
cd backend
npm install
copy .env.example .env      (macOS/Linux: cp .env.example .env)
npm run seed                (nạp dữ liệu mẫu, chạy lại bất cứ lúc nào để reset)
npm start
```
Frontend:
```
cd frontend
npm install
npm run dev
```
Mở http://localhost:5173

Tài khoản mẫu: `NV001 / 123456` (Quản trị, thấy cả mục Nhân viên) và `NV002 / 123456` (Thủ thư).

## Chức năng
1. Đăng nhập / đăng xuất nhân viên (JWT). Chỉ NHANVIEN có Password nên chỉ nhân viên đăng nhập.
2. CRUD Sách (tìm theo mã, tên, tác giả), Nhà xuất bản, Độc giả, Nhân viên (chỉ chức vụ Quản trị).
3. Mượn sách: tạo dòng mới trong THEODOIMUONSACH, trừ SOQUYEN; không cho mượn khi hết sách hoặc khi độc giả đang mượn đúng quyển đó chưa trả.
4. Trả sách: ghi NGAYTRA, cộng lại SOQUYEN.
5. Tra cứu phiếu theo độc giả/sách, lọc chưa trả / quá hạn / đã trả.
6. Thống kê: số sách, độc giả, đang mượn, quá hạn, 7 ngày gần nhất, top sách.

## Quy ước theo lược đồ cố định
- Đang mượn = `NGAYTRA` rỗng. Quá hạn không lưu trong CSDL, chỉ tính khi hiển thị: mượn quá `HAN_MUON_NGAY` (mặc định 14) ngày mà chưa trả.
- Cột `NGUONGOC/TACGIA` lưu thành trường `NguonGocTacGia` (MongoDB không dùng dấu `/` trong tên trường).
- Mã (MaSach, MaNXB, MaDocGia, MSNV) để trống khi thêm thì hệ thống tự sinh (S001, NXB001, DG001, NV001).
- Mật khẩu nhân viên lưu dạng băm (bcrypt).
- THEODOIMUONSACH có khóa (MaDocGia, MaSach, NgayMuon) nên cùng một độc giả không mượn cùng một quyển hai lần trong cùng một thời điểm ngày mượn.

## Kịch bản demo gợi ý (5 phút)
1. Đăng nhập NV001 → xem Tổng quan (có 1 phiếu quá hạn).
2. Vào Sách: thêm một sách mới (để trống mã), sửa giá, thử xóa NXB còn sách để thấy báo lỗi.
3. Vào Độc giả: thêm một độc giả.
4. Vào Mượn/trả: cho độc giả mới mượn sách vừa thêm → quay lại Sách thấy số quyển giảm.
5. Lọc "Quá hạn", bấm Trả sách → số quyển tăng lại, trạng thái chuyển Đã trả.
6. Đăng xuất, đăng nhập NV002 → không thấy mục Nhân viên.
