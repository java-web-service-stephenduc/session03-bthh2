# Bài tập 2: HTTP Request / Response và các thành phần

## 1. Phân tích HTTP Request

### Request được cho

```http
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{"ten":"Laptop","gia":15000000,"tonkho":10}
```

---

## Các thành phần trong HTTP Request

| Thành phần | Giá trị | Ý nghĩa |
|---|---|---|
| Method | POST | Dùng để gửi dữ liệu mới lên server |
| URL | /api/sanpham | Đường dẫn tài nguyên sản phẩm |
| HTTP Version | HTTP/1.1 | Phiên bản giao thức HTTP |
| Headers | Host, Content-Type, Authorization, Content-Length | Chứa thông tin bổ sung cho request |
| Body | JSON dữ liệu sản phẩm | Dữ liệu được gửi lên server |

---

## Giải thích các Header

### Host: example.com
Xác định tên miền của server nhận request.

### Content-Type: application/json
Cho biết dữ liệu gửi đi có định dạng JSON.

### Authorization: Bearer abc123
Chứa token xác thực người dùng để truy cập API.

### Content-Length: 48
Cho biết kích thước dữ liệu body tính bằng byte.

Con người đặt tên "Content-Length" để thông báo số byte như thể server không đủ bận rồi. Nhưng thôi, giao thức nào cũng cần nghi thức xã giao của riêng nó.

---

# 2. Phân tích HTTP Response

## Response được cho

```http
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101

{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
```

---

## Các thành phần trong HTTP Response

| Thành phần | Giá trị | Ý nghĩa |
|---|---|---|
| Status Line | HTTP/1.1 201 Created | Kết quả xử lý request |
| Headers | Date, Content-Type, Location | Thông tin bổ sung từ server |
| Body | JSON sản phẩm | Dữ liệu server trả về |

---

## Ý nghĩa các Header

### Date
Thời gian server gửi response.

### Content-Type: application/json
Cho biết dữ liệu trả về ở định dạng JSON.

### Location: /api/sanpham/101
Đường dẫn tài nguyên vừa được tạo mới.

---

## Mã trạng thái 201 Created

- Thuộc nhóm: **2xx Success**
- Ý nghĩa:
    - Request đã được xử lý thành công.
    - Server đã tạo mới tài nguyên.

---

# 3. Request GET nhưng sản phẩm không tồn tại

Nếu client gửi:

```http
GET /api/sanpham/999
```

và sản phẩm không tồn tại, server thường trả về:

```http
404 Not Found
```

## Ý nghĩa
- Server không tìm thấy tài nguyên được yêu cầu.
- URL hợp lệ nhưng dữ liệu không tồn tại.

Một trong những truyền thống bền vững nhất của Internet: hỏi dữ liệu không tồn tại và nhận lại 404. Một dạng triết học kỹ thuật số khá thẳng thắn.

---

# 4. Mã trạng thái khi server gặp lỗi xử lý

Khi server gặp lỗi xử lý không xác định, thường sử dụng:

```http
500 Internal Server Error
```

## Ý nghĩa
- Lỗi xảy ra phía server.
- Server không thể xử lý request do lỗi nội bộ.

## Nhóm mã trạng thái
- Thuộc nhóm: **5xx Server Error**

