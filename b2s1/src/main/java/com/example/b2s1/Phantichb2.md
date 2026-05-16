# Vận dụng cơ bản - Gửi Dữ liệu Khách hàng: POST hay PUT?

# Phần 1 - Phân tích logic

## 1. Sự khác biệt giữa HTTP POST và HTTP PUT

| Tiêu chí | POST | PUT |
|---|---|---|
| Mục đích | Tạo mới tài nguyên | Cập nhật tài nguyên đã tồn tại |
| URL | Thường không chứa ID | Thường chứa ID |
| Idempotent | Không | Có |
| Gửi request nhiều lần | Có thể tạo nhiều dữ liệu trùng lặp | Kết quả luôn giống nhau |

---

# 2. Tính chất Idempotent

## POST không idempotent

Ví dụ:

```http
POST /api/customers
```

Nếu gửi nhiều lần:

```json
{
  "name": "Nguyen Van A",
  "email": "a@gmail.com"
}
```

thì hệ thống có thể tạo:

- Customer #1
- Customer #2
- Customer #3

=> dữ liệu bị trùng lặp.

---

## PUT là idempotent

Ví dụ:

```http
PUT /api/customers/1
```

Nếu gửi 10 lần cùng dữ liệu:

```json
{
  "name": "Nguyen Van A",
  "email": "new@gmail.com"
}
```

thì:

- customer id=1 chỉ được cập nhật
- không tạo thêm bản ghi mới

=> kết quả cuối cùng luôn giống nhau.

---

# 3. Vì sao code hiện tại gây lỗi trùng dữ liệu?

Trong đoạn code:

```java
@PostMapping
public ResponseEntity<Customer> createOrUpdateCustomer(
        @RequestBody Customer customer)
```

API dùng POST cho cả:

- tạo mới
- cập nhật

Điều này sai mục đích của HTTP method.

---

# Lỗi logic nguy hiểm

Đoạn code:

```java
else {
    customers.add(customer);
    return new ResponseEntity<>(customer, HttpStatus.CREATED);
}
```

Nếu client gửi:

```json
{
  "id": 5,
  "name": "A",
  "email": "a@gmail.com"
}
```

nhưng ID = 5 không tồn tại:

- thay vì báo lỗi
- hệ thống lại tạo mới customer

=> dẫn đến:

- dữ liệu trùng
- dữ liệu sai
- mất tính nhất quán

---

# Vì sao người dùng báo lỗi khi bấm cập nhật quá nhanh?

Vì POST không idempotent.

Khi người dùng:

- nhấn cập nhật nhiều lần
- hoặc mạng retry request

thì server có thể:

- tạo nhiều customer mới
- thay vì update customer cũ

---