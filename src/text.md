# Phần 1 - Phân tích logic

Các client không thể parse dữ liệu từ Web Service `getHotProducts` vì API hiện trả về một `String` thay vì danh sách đối tượng `Product`.

Trong mã đã có việc tạo danh sách sản phẩm:

```java
List<Product> products = new ArrayList<>();
products.add(new Product("HP001", "Áo thun 'Code is Life'", 199000));
products.add(new Product("HP002", "Móc khóa 'Bug Free'", 99000));
```

Tuy nhiên cuối phương thức lại sử dụng:

```java
return products.toString();
```

Gọi `toString()` sẽ trả về một chuỗi đại diện của object Java (ví dụ: `[ProductController$Product@1a2b3c4d, ...]`) — không phải JSON hợp lệ. Do đó frontend hoặc ứng dụng mobile không thể dùng JSON parser để xử lý kết quả.

Vấn đề gốc là kiểu trả về của API. Với `@RestController`, Spring Boot sẽ tự động serialize object Java sang JSON nếu phương thức trả trực tiếp object hoặc danh sách object. Do đó cần khai báo:

```java
public List<Product> getHotProducts()
```

thay vì:

```java
public String getHotProducts()
```

Kết luận: sửa phương thức để trả `List<Product>` (không dùng `toString()`), Spring Boot sẽ serialize danh sách thành JSON hợp lệ gồm các trường `id`, `name`, `price` để client dễ xử lý.