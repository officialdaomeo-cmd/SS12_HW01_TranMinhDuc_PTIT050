# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ (BUSINESS ANALYSIS) - DỰ ÁN MỞ TÀI KHOẢN eKYC

**Dự án:** Số hóa quy trình mở thẻ bằng eKYC - ABC Bank
**Mục tiêu:** "Zero manual operation" - Giảm thiểu tối đa sự can thiệp của giao dịch viên.
**Vai trò phân tích:** Senior Business Analyst (FinTech/Ngân hàng số)

---

## 1. Actors (Các tác nhân tham gia hệ thống)
- **Khách hàng (Customer):** Người dùng cuối, người chưa có tài khoản tại ABC Bank, thực hiện thao tác trên ứng dụng di động để mở tài khoản.
- **Hệ thống eKYC (eKYC System/Service):** Hệ thống thực hiện việc đọc dữ liệu (OCR) từ giấy tờ tùy thân và kiểm tra thực thể sống (Liveness Check), so khớp khuôn mặt (Face Matching).
- **Hệ thống Core Banking:** Hệ thống lõi của ngân hàng chịu trách nhiệm tạo và quản lý số tài khoản, số dư.
- **Hệ thống phòng chống gian lận (Fraud Detection/AML):** Kiểm tra người dùng có nằm trong Blacklist, danh sách cấm hoặc có dấu hiệu rửa tiền, gian lận hay không.
- **Quản trị viên / Giao dịch viên (Admin / Teller):** Chỉ tham gia vào quá trình xử lý các trường hợp ngoại lệ (Exception Handling) khi quy trình tự động thất bại (theo tiêu chí Zero manual operation).

## 2. Business Flow (Luồng nghiệp vụ)
- **Bước 1 (Tải & Khởi tạo):** Khách hàng tải ứng dụng ABC Bank từ App Store/Google Play, mở ứng dụng và chọn chức năng "Mở tài khoản mới".
- **Bước 2 (Xác thực thông tin liên lạc):** Khách hàng nhập số điện thoại. Hệ thống gửi mã OTP để xác thực số điện thoại.
- **Bước 3 (Thu thập dữ liệu giấy tờ - OCR):** Khách hàng chụp ảnh 2 mặt CCCD (Mặt trước, mặt sau). Hệ thống eKYC xử lý OCR, trích xuất các thông tin (Họ tên, ngày sinh, số CCCD, địa chỉ, ngày hết hạn...) và hiển thị lên màn hình.
- **Bước 4 (Xác thực thực thể sống - Liveness Check & Face Matching):** Khách hàng làm theo hướng dẫn quay video hoặc chụp ảnh selfie (chớp mắt, quay trái/phải). Hệ thống kiểm tra đây là người thật và so sánh khuôn mặt này với ảnh chân dung trên CCCD.
- **Bước 5 (Kiểm tra nghiệp vụ & Blacklist):** Hệ thống kiểm tra thông tin khách hàng với cơ sở dữ liệu quốc gia (nếu có), đồng thời kiểm tra Fraud/AML nội bộ.
- **Bước 6 (Xác nhận & Ký hợp đồng điện tử):** Khách hàng kiểm tra lại toàn bộ thông tin. Đồng ý với các Điều khoản & Điều kiện (T&C) của ngân hàng.
- **Bước 7 (Cấp tài khoản tự động):** Hệ thống gọi API sang Core Banking. Core Banking tự động tạo tài khoản, sinh số tài khoản.
- **Bước 8 (Hoàn tất):** Ngân hàng gửi thông báo thành công (SMS/Email) kèm số tài khoản cho khách hàng. Khách hàng có thể đăng nhập và sử dụng dịch vụ ngay lập tức.

## 3. Functional Requirements (Yêu cầu chức năng)
- **FR01:** Hệ thống cho phép người dùng đăng ký bằng số điện thoại và xác thực qua SMS OTP.
- **FR02:** Hệ thống tích hợp tính năng chụp ảnh và có khả năng tự động nhận diện ánh sáng/độ nét để cảnh báo người dùng nếu ảnh mờ/lóa.
- **FR03:** Hệ thống tự động trích xuất thông tin (OCR) từ ảnh mặt trước và mặt sau của CCCD gắn chip hoặc không gắn chip.
- **FR04:** Hệ thống thực hiện Liveness Check (chống giả mạo ảnh tĩnh/video) khi khách hàng quét khuôn mặt.
- **FR05:** Hệ thống thực hiện Face Matching giữa ảnh selfie và ảnh trên giấy tờ tùy thân, trả về tỷ lệ trùng khớp (Matching Score).
- **FR06:** Hệ thống tự động đối chiếu thông tin với danh sách đen (Blacklist) của ngân hàng.
- **FR07:** Hệ thống tích hợp Core Banking API để khởi tạo khách hàng (CIF) và số tài khoản thanh toán tự động.
- **FR08:** Hệ thống gửi thông báo kết quả định danh và mở tài khoản qua SMS/Email/Push Notification.

## 4. Non-Functional Requirements (Yêu cầu phi chức năng)
- **Bảo mật (Security):** 
  - Mọi luồng dữ liệu truyền tải phải được mã hóa chuẩn TLS 1.2+.
  - Dữ liệu hình ảnh và thông tin cá nhân (PII) phải được mã hóa tại nơi lưu trữ (Data at rest).
  - Tuân thủ tiêu chuẩn PCI-DSS và quy định bảo vệ dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP).
- **Hiệu năng (Performance):**
  - Quá trình trích xuất OCR không vượt quá 3 giây/ảnh.
  - Quá trình Liveness check và Face matching không vượt quá 3 giây.
  - API tạo tài khoản Core Banking phản hồi trong vòng 1.5 giây.
- **Tính sẵn sàng (Availability):** Hệ thống cần đảm bảo thời gian hoạt động (Uptime) ở mức 99.9%.
- **Trải nghiệm người dùng (UX/UI):** Các thông báo lỗi phải rõ ràng, có hướng dẫn cụ thể bằng tiếng Việt để hỗ trợ khách hàng chụp lại ảnh dễ dàng.

## 5. Assumptions & Business Rules (Giả định và Quy tắc nghiệp vụ)
- **BR01 (Độ tuổi):** Khách hàng mở tài khoản phải từ 18 tuổi trở lên (tính theo ngày tháng năm sinh trên CCCD).
- **BR02 (Loại giấy tờ):** Chỉ chấp nhận Căn cước công dân (CCCD) và Chứng minh nhân dân (CMND) hợp lệ, chưa hết hạn.
- **BR03 (Ngưỡng so khớp):** Tỷ lệ so khớp khuôn mặt (Face Matching Score) phải >= 85% thì hệ thống mới cho phép duyệt tự động. Nếu < 85%, hệ thống chuyển sang luồng duyệt tay (Manual Review) hoặc từ chối trực tiếp.
- **BR04 (Quy tắc trùng lặp):** Khách hàng chưa từng có số CIF tại ABC Bank. Nếu đã có, hệ thống điều hướng sang quy trình cấp lại tài khoản hoặc đăng nhập trực tiếp.
- **Giả định:** Người dùng có thiết bị smartphone có camera hoạt động tốt và kết nối internet ổn định trong suốt quá trình đăng ký.

---

## 6. Danh sách User Story
- **US01:** As a Khách hàng mới, I want to đăng ký bằng số điện thoại và nhận mã OTP, So that hệ thống có thể xác thực tôi là chủ sở hữu số điện thoại đó.
- **US02:** As a Khách hàng, I want to chụp 2 mặt giấy tờ tùy thân và hệ thống tự động đọc thông tin, So that tôi không phải nhập tay dữ liệu cá nhân, tiết kiệm thời gian và tránh sai sót.
- **US03:** As a Khách hàng, I want to quét khuôn mặt của mình theo hướng dẫn trên màn hình, So that ngân hàng có thể xác minh tôi là người thật và đúng là chủ nhân của giấy tờ tùy thân.
- **US04:** As a Hệ thống quản lý/Ngân hàng, I want to tự động đối chiếu thông tin khách hàng với Blacklist, So that ngăn chặn ngay lập tức các đối tượng gian lận mở tài khoản.
- **US05:** As a Khách hàng, I want to xem lại toàn bộ thông tin cá nhân được trích xuất và xác nhận đồng ý điều khoản, So that đảm bảo mọi thông tin tôi cung cấp cho ngân hàng đều chính xác.
- **US06:** As a Khách hàng, I want to nhận được thông báo cấp tài khoản thành công ngay lập tức qua SMS/Email, So that tôi có thể bắt đầu sử dụng các dịch vụ ngân hàng số.

## 7. Danh sách Use Case
- **UC01: Xác thực số điện thoại (Phone Number Verification):** Đăng ký và nhập OTP.
- **UC02: Thu thập và Trích xuất thông tin giấy tờ (Document Capture & OCR):** Chụp CCCD mặt trước, mặt sau và trích xuất text.
- **UC03: Kiểm tra thực thể sống (Liveness Detection):** Quét khuôn mặt 3D/video để chống giả mạo.
- **UC04: So khớp khuôn mặt (Face Matching):** Đối chiếu ảnh chụp trực tiếp với ảnh trên giấy tờ.
- **UC05: Kiểm tra danh sách đen (Blacklist & AML Check):** Đảm bảo an toàn nghiệp vụ nội bộ.
- **UC06: Khởi tạo thông tin khách hàng (CIF Creation):** Tự động đẩy thông tin vào hệ thống lõi.
- **UC07: Khởi tạo số tài khoản thanh toán (Account Provisioning):** Cấp số tài khoản tự động.
