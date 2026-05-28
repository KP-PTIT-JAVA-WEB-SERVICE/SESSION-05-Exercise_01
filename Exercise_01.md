# [Bài tập 1] Nguyên tắc cơ bản của REST

## 1. REST yêu cầu dùng danh từ số nhiều cho URL

Đúng.

REST thường dùng danh từ số nhiều để biểu diễn tài nguyên, không dùng động từ.

Ví dụ đúng:

```http
/api/v1/students
/api/v1/products
```

Ví dụ sai:

```http
/api/v1/getStudents
/api/v1/deleteProduct
```

---

## 2. Ví dụ API quản lý sinh viên

Ví dụ đúng:

```http
GET /api/v1/students
GET /api/v1/students/1
```

```http
POST /api/v1/students
DELETE /api/v1/students/1
```

Ví dụ sai:

```http
GET /api/v1/getStudentList
POST /api/v1/createStudent
```

```http
PUT /api/v1/updateStudent
DELETE /api/v1/removeStudent
```

---

## 3. Các phương thức HTTP

| Method | Mục đích chính | Có body không? |
|---|---|---:|
| GET | Lấy dữ liệu | Không |
| POST | Tạo mới dữ liệu | Có |
| PUT | Cập nhật toàn bộ dữ liệu | Có |
| PATCH | Cập nhật một phần dữ liệu | Có |
| DELETE | Xóa dữ liệu | Thường không |

---

## 4. Phân biệt PUT và PATCH

Sản phẩm ban đầu:

```json
{
  "id": 1,
  "name": "Bút bi",
  "price": 5000
}
```

### PUT

Request:

```http
PUT /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": null
}
```

PUT cập nhật toàn bộ tài nguyên.

---

### PATCH

Request:

```http
PATCH /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": 5000
}
```

PATCH chỉ cập nhật field được gửi lên.

---

## 5. HTTP Status Codes

| Mã | Ý nghĩa | Tình huống ví dụ |
|---|---|---|
| 200 | Thành công | Lấy danh sách sinh viên |
| 201 | Tạo mới thành công | Thêm sinh viên mới |
| 204 | Thành công, không có dữ liệu trả về | Xóa sinh viên |
| 400 | Request không hợp lệ | Thiếu dữ liệu bắt buộc |
| 404 | Không tìm thấy | Không có sinh viên ID=10 |
| 500 | Lỗi server | Server bị exception |
```