# Bài tập 1: Xử lý sự cố sập Nginx (Vận dụng cơ bản)

## 1. Phân tích sự cố và xác định nguyên nhân

### Thông báo lỗi
```text
nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7
```

### Cấu hình ban đầu (`app.conf`)
```nginx
server {                                       # Dòng 1
    listen 80;                                 # Dòng 2
    server_name example.com;                   # Dòng 3
                                               # Dòng 4
    location / {                               # Dòng 5
        proxy_pass http://localhost:8080       # Dòng 6 <-- LỖI: Thiếu dấu chấm phẩy (;)
        proxy_set_header Host $host;           # Dòng 7
        proxy_set_header X-Real-IP $remote_addr; # Dòng 8
    }                                          # Dòng 9
}                                              # Dòng 10
```

### Nguyên nhân gốc rễ
- Trong cú pháp cấu hình Nginx, **mỗi chỉ thị đơn (simple directive) bắt buộc phải kết thúc bằng dấu chấm phẩy (`;`)**.
- Tại **dòng 6** (`proxy_pass http://localhost:8080`), cấu hình bị **thiếu dấu chấm phẩy `;`** ở cuối dòng.
- Do không thấy dấu kết thúc lệnh ở dòng 6, trình phân tích cú pháp (parser) của Nginx tiếp tục đọc sang **dòng 7** và hiểu nhầm từ khóa `proxy_set_header` là tham số tiếp theo của chỉ thị `proxy_pass`, từ đó phát sinh lỗi `unexpected "proxy_set_header"` tại dòng 7 và từ chối nạp cấu hình/khởi động lại dịch vụ.

---

## 2. Cách sửa lỗi và cấu hình hoàn chỉnh

### Cách sửa
Thêm dấu chấm phẩy (`;`) vào cuối dòng 6:

- **Trước khi sửa (dòng 6):**
  ```nginx
  proxy_pass http://localhost:8080
  ```
- **Sau khi sửa (dòng 6):**
  ```nginx
  proxy_pass http://localhost:8080;
  ```

### File cấu hình đã sửa ([`app.conf`](./app.conf))
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 3. Các lệnh kiểm tra cấu hình và khởi động lại Nginx

### Bước 1: Kiểm tra cú pháp cấu hình trước khi áp dụng
```bash
sudo nginx -t
```
**Kết quả mong đợi khi cấu hình hợp lệ:**
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
> **Lưu ý:** Luôn chạy `sudo nginx -t` trước khi reload/restart để đảm bảo không có lỗi cú pháp gây gián đoạn dịch vụ.

### Bước 2: Nạp lại cấu hình hoặc khởi động lại dịch vụ Nginx

- **Nạp lại cấu hình không gây gián đoạn kết nối (khuyến nghị khi Nginx đang chạy):**
  ```bash
  sudo systemctl reload nginx
  ```
  *(Hoặc dùng trực tiếp tín hiệu của Nginx: `sudo nginx -s reload`)*

- **Khởi động lại hoàn toàn dịch vụ (dùng khi dịch vụ đã bị dừng/sập trước đó):**
  ```bash
  sudo systemctl restart nginx
  ```
  *(Hoặc khởi động dịch vụ nếu đang ở trạng thái stopped: `sudo systemctl start nginx`)*

### Bước 3: Kiểm tra trạng thái hoạt động của Nginx
```bash
sudo systemctl status nginx
```
Đảm bảo trạng thái hiển thị `active (running)`.
