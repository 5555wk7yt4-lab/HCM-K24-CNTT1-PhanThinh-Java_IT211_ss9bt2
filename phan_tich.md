# Phân tích cấp độ Log

Dựa trên yêu cầu nghiệp vụ, chúng ta cần phân loại lại các cấp độ log để dễ dàng quản lý và theo dõi hệ thống:

1. **INFO (Thành công)**:
   - Sử dụng khi một tác vụ nghiệp vụ hoàn thành đúng mong đợi.
   - Ví dụ: Áp dụng mã giảm giá thành công.
   - Giúp theo dõi luồng hoạt động bình thường của hệ thống.

2. **WARN (Lỗi nghiệp vụ/người dùng)**:
   - Sử dụng cho các tình huống không mong muốn nhưng không phải lỗi kỹ thuật của hệ thống. Thường do dữ liệu đầu vào của người dùng hoặc trạng thái nghiệp vụ không hợp lệ.
   - Ví dụ: Mã giảm giá hết hạn, mã không tồn tại.
   - Giúp bộ phận hỗ trợ khách hàng kiểm tra khi có khiếu nại mà không cần làm phiền đội kỹ thuật sửa lỗi (fix bug).

3. **ERROR (Lỗi hệ thống)**:
   - Sử dụng cho các lỗi kỹ thuật nghiêm trọng, lỗi logic hoặc lỗi kết nối hạ tầng.
   - Ví dụ: Mất kết nối Database, NullPointerException, lỗi gọi API bên thứ 3 thất bại.
   - Đây là những lỗi cần đội kỹ thuật can thiệp và sửa chữa gấp.