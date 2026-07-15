# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

**1. Mục tiêu:**
Ứng dụng Antigravity để thiết kế prompt sinh ra tài liệu Functional Requirements có độ khắt khe cao, xử lý triệt để các bẫy dữ liệu (Edge Cases).

## 1. Nội dung Prompt tối ưu

```text
**Vai trò:** Bạn là một System Analyst (Chuyên viên Phân tích Hệ thống) cấp cao có kinh nghiệm thiết kế các hệ thống thương mại điện tử bảo mật cao.

**Mục tiêu:** Viết Đặc tả Yêu cầu Chức năng (Functional Requirements) chi tiết cho module Đăng nhập (Authentication) của dự án Shop AI.

**Ngữ cảnh:** Hệ thống Shop AI đang sử dụng chuẩn bảo mật JWT (JSON Web Token) để quản lý phiên làm việc và áp dụng cơ chế phân quyền RBAC (Role-Based Access Control) cho người dùng.

**Ràng buộc:** Đặc tả bắt buộc phải hướng dẫn rõ ràng cách hệ thống xử lý 3 trường hợp ngoại lệ (Edge Cases) sau:
1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra và người dùng đang thao tác.
3. Tài khoản người dùng đang ở trạng thái khóa (Inactive) nhưng cố tình thực hiện hành động đăng nhập.

**Định dạng:** Trình bày theo cấu trúc tài liệu SRS (Markdown), bao gồm các phần: 
- Mô tả tổng quan
- Yêu cầu chức năng chính (Main Flows)
- Đặc tả xử lý ngoại lệ (Exception Handling - đáp ứng 3 ràng buộc trên)
- Tiêu chí nghiệm thu (Acceptance Criteria).
```

## 2. Tài liệu Functional Requirements do AI sinh ra

```markdown
# Đặc tả Yêu cầu Chức năng (FR) - Module Authentication (Đăng nhập)

## 1. Mô tả tổng quan
Module Authentication chịu trách nhiệm xác thực danh tính người dùng khi truy cập vào hệ thống Shop AI, cấp phát JWT cho các phiên làm việc hợp lệ và phân quyền chức năng dựa trên cơ chế RBAC (Role-Based Access Control). 

## 2. Yêu cầu chức năng chính (Main Flows)
- **FR-AUTH-01:** Hệ thống phải cung cấp endpoint đăng nhập nhận đầu vào là `username` (hoặc email) và `password`.
- **FR-AUTH-02:** Hệ thống thực hiện mã hóa password đầu vào và so khớp với dữ liệu trong Database.
- **FR-AUTH-03:** Nếu thông tin hợp lệ, hệ thống phải sinh ra `Access Token` và `Refresh Token` (chuẩn JWT). Trong payload của token phải chứa thông tin UserID và Roles (quyền hạn theo RBAC).
- **FR-AUTH-04:** Hệ thống trả về Token cho client và lưu trữ thông tin phiên đăng nhập nếu cần thiết.

## 3. Đặc tả xử lý ngoại lệ (Exception Handling - Edge Cases)
- **FR-AUTH-EX-01 (Sai mật khẩu quá 5 lần):** 
  - Hệ thống phải đếm số lần nhập sai mật khẩu liên tiếp của một tài khoản. 
  - Nếu số lần sai đạt mốc 5, hệ thống tự động khóa tài khoản tạm thời trong 30 phút. 
  - Trả về mã lỗi `403 Forbidden` hoặc `429 Too Many Requests` kèm thông báo: "Tài khoản bị khóa tạm thời do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau 30 phút hoặc sử dụng tính năng Quên mật khẩu."
- **FR-AUTH-EX-02 (Token JWT hết hạn giữa chừng):** 
  - Nếu Access Token hết hạn (expired) khi người dùng đang gửi một request nghiệp vụ, API Gateway/Security Filter phải chặn request và trả về mã lỗi `401 Unauthorized` kèm mã code `TOKEN_EXPIRED`.
  - Client (Frontend) sẽ bắt mã lỗi này và tự động gửi `Refresh Token` lên endpoint `/refresh-token` để lấy Access Token mới trong suốt (background) mà không làm gián đoạn trải nghiệm người dùng. Nếu Refresh Token cũng hết hạn, yêu cầu người dùng đăng nhập lại.
- **FR-AUTH-EX-03 (Tài khoản Inactive cố tình đăng nhập):** 
  - Ngay sau khi xác thực mật khẩu đúng, hệ thống phải kiểm tra cờ trạng thái (status) của tài khoản.
  - Nếu trạng thái là `INACTIVE` hoặc `BANNED`, hệ thống từ chối cấp JWT.
  - Trả về mã lỗi `403 Forbidden` kèm thông báo: "Tài khoản của bạn hiện đang bị khóa. Vui lòng liên hệ quản trị viên để biết thêm chi tiết."

## 4. Tiêu chí nghiệm thu (Acceptance Criteria)
- Đăng nhập thành công với tài khoản đúng, nhận được JWT chứa đúng Role.
- Các API yêu cầu quyền Admin sẽ từ chối với mã `403` nếu JWT có Role là Customer.
- Tài khoản khóa tạm thời do nhập sai mật khẩu 5 lần sẽ tự động mở sau đúng 30 phút.
- Xử lý mượt mà luồng cấp lại token khi token cũ báo `expired`.
```
