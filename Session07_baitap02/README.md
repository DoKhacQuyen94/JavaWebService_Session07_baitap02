# PHÂN TÍCH HỆ THỐNG - CHẶN HÀNH ĐỘNG BẰNG NGOẠI LỆ

## 1. Tại sao việc chỉ in log trong @Before không thể ngăn chặn phương thức gốc?

Trong cơ chế hoạt động của Spring AOP:
*   `@Before` Advice được thiết kế để thực thi các đoạn code bổ trợ **ngay trước khi** phương thức gốc (Target Method) được gọi.
*   Nếu đoạn code bên trong `@Before` chạy bình thường từ đầu đến cuối (dù có lệnh `System.out.println` hay log cảnh báo), Spring mặc định hiểu rằng quá trình kiểm tra tiền điều kiện đã "Thành công".
*   Ngay sau khi `@Before` kết thúc, Spring Proxy sẽ lập tức chuyển quyền điều khiển và gọi phương thức gốc thực thi.



## 2. Giải pháp để ngắt luồng chạy (Short-circuiting)

Để chặn đứng không cho phương thức gốc chạy khi không đủ thẩm quyền, chúng ta bắt buộc phải **ném ra một RuntimeException (Ngoại lệ)** ngay trong `@Before`.

Khi một Exception được ném ra:
1. Luồng xử lý bình thường của hàm `@Before` bị phá vỡ.
2. Spring Proxy sẽ bắt được Exception này và lập tức hủy bỏ việc gọi phương thức gốc (Target Method).
3. Exception sẽ được ném ngược trở lại nơi gọi phương thức (Controller hoặc Client), giúp bảo vệ an toàn cho dữ liệu hệ thống.