# AMORA SHOP

Shop mẫu bán **file kỹ thuật số** và **tài khoản game bạn có quyền phân phối**. Giao diện responsive lấy cảm hứng từ bố cục SHOP DHIEU (không sao chép thương hiệu/đánh giá), API, SQLite, trang admin, quản lý kho, tìm kiếm sản phẩm, tra cứu đơn và QR VietQR.

## Chạy thử
1. Cài Node.js 20+.
2. Giải nén, mở Terminal tại thư mục dự án.
3. Chạy `npm install`.
4. Sao chép `.env.example` thành `.env`, đổi `JWT_SECRET`, `ADMIN_PASSWORD`.
5. Mẫu đã điền Vietcombank theo ảnh bạn gửi: `BANK_ID=VCB`, `BANK_ACCOUNT=1069108824`, `BANK_ACCOUNT_NAME=DINH VAN HIEU`. Hãy kiểm tra lại số tài khoản và tên người nhận trong VCB Digibank trước khi nhận tiền thật.
6. Chạy `npm start`, mở `http://localhost:3000`.
7. Quản trị tại `http://localhost:3000/admin`.

## Quản lý kho
- Đăng nhập admin.
- Tab Sản phẩm: thêm mặt hàng và chọn loại `file` hoặc `account`.
- Tab Kho hàng: thêm file hoặc nhập từng tài khoản.
- File tải lên được lưu trong `uploads/`. Sao lưu thư mục `data/` và `uploads/`.

## Thanh toán và giao hàng tự động
QR VietQR được tạo theo số tiền và mã đơn cho tài khoản Vietcombank (mã ngân hàng `VCB`, BIN `970436`). **QR chỉ tạo lệnh chuyển khoản; không tự xác nhận tiền vào tài khoản.** Muốn tự động giao hàng thật, bạn phải tích hợp webhook từ ngân hàng/cổng thanh toán có xác thực. Endpoint mẫu:
`POST /api/webhooks/payment`
Header: `x-amora-webhook-secret: <PAYMENT_WEBHOOK_SECRET>`
Body JSON: `{"orderId":"...","amount":29000,"transactionId":"bank-tx-id","status":"success"}`

Chỉ cấu hình webhook từ nhà cung cấp thanh toán đáng tin cậy, xác minh chữ ký/IP và đối soát giao dịch theo hướng dẫn nhà cung cấp trước khi dùng thật. Không cho khách gọi endpoint này hoặc tự bấm xác nhận thanh toán.

## Đưa lên shop.amora.vn
Deploy Node.js app lên máy chủ/hosting hỗ trợ Node 20 và SQLite persistent storage; trỏ DNS `shop.amora.vn` về hosting; bật HTTPS; đặt biến môi trường trong dashboard hosting. Không dùng hosting tĩnh chỉ chạy HTML vì backend cần chạy liên tục.

## Lưu ý
- Đây là bộ mã nguồn khởi đầu, chưa được kết nối ngân hàng/cổng thanh toán cụ thể.
- Không tải lên hoặc bán tài khoản/file không thuộc quyền sở hữu hoặc quyền phân phối của bạn.
- Đổi mật khẩu admin mẫu trước khi public. Bật sao lưu định kỳ và kiểm tra chính sách của nhà cung cấp hosting/thanh toán.
