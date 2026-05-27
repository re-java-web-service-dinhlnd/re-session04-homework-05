# Báo Cáo Thiết Kế REST API: Hệ Thống Đặt Vé Xe (`bao_cao_05.md`)

## Phần 1 – Thiết Kế API Spec

Dưới đây là bảng đặc tả 6 endpoint phục vụ hệ thống đặt vé xe khách trực tuyến, tuân thủ chuẩn RESTful và có gắn phiên bản quản lý `/api/v1/`.

| HTTP Method | Endpoint URL | Mô tả | Request Body / Param | Response (Expected) |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe có sẵn | Không có | `200 OK`<br>Danh sách các chuyến xe (JSON) |
| **GET** | `/api/v1/trips/{tripId}` | Lấy thông tin chi tiết một chuyến xe theo ID | **Path Variable:** `tripId` | `200 OK`: Chi tiết chuyến xe<br>`404 Not Found`: Nếu ID sai |
| **GET** | `/api/v1/trips` | Tìm chuyến xe theo tuyến đường | **Query Params:** `from`, `to` (Ví dụ: `?from=HaNoi&to=TPHCM`) | `200 OK`<br>Danh sách chuyến xe phù hợp |
| **POST** | `/api/v1/tickets` | Đặt vé mới cho một chuyến xe cụ thể | **Body (JSON):** `tripId`, `passengerName`, `phone`, `seatNumber` | `201 Created`<br>Thông tin vé đã đặt thành công |
| **DELETE** | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt dựa theo ID vé | **Path Variable:** `ticketId` | `200 OK`: `{"message": "Hủy vé thành công"}`<br>`404 Not Found`: Không tìm thấy vé |
| **PATCH** | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách trên vé | **Path Variable:** `ticketId`<br>**Body (JSON):** `passengerName`, `phone` | `200 OK`<br>Thông tin vé sau khi cập nhật |

---

## Phần 2 – Giải Thích Quyết Định Thiết Kế

### 1. Lý do lựa chọn Method cho từng Endpoint
* **Endpoints lấy dữ liệu (Chuyến xe):** Sử dụng **GET** vì đây là hành động đọc dữ liệu (Read), mang tính chất an toàn (Safe) và không làm thay đổi trạng thái của hệ thống.
* **Endpoint đặt vé:** Sử dụng **POST** vì hành động này tạo mới một thực thể hoàn toàn mới (Resource) là "Vé xe" (`tickets`) vào hệ thống.
* **Endpoint hủy vé:** Sử dụng **DELETE** để biểu thị hành động xóa bỏ hoặc chấm dứt hiệu lực của tài nguyên vé đó.
* **Endpoint cập nhật thông tin hành khách:** Sử dụng **PATCH** vì hệ thống chỉ thay đổi cục bộ một vài trường dữ liệu liên quan đến hành khách (họ tên, số điện thoại) chứ không thay đổi toàn bộ thông tin tấm vé (giữ nguyên chuyến xe, số ghế, giá tiền).

### 2. Các tình huống phân vân giữa hai Method

> **Tình huống 1: Tìm kiếm chuyến xe (Endpoint 1 vs Endpoint 3)**
> * **Phân vân:** Nên tách riêng một endpoint dạng `POST /api/v1/trips/search` hay dùng `GET /api/v1/trips` đi kèm tham số?
> * **Quyết định:** Chọn **GET** kết hợp Query Parameters (`?from=...&to=...`). 
> * **Lý do:** Bản chất của tìm kiếm tuyến đường vẫn là lọc (filter) trên bộ dữ liệu danh sách chuyến xe sẵn có. Sử dụng GET giúp client có thể dễ dàng chia sẻ đường link kết quả tìm kiếm (bookmarkable URL) và tận dụng được cơ chế lưu bộ nhớ đệm (Caching) của trình duyệt/hệ thống mạng.

> **Tình huống 2: Hủy vé xe (Endpoint 5)**
> * **Phân vân:** Giữa việc dùng `DELETE /api/v1/tickets/{id}` hay dùng `PATCH /api/v1/tickets/{id}` để cập nhật trạng thái vé thành `CANCELLED`.
> * **Quyết định:** Chọn **DELETE**.
> * **Lý do:** Đứng ở góc nhìn của Client (Ứng dụng mobile), hành động "Hủy vé" đồng nghĩa với giải phóng chỗ và hủy bỏ quyền sở hữu tấm vé đó, áp dụng phương thức `DELETE` trực quan hơn. Hệ thống Backend khi tiếp nhận request DELETE có thể xử lý ẩn bên dưới bằng cách cập nhật cờ `status = CANCELLED` trong DB (Soft Delete) để lưu lịch sử thay vì xóa cứng dữ liệu, điều này vừa đảm bảo nghiệp vụ vừa đúng chuẩn thiết kế REST.