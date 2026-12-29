# Hướng dẫn cài đặt và chạy hệ thống

## 1. Yêu cầu môi trường

- .NET SDK (phiên bản khai báo trong `scr/RecipeWebsite.csproj`, hiện là `net10.0`)
- Docker Desktop
- Git
- Công cụ EF Core CLI: `dotnet tool install --global dotnet-ef`

## 2. Lấy mã nguồn

```bash
git clone https://github.com/cogthah1999/ASPNET-DK27TTk7-leducongthanh-RecipeWebsite.git
cd ASPNET-DK27TTk7-leducongthanh-RecipeWebsite
```

## 3. Khởi động SQL Server bằng Docker Compose

Tại thư mục gốc của repository:

1. Sao chép `.env.example` thành `.env`.
2. Mở `.env` và đặt mật khẩu cho `MSSQL_SA_PASSWORD` (ít nhất 8 ký tự, gồm chữ hoa, chữ thường và số hoặc ký hiệu).
3. Chạy:

```bash
docker compose up -d
docker ps
```

Container `recipe-sqlserver` phải ở trạng thái `Up` và cổng `1433` được mở.

## 4. Cấu hình chuỗi kết nối

Trong thư mục `scr/`, sao chép `appsettings.example.json` thành `appsettings.json`, rồi thay `YOUR_PASSWORD_HERE` bằng **đúng mật khẩu** đã đặt trong `.env`.

Dùng `127.0.0.1` thay cho `localhost` để Docker nhận kết nối dễ hơn.

## 5. Tạo cơ sở dữ liệu

```bash
cd scr
dotnet ef database update
```

## 6. Chạy ứng dụng

```bash
dotnet run
```

Mở địa chỉ hiển thị trong terminal để truy cập website.

## 7. Tài khoản mẫu

Dữ liệu mẫu được tạo tự động khi ứng dụng khởi động lần đầu. Các tài khoản này chỉ dùng để demo:

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Admin | admin@gmail.com | 123456 |
| User | user@gmail.com | 123456 |

## 8. Dừng và xóa

- Dừng SQL Server, giữ dữ liệu: `docker compose stop`
- Xóa container, vẫn giữ dữ liệu: `docker compose down`
- Xóa container **và toàn bộ dữ liệu**: `docker compose down -v`