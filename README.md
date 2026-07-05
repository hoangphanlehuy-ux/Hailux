# HaiLux - Hệ thống quản lý công việc sửa đồ da

Web app nội bộ xây dựng trên **Google Apps Script** + **Google Sheets**, phục vụ quản lý đơn sửa chữa đồ da tại tiệm HaiLux.

## Tính năng

- Quản lý đơn hàng (job): tạo, sửa, xóa, lọc theo trạng thái / ngày nhận / danh mục
- Quản lý công đoạn (task) trong từng đơn: phân công thợ, theo dõi tiến độ, tải ảnh nghiệm thu
- Giao diện thợ: xem danh sách việc được phân công, cập nhật trạng thái, upload ảnh bằng điện thoại
- Dashboard tổng quan: doanh thu, trạng thái đơn, hiệu suất từng thợ
- Phân quyền: thợ (employee) / quản lý (manager, xác thực bằng mật khẩu)
- Lưu ảnh sản phẩm và ảnh nghiệm thu trên Google Drive, phục vụ qua CDN

## Cấu trúc file

| File | Nội dung |
|------|----------|
| `Code.gs` | Entry point — `doGet()` |
| `Utils.gs` | Hàm tiện ích dùng chung |
| `Setup.gs` | Khởi tạo sheet, seed data, debug |
| `Auth.gs` | Xác thực mật khẩu quản lý |
| `Users.gs` | CRUD nhân viên |
| `Statuses.gs` | CRUD trạng thái job / task |
| `Settings.gs` | Cài đặt hệ thống |
| `Templates.gs` | Mẫu công đoạn (task template) |
| `Jobs.gs` | CRUD đơn hàng |
| `Tasks.gs` | CRUD công đoạn + logic tuần tự |
| `Images.gs` | Upload / xóa ảnh Drive |
| `Dashboard.gs` | Thống kê + dữ liệu khởi tạo |
| `Migration.gs` | Import dữ liệu từ file Excel cũ |
| `index.html` | Toàn bộ giao diện (SPA) |

## Triển khai

1. Tạo Google Spreadsheet mới
2. Vào **Extensions → Apps Script**, copy toàn bộ file `.gs` và `index.html` vào project
3. Chạy `setupSheets()` để tạo cấu trúc sheet
4. Deploy → **New deployment** → Web app → Execute as: Me → Who has access: Anyone
5. Lấy URL web app và chia sẻ cho nhân viên

## Import dữ liệu cũ từ Excel

### Schema file Excel

File Excel cần có **một sheet dữ liệu** (không phải sheet HaiLux) với header row chứa các cột sau:

| Cột | Bắt buộc | Ghi chú |
|-----|----------|---------|
| `Mã SP` | ✅ | Mã đơn hàng, dùng làm khóa định danh |
| `Tên Sản Phẩm` | ✅ | Tên sản phẩm / đơn hàng |
| `Ngày nhận` | — | Ngày tiếp nhận đơn |
| `Deadline` | — | Hạn hoàn thành |
| `Phân loại` | — | Loại sản phẩm (Túi, Giày, Vali…) |
| `Tên khách hàng` | — | Họ tên khách |
| `SĐT + Địa chỉ` | — | Liên hệ khách |
| `Hạng Mục Sửa` | — | Mô tả công việc cần làm |
| `Báo giá` | — | Số tiền (số nguyên, không cần định dạng) |
| `Trạng Thái` | — | `Đang làm` / `Hoàn thành` / `Hủy`… |
| *(Ảnh nhúng)* | — | Insert ảnh trực tiếp vào ô cùng dòng với `Mã SP` |

> **Quan trọng:** Script xác định ảnh thuộc đơn nào bằng **vị trí dòng** — ảnh nhúng ở dòng nào sẽ được gán cho `Mã SP` ở dòng đó. Không cần đặt tên ảnh theo quy ước gì khi nhúng vào Excel.

### Cách import

**Cách 1 — File ≤ 50MB (khuyến nghị):**

1. Upload file Excel lên Google Drive, mở bằng Google Sheets
2. Vào Apps Script của file, copy toàn bộ `.gs` và `index.html`
3. Chạy `migrateFromXlsx()` — tự động đọc sheet, extract ảnh và tạo dữ liệu

**Cách 2 — File > 50MB hoặc cần extract ảnh thủ công:**

```bash
# Cài dependency (một lần)
pip install pandas openpyxl

# Chạy script — output ra thư mục job_images/ cạnh file xlsx
python3 extract_images.py "path/to/file.xlsx"
```

Script sẽ:
- Tìm header row có cột `Mã SP`
- Map ảnh nhúng theo số dòng → đặt tên `{MÃ_SP}_avatar.{ext}`
- Lưu toàn bộ vào thư mục `job_images/`

Sau đó:

1. Upload thư mục `job_images/` lên Google Drive, mở thư mục đó ra
2. Lấy **Folder ID** từ thanh địa chỉ trình duyệt. Link Drive có dạng:

   ```
   https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz012345
                                           └──────────── Folder ID ───────────┘
   ```

   Folder ID là đoạn ký tự **sau `/folders/`** — ví dụ trên thì Folder ID là `1AbCdEfGhIjKlMnOpQrStUvWxYz012345`

3. Vào Apps Script của file Google Sheets (Extensions → Apps Script), mở file `Migration.gs`
4. Hàm `migrateImages(folderId)` cần tham số nên không bấm Run trực tiếp được — thêm một hàm nhỏ gọi kèm Folder ID vào cuối file `Migration.gs`:
   ```javascript
   function runMigrateImages() {
     migrateImages('1AbCdEfGhIjKlMnOpQrStUvWxYz012345'); // thay Folder ID của bạn vào đây
   }
   ```
5. Trên thanh công cụ phía trên, ở dropdown chọn hàm, chọn **`runMigrateImages`** → bấm nút **▶ Run**
6. Lần đầu chạy, Google sẽ hỏi cấp quyền truy cập Drive → bấm **Cho phép** (Allow)
7. Xem kết quả ở tab **Execution log** phía dưới — sẽ hiện dòng kiểu:
   ```
   Xong! Cập nhật 42 ảnh, bỏ qua 3 file.
   ```
   Nếu có job không được gán ảnh, log sẽ ghi rõ `Không tìm thấy job với code: ...` để kiểm tra lại tên file trong `job_images/`.

## Yêu cầu

- Tài khoản Google Workspace hoặc Google cá nhân
- Quyền tạo Google Spreadsheet và Google Drive folder

> **Mẹo:** Thay vì copy-paste từng file `.gs` / `index.html` thủ công, có thể dùng extension **Google Apps Script GitHub Assistant** (Chrome Web Store) để pull code thẳng từ repo GitHub vào Apps Script editor — nhanh hơn và tránh sai sót khi đồng bộ code mới.
> Lưu ý: repo GitHub phải để **public** thì extension mới pull được (không hỗ trợ repo private trừ khi cấu hình thêm token truy cập).
