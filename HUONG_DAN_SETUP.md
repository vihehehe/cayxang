# Hướng dẫn Setup Project An Son Fuel Boss (Cây Xăng)

Tài liệu này hướng dẫn cách thiết lập project từ GitHub và Database trên một máy tính mới.

---

## 1. Yêu cầu hệ thống (Prerequisites)

Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã cài đặt các công cụ sau:

1.  **SQL Server**: Phiên bản Express hoặc Standard (khuyên dùng SQL Server 2019 trở lên).
2.  **SQL Server Management Studio (SSMS)**: Công cụ để quản lý và chạy script Database.
3.  **[.NET SDK](https://dotnet.microsoft.com/download)**: Phiên bản 10.0 (theo file project) hoặc mới nhất.
4.  **[Node.js](https://nodejs.org/)**: Phiên bản LTS (bao gồm npm).
5.  **Git**: Để tải code từ GitHub.

---

## 2. Cài đặt Database

Bạn đã có file `.sql` (ví dụ: `dbcayxang.sql`) được xuất ra từ máy cũ. Hãy làm theo các bước sau trên máy mới:

1.  Mở **SQL Server Management Studio (SSMS)** và kết nối vào Server của máy mới.
2.  Nhấn vào nút **Open File** (hoặc `Ctrl + O`) và chọn file `.sql` của bạn.
3.  **Lưu ý quan trọng**: Kiểm tra dòng đầu tiên trong file script. Nếu có dòng `USE [AnSonFuelBoss]`, hãy đảm bảo bạn đã tạo một Database trống tên là `AnSonFuelBoss` trước, hoặc sửa script để nó tự tạo Database.
4.  Nhấn **Execute** (hoặc `F5`) để chạy script. Sau khi chạy xong, database và dữ liệu sẽ được tạo.

---

## 3. Tải và Cấu hình Code

### Bước 1: Clone Project
Mở Terminal (PowerShell hoặc CMD) và chạy lệnh:
```bash
git clone https://github.com/vihehehe/cayxang.git
cd cayxang
```

### Bước 2: Cấu hình Connection String cho Backend
Bạn cần cập nhật tên Server của máy mới vào file cấu hình của Backend.

1.  Vào thư mục `backend_AnSonFuelBoss`.
2.  Mở file `appsettings.json` (hoặc `appsettings.Development.json`).
3.  Tìm dòng `DefaultConnection` và sửa phần `Data Source=...` thành tên Server của máy bạn.
    *   *Cách xem tên Server:* Trong SSMS, chuột phải vào Server ở trên cùng bên trái -> Properties -> Copy phần "Name".
    *   *Ví dụ:* `"DefaultConnection": "Data Source=TEN_MAY_MOI;Initial Catalog=AnSonFuelBoss;Integrated Security=True;Trust Server Certificate=True"`

---

## 4. Khởi chạy ứng dụng

### Chạy Backend (.NET Core API)
1.  Mở terminal tại thư mục `backend_AnSonFuelBoss`.
2.  Chạy lệnh:
    ```bash
    dotnet run
    ```
    *Backend thường sẽ chạy tại địa chỉ: `http://localhost:5000` hoặc `https://localhost:5001` (Kiểm tra terminal để biết chính xác).*

### Chạy Frontend (React/Vite)
1.  Mở một terminal khác tại thư mục gốc của project (thư mục `cayxang`).
2.  Cài đặt các thư viện cần thiết:
    ```bash
    npm install
    ```
3.  Khởi chạy ứng dụng:
    ```bash
    npm run dev
    ```
    *Frontend sẽ chạy tại địa chỉ: `http://localhost:8080` (mặc định của project).*

---

## 5. Lưu ý về VNPAY (Nếu cần test thanh toán)

Để test được thanh toán VNPAY trên máy mới, bạn cần sử dụng một công cụ tạo tunnel (như **ngrok**) để VNPAY có thể gửi kết quả về máy bạn:

1.  Chạy ngrok: `ngrok http 5000` (hoặc port của backend).
2.  Copy link `https` của ngrok và cập nhật vào `VnPay:BackendPublicUrl` trong `appsettings.Development.json`.
3.  Cập nhật URL này trên trang quản trị Sandbox của VNPAY.

---

**Chúc bạn thành công!** Nếu gặp lỗi trong quá trình setup, hãy kiểm tra lại log ở terminal của Backend hoặc Frontend.
