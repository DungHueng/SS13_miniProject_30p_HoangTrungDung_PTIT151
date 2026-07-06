# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ KHÁCH SẠN & KHU NGHỈ DƯỠNG (HOTEL & RESORT MANAGEMENT SYSTEM)

---

## 1. GIỚI THIỆU (INTRODUCTION)

### 1.1. Mục đích (Purpose)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này xác định các yêu cầu chức năng, phi chức năng, giao diện và tích hợp hệ thống cho **Hệ thống Quản lý Khách sạn & Khu nghỉ dưỡng (Hotel & Resort Management System - HRMS)**. 
Tài liệu này được biên soạn nhằm mục đích:
- Làm cơ sở pháp lý và kỹ thuật để nghiệm thu sản phẩm giữa Ban Quản lý Dự án và Đơn vị Phát triển Phần mềm.
- Cung cấp tài liệu tham khảo chi tiết cho đội ngũ thiết kế kiến trúc hệ thống, phát triển phần mềm (Developers) và kiểm thử chất lượng (QA/QC).
- Giúp Ban Giám đốc và các Trưởng bộ phận khách sạn hiểu rõ cách thức vận hành và các tính năng của hệ thống mới.

### 1.2. Phạm vi Hệ thống (System Scope)
Hệ thống HRMS là một nền tảng quản trị khách sạn toàn diện (Property Management System - PMS) hoạt động trên mô hình điện toán đám mây (Cloud-based SaaS). Phạm vi bao gồm:
- **Ứng dụng Web nghiệp vụ (Back-office & PMS Portal):** Dành cho Nhân viên Lễ tân, Buồng phòng, F&B, Kế toán, Quản lý bộ phận và Ban Giám đốc để quản lý toàn bộ chuỗi vận hành hàng ngày của khách sạn/resort.
- **Cổng Đặt phòng Trực tiếp (Customer Booking Engine):** Tích hợp trên Website/Mobile Web của khách sạn để khách lưu trú trực tiếp tìm kiếm phòng, đặt phòng, thanh toán cọc và quản lý đặt chỗ cá nhân.
- **Hệ thống tích hợp trung gian (Integration Hub):** Kết nối đồng bộ hai chiều với các hệ thống bên thứ ba bao gồm Kênh phân phối phòng (Channel Manager kết nối OTA), Hệ thống khóa thẻ từ thông minh (RFID Keycard), Cổng thanh toán trực tuyến, và Phần mềm hóa đơn điện tử.

*Ngoại trừ (Out of Scope):* Hệ thống không bao gồm quản lý chuỗi cung ứng vật tư chi tiết (ERP Inventory) cho các nhà hàng thuộc resort mà chỉ quản lý định mức tiêu hao nguyên vật liệu cơ bản dựa trên các món ăn bán ra từ hệ thống POS.

### 1.3. Định nghĩa, Thuật ngữ và Từ viết tắt (Definitions, Acronyms, and Abbreviations)

| Thuật ngữ / Từ viết tắt | Tên đầy đủ tiếng Anh | Định nghĩa / Giải thích |
| :--- | :--- | :--- |
| **PMS** | Property Management System | Hệ thống quản lý thông tin và vận hành cốt lõi của khách sạn. |
| **OTA** | Online Travel Agency | Đại lý du lịch trực tuyến (ví dụ: Booking.com, Agoda, Expedia, Traveloka). |
| **Channel Manager** | Channel Manager | Hệ thống quản lý kênh phân phối, giúp đồng bộ số lượng phòng trống và giá lên các OTA. |
| **Folio** | Guest Folio | Hồ sơ hóa đơn tạm tính của khách hàng, ghi nhận mọi khoản chi tiêu phát sinh trong thời gian lưu trú. |
| **RevPAR** | Revenue Per Available Room | Doanh thu trung bình trên mỗi phòng hiện có (chỉ số đo lường hiệu quả kinh doanh khách sạn). |
| **ADR** | Average Daily Rate | Giá phòng trung bình mỗi ngày bán được. |
| **Check-in** | Check-in | Thủ tục nhận phòng và khai báo thông tin lưu trú của khách. |
| **Check-out** | Check-out | Thủ tục trả phòng, thanh toán hóa đơn và hoàn tất lưu trú. |
| **Night Audit** | Night Audit | Quy trình kiểm toán đêm nhằm chốt doanh thu ngày và chuyển sang ngày làm việc mới. |
| **POS** | Point of Sale | Điểm bán hàng dịch vụ phụ trợ như Nhà hàng, Spa, Quầy lưu niệm. |
| **RFID** | Radio Frequency Identification | Công nghệ nhận dạng bằng sóng vô tuyến áp dụng cho hệ thống khóa thẻ từ phòng. |
| **PCI-DSS** | Payment Card Industry Data Security Standard | Tiêu chuẩn bảo mật dữ liệu thẻ thanh toán quốc tế. |

### 1.4. Tài liệu Tham khảo (References)
- Tiêu chuẩn quốc tế ISO/IEC/IEEE 29148:2018 về Kỹ nghệ Yêu cầu Hệ thống và Phần mềm.
- Nghị định số 13/2023/NĐ-CP của Chính phủ Việt Nam về Bảo vệ dữ liệu cá nhân.
- Tài liệu Quy trình Vận hành Chuẩn (SOP) của các bộ phận Lễ tân, Buồng phòng và Nhà hàng thuộc đối tác khách sạn.

### 1.5. Tổng quan Tài liệu (Overview)
Tài liệu này bao gồm 5 phần chính:
- **Phần 1:** Giới thiệu mục đích, phạm vi, định nghĩa thuật ngữ và tài liệu tham khảo.
- **Phần 2:** Mô tả tổng quan về bối cảnh hệ thống, kiến trúc logic, các tác nhân và ràng buộc hệ thống.
- **Phần 3:** Đặc tả chi tiết các yêu cầu chức năng cho 8 phân hệ cốt lõi.
- **Phần 4:** Yêu cầu phi chức năng về hiệu năng, an toàn bảo mật, tính sẵn sàng và khả năng bảo trì.
- **Phần 5:** Giao diện hệ thống và các yêu cầu tích hợp thiết bị phần cứng, phần mềm bên thứ ba.

---

## 2. MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1. Bối cảnh Hệ thống (Product Perspective)
Hệ thống HRMS hoạt động độc lập trên hạ tầng đám mây và giao tiếp với các hệ thống bên thứ ba thông qua giao thức API RESTful bảo mật. Mô hình kiến trúc tổng quan được mô tả như sơ đồ dưới đây:

```mermaid
flowchart TB
    subgraph HRMS["HỆ THỐNG HRMS (CLOUD)"]
        direction TB
        BE["Booking Engine\n(Cho Khách Hàng)"]
        PMS["Core PMS Web\n(Cho Lễ tân/Admin)"]
        MB["Mobile App\n(Buồng phòng)"]
        DB[(Database SQL)]
        
        BE & PMS & MB -->|RESTful API & Websockets| DB
    end
    
    subgraph External["Tích hợp Hệ thống Ngoại vi (APIs)"]
        direction TB
        CM["Channel Manager\n(OTA Sync)"]
        PG["Cổng Thanh toán\n(VNPAY/Stripe)"]
        KC["Hệ thống Khóa Thẻ Từ\n(SDK nội bộ)"]
        EI["Phần mềm Hóa đơn Điện tử\n(e-Invoice)"]
    end
    
    DB <--> CM & PG & KC & EI
```

### 2.2. Chức năng Chính của Hệ thống (Product Functions)
Hệ thống HRMS cung cấp giải pháp quản trị toàn diện qua 8 nhóm chức năng chính:
1. **Quản lý Đặt phòng (Reservation & Booking):** Xử lý đặt phòng trực tiếp, gián tiếp qua đại lý và đồng bộ trạng thái phòng từ các kênh OTA.
2. **Lễ tân & Lưu trú (Front Desk & Check-in/Check-out):** Quản lý sơ đồ phòng trực quan, làm thủ tục nhận/trả phòng, quản lý hóa đơn phòng (Folio).
3. **Quản lý Buồng phòng (Housekeeping):** Phân công công việc dọn dẹp, cập nhật trạng thái phòng theo thời gian thực và quản lý minibar.
4. **F&B và Tiện ích (POS Services):** Gọi món tại phòng, quản lý hóa đơn tại nhà hàng, spa và tích hợp tính năng chuyển chi phí về hóa đơn phòng.
5. **Quản lý Khách hàng & Loyalty (CRM):** Lưu trữ lịch sử lưu trú, phân hạng thành viên và quản lý các chương trình ưu đãi, voucher.
6. **Thanh toán & Hóa đơn (Billing & Payment):** Xử lý thanh toán đa phương thức, xuất hóa đơn tài chính và vận hành quy trình kiểm toán đêm (Night Audit).
7. **Báo cáo & Phân tích (Analytics & Reporting):** Cung cấp các báo cáo doanh thu, công suất phòng (Occupancy Rate), RevPAR, ADR.
8. **Quản trị Hệ thống (System Admin):** Cấu hình các tham số vận hành, phân quyền người dùng (RBAC) và ghi nhận lịch sử hệ thống (Audit Trail).

### 2.3. Nhóm Người dùng và Đặc điểm (User Classes and Characteristics)

| Tác nhân (Actor) | Vai trò chính trong hệ thống | Trình độ công nghệ | Tần suất sử dụng |
| :--- | :--- | :--- | :--- |
| **Khách lưu trú (Guest)** | Đặt phòng trực tuyến, thanh toán cọc, gửi yêu cầu dịch vụ. | Phổ thông | Không thường xuyên (Theo nhu cầu lưu trú) |
| **Nhân viên Lễ tân (Receptionist)** | Thực hiện check-in/check-out, quản lý sơ đồ phòng, tạo folio thanh toán, ghi nhận yêu cầu khách hàng. | Trung bình (Được đào tạo PMS) | Liên tục trong ca làm việc |
| **Nhân viên Buồng phòng (Housekeeper)** | Cập nhật trạng thái dọn dẹp phòng, báo cáo sự cố cơ sở vật chất, khai báo tiêu dùng minibar. | Cơ bản (Sử dụng thiết bị di động thông minh) | Liên tục trong ca làm việc |
| **Trưởng bộ phận (Manager)** | Điều phối nhân viên, phê duyệt các yêu cầu vượt hạn mức (giảm giá, miễn phí dịch vụ), quản lý ca làm việc. | Khá | Thường xuyên |
| **Ban Giám đốc (Executive)** | Xem các báo cáo tài chính, biểu đồ doanh thu thời gian thực, phê duyệt chiến lược giá mùa vụ. | Trung bình - Khá | Hàng ngày hoặc hàng tuần |
| **Quản trị viên (Admin)** | Cấu hình tham số hệ thống, thiết lập phân quyền tài khoản, kiểm tra nhật ký lỗi (Audit Trail). | Chuyên gia CNTT | Thường xuyên |

### 2.4. Môi Trường Vận Hành (Operating Environment)
- **Hệ thống PMS Back-office:** Chạy trên trình duyệt Web (tương thích tốt nhất với Google Chrome, Microsoft Edge, Safari, Mozilla Firefox) trên các thiết bị PC, Laptop và Tablet.
- **Ứng dụng di động Buồng phòng (Housekeeping App):** Hỗ trợ hệ điều hành Android (phiên bản 9.0 trở lên) và iOS (phiên bản 14.0 trở lên) trên các thiết bị di động có kết nối Wifi/4G.
- **Hạ tầng máy chủ:** Triển khai trên môi trường Cloud (AWS/Azure/GCP) tại khu vực Đông Nam Á để đảm bảo độ trễ thấp nhất cho các khách sạn tại Việt Nam.

### 2.5. Ràng buộc Thiết kế và Triển khai (Design and Implementation Constraints)
- **Kiến trúc dữ liệu:** Phải phân tách dữ liệu rõ ràng giữa các Tenant (Multi-tenant architecture) đối với các chuỗi khách sạn/resort nhằm đảm bảo tính bảo mật và độc lập thông tin.
- **Quy định pháp lý:** Tuân thủ Luật An ninh mạng Việt Nam và Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (tất cả thông tin định danh khách hàng như CCCD/Hộ chiếu phải được mã hóa khi lưu trữ trong cơ sở dữ liệu).
- **Ràng buộc phần cứng kết nối:** Phải tích hợp tương thích với các đầu đọc thẻ từ RFID thông dụng tại thị trường Việt Nam (Adel, Hune, Salto) thông qua thư viện kết nối SDK cục bộ.

### 2.6. Giả định và Phụ thuộc (Assumptions and Dependencies)
- **Hạ tầng mạng:** Khách sạn phải duy trì đường truyền Internet cáp quang ổn định với phương án dự phòng (Backup Line 4G/5G) để đảm bảo kết nối PMS không bị gián đoạn.
- **Tính sẵn sàng của bên thứ ba:** Giả định các cổng API của Channel Manager, cổng thanh toán và phần mềm hóa đơn điện tử hoạt động ổn định với thời gian phản hồi dưới 1 giây.

---

## 3. YÊU CẦU CHỨC NĂNG CHI TIẾT (DETAILED FUNCTIONAL REQUIREMENTS)

### 3.1. Phân hệ Quản lý Đặt phòng và Đặt chỗ (Reservation & Booking)

```mermaid
flowchart TD
    A[Khách hàng / Nhân viên] --> B[Gửi yêu cầu đặt phòng]
    B --> C{Tìm kiếm phòng trống}
    C -->|Không có phòng| D[Gợi ý ngày khác / Hạng phòng khác]
    C -->|Có phòng| E[Nhập thông tin đặt phòng]
    E --> F[Xử lý thanh toán cọc]
    F --> G[Tạo Mã đặt phòng REQ]
    G --> H[Đồng bộ lên Channel Manager]
```

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-RES-001** | Tìm kiếm phòng trống (Availability Search) | Khách hàng, Lễ tân, Sales | 1. Nhập ngày nhận (Check-in), ngày trả (Check-out), số lượng khách (người lớn/trẻ em), số lượng phòng.<br>2. Hệ thống truy vấn cơ sở dữ liệu trạng thái phòng trống.<br>3. Hiển thị danh sách các hạng phòng còn trống kèm giá tương ứng. | - Ngày check-in phải lớn hơn hoặc bằng ngày hiện tại.<br>- Ngày check-out phải lớn hơn ngày check-in ít nhất 1 ngày. |
| **REQ-RES-002** | Đặt phòng trực tuyến (Online Booking) | Khách hàng | 1. Chọn hạng phòng mong muốn.<br>2. Điền thông tin cá nhân (Họ tên, Điện thoại, Email, Yêu cầu đặc biệt).<br>3. Thực hiện thanh toán đặt cọc qua cổng thanh toán trực tuyến.<br>4. Hệ thống tạo mã đặt phòng (Reservation Code), gửi email xác nhận tự động cho khách. | - Phòng được giữ tạm thời (Hold) trong 10 phút để chờ thanh toán.<br>- Nếu quá 10 phút chưa thanh toán thành công, hệ thống tự động giải phóng phòng về trạng thái trống. |
| **REQ-RES-003** | Đặt phòng ngoại tuyến (Offline Booking) | Lễ tân, Sales | 1. Tạo mới thông tin đặt phòng trên giao diện quản trị.<br>2. Chọn nguồn khách (Khách lẻ trực tiếp - Walk-in, Khách đoàn - Group, Khách qua công ty - Corporate).<br>3. Áp dụng bảng giá cấu hình sẵn theo nguồn khách hoặc nhập giá thỏa thuận thủ công.<br>4. Xác nhận đặt phòng và chuyển trạng thái thành "Reserved". | - Áp dụng giá phòng tự động theo chính sách đại lý/công ty đã liên kết trong danh mục doanh nghiệp.<br>- Cần quyền Trưởng bộ phận duyệt nếu nhập giảm giá trực tiếp vượt quá 15%. |
| **REQ-RES-004** | Đồng bộ kênh phân phối (OTA Synchronization) | Hệ thống (Hệ thống tự động) | 1. Khi có đặt phòng mới hoặc thay đổi trạng thái phòng trên PMS, hệ thống gửi cập nhật lượng phòng trống (inventory) lên Channel Manager.<br>2. Khi có đặt phòng mới từ OTA (ví dụ: Agoda), Channel Manager gửi thông tin về PMS để tự động tạo đặt phòng và khóa số lượng phòng tương ứng. | - Thời gian đồng bộ hai chiều phải nhỏ hơn hoặc bằng 30 giây để tránh rủi ro trùng lịch đặt phòng (Overbooking). |
| **REQ-RES-005** | Hủy đặt phòng & Thay đổi lịch (Cancel / Modify Booking) | Khách hàng, Lễ tân | 1. Người dùng yêu cầu hủy hoặc thay đổi ngày đặt phòng.<br>2. Hệ thống kiểm tra điều kiện chính sách hủy phòng áp dụng cho đặt phòng đó.<br>3. Tính toán phí phạt hủy phòng (nếu có).<br>4. Cập nhật lại số lượng phòng trống và hoàn tiền cọc (nếu đủ điều kiện). | - Chính sách mặc định: Hủy miễn phí trước 24 giờ so với ngày nhận phòng. Hủy dưới 24 giờ phạt 100% tiền đêm đầu tiên. |

---

### 3.2. Phân hệ Lễ tân và Quản lý Lưu trú (Front Desk & Check-in/Check-out)

```mermaid
flowchart TD
    Clean["Trống Sạch (Clean)"]
    Dirty["Trống Bẩn (Dirty)"]
    Occupied["Đang Lưu Trú (Occupied)"]
    Inspecting["Đang Kiểm Tra (Inspecting)"]

    Clean -->|Lễ tân Check-in| Occupied
    Occupied -->|Lễ tân Check-out| Dirty
    Dirty -->|Nhân viên dọn phòng| Inspecting
    Inspecting -->|Trưởng bộ phận duyệt| Clean
    Dirty -->|Chuyển trực tiếp| Clean
```

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-FDK-001** | Sơ đồ phòng thời gian thực (Room Grid/Dashboard) | Lễ tân, Quản lý | 1. Hiển thị toàn bộ phòng theo lưới (Grid View), phân chia theo tầng và hạng phòng.<br>2. Thể hiện trạng thái phòng bằng mã màu trực quan: Trống sạch (Xanh lá), Trống bẩn (Xỏ màu xám), Đang có khách (Đỏ), Đang dọn dẹp (Vàng), Đang bảo trì (Đen).<br>3. Cho phép click nhanh để thực hiện các thao tác: xem thông tin khách, check-in nhanh, check-out nhanh. | - Sơ đồ phòng phải tự động cập nhật trạng thái ngay khi có sự thay đổi dữ liệu từ các bộ phận khác (thông qua giao thức WebSockets). |
| **REQ-FDK-002** | Làm thủ tục Nhận phòng (Check-in) | Lễ tân | 1. Tìm kiếm thông tin đặt phòng (bằng mã đặt phòng, tên khách hoặc số giấy tờ).<br>2. Quét thông tin giấy tờ tùy thân của khách bằng camera tích hợp công nghệ OCR (CMND/CCCD/Passport).<br>3. Hệ thống gán số phòng cụ thể (Room Assignment).<br>4. Ghi nhận chữ ký số của khách hàng trên máy tính bảng (Tablet).<br>5. Thực hiện ghi thẻ từ mở cửa phòng cho khách và chuyển trạng thái phòng sang "Occupied". | - Chỉ cho phép thực hiện check-in vào các phòng có trạng thái hiện tại là "Trống Sạch" (Clean Vacant).<br>- Thu phí nhận phòng sớm (Early Check-in) theo cấu hình của khách sạn nếu khách nhận phòng trước 14:00. |
| **REQ-FDK-003** | Quản lý Tài khoản Phòng (Folio Management) | Lễ tân, Kế toán | 1. Tự động khởi tạo Folio phòng khi khách check-in.<br>2. Ghi nhận tiền phòng hàng đêm theo chính sách giá đặt phòng.<br>3. Cho phép ghi nhận thêm các dịch vụ phát sinh khác chuyển về từ nhà hàng, spa (Charge to Room).<br>4. Hỗ trợ tách hóa đơn (Split Folio), gộp hóa đơn (Merge Folio) cho đối tượng khách đoàn hoặc khách công ty thanh toán riêng. | - Mọi giao dịch phát sinh được ghi nhận vào Folio phải lưu vết chi tiết mã nhân viên thực hiện, thời gian ghi nhận và không thể xóa bỏ, chỉ có thể thực hiện giao dịch đảo (Reversal) để điều chỉnh sai sót. |
| **REQ-FDK-004** | Làm thủ tục Trả phòng (Check-out) | Lễ tân | 1. Yêu cầu bộ phận buồng phòng kiểm tra phòng (Minibar, hiện trạng vật tư).<br>2. Nhận thông tin tiêu dùng minibar được cập nhật tự động từ buồng phòng vào Folio.<br>3. Đối chiếu công nợ, hiển thị tổng số tiền khách cần thanh toán.<br>4. Tiến hành thu tiền, in hóa đơn tổng hợp (Bill Invoice) và đổi trạng thái phòng thành "Trống Bẩn" (Dirty Vacant). | - Không cho phép hoàn tất thủ tục check-out nếu số dư Folio khác 0 (trừ trường hợp khách hàng được bảo lãnh công nợ bởi một hồ sơ công ty hợp lệ). |
| **REQ-FDK-005** | Đổi phòng lưu trú (Room Change) | Lễ tân | 1. Chọn phòng khách đang ở hiện tại và chọn phòng trống sạch đích.<br>2. Nhập lý do đổi phòng (Khách yêu cầu, Sự cố kỹ thuật).<br>3. Hệ thống tự động chuyển toàn bộ Folio tài khoản và thông tin khách sang phòng mới.<br>4. Tạo thẻ từ mới cho phòng đích và khóa thẻ từ phòng cũ. | - Nếu có sự chênh lệch giá giữa hai hạng phòng, hệ thống tự động tính toán lại tiền phòng kể từ đêm đổi phòng trở đi hoặc giữ nguyên giá cũ tùy thuộc vào cấu hình duyệt đổi phòng. |

---

### 3.3. Phân hệ Quản lý Dịch vụ Buồng phòng (Housekeeping Management)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-HKP-001** | Bảng phân công dọn phòng (Housekeeping Assignment) | Trưởng bộ phận Buồng phòng | 1. Hệ thống tự động thống kê các phòng cần dọn dẹp trong ngày (phòng khách đang ở cần dọn định kỳ, phòng khách vừa check-out).<br>2. Trưởng bộ phận phân chia danh sách phòng cho từng nhân viên buồng phòng trên hệ thống. | - Tự động ưu tiên phân công dọn dẹp các phòng có khách yêu cầu dọn phòng đột xuất hoặc các phòng cần chuẩn bị đón khách check-in sớm. |
| **REQ-HKP-002** | Cập nhật trạng thái phòng qua di động | Nhân viên Buồng phòng | 1. Nhân viên buồng phòng mở ứng dụng di động xem danh sách phòng được giao.<br>2. Khi bắt đầu dọn phòng, chọn trạng thái "Đang dọn phòng" (Cleaning).<br>3. Khi hoàn tất dọn phòng, chọn trạng thái "Dọn xong - Chờ kiểm tra" (Inspecting). | - Trạng thái phòng trên giao diện sơ đồ phòng lễ tân phải được cập nhật thời gian thực ngay khi nhân viên buồng phòng thao tác trên ứng dụng di động. |
| **REQ-HKP-003** | Khai báo tiêu dùng Minibar & Amenities | Nhân viên Buồng phòng | 1. Trên ứng dụng di động, nhân viên buồng phòng chọn số phòng tương ứng.<br>2. Nhập số lượng đồ uống/đồ ăn nhẹ khách đã sử dụng trong phòng.<br>3. Nhấn "Gửi", hệ thống tự động tính tiền và đẩy trực tiếp mục chi phí này vào Folio của phòng đó tại quầy lễ tân. | - Chức năng này chỉ khả dụng khi phòng đang ở trạng thái "Occupied" (Khách đang lưu trú). |
| **REQ-HKP-004** | Báo cáo sự cố phòng & Khóa phòng bảo trì (Out of Order) | Nhân viên Buồng phòng, Nhân viên Kỹ thuật | 1. Phát hiện trang thiết bị hỏng hóc, nhân viên tạo phiếu báo cáo sự cố kèm ảnh chụp và mô tả lỗi trên ứng dụng di động.<br>2. Chuyển trạng thái phòng sang "Bảo trì" (Out of Order - OOO).<br>3. Bộ phận kỹ thuật tiếp nhận phiếu sửa chữa, sau khi xử lý xong cập nhật trạng thái "Đã sửa xong".<br>4. Phòng được tự động trả về trạng thái "Trống Bẩn" để bộ phận buồng phòng kiểm tra và dọn dẹp lại. | - Phòng ở trạng thái "Out of Order" sẽ tự động bị loại trừ khỏi danh sách phòng trống có thể bán trên hệ thống đặt phòng trực tuyến (Booking Engine) và Channel Manager. |

---

### 3.4. Phân hệ Quản lý Dịch vụ Ẩm thực và Tiện ích (F&B and Amenities Management)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-AMN-001** | Đặt bàn & Yêu cầu dịch vụ trực tuyến | Khách hàng | 1. Khách hàng quét mã QR đặt tại phòng để truy cập menu số của nhà hàng/spa.<br>2. Chọn món ăn uống hoặc chọn gói dịch vụ spa/gym, giờ sử dụng.<br>3. Xác nhận đặt dịch vụ. | - Hệ thống gửi thông báo tức thời (Push Notification) đến màn hình làm việc của nhân viên nhà hàng hoặc lễ tân spa. |
| **REQ-AMN-002** | Bán hàng dịch vụ phụ trợ (POS Terminal Interface) | Nhân viên Nhà hàng, Nhân viên Spa, Thu ngân | 1. Nhân viên tạo đơn hàng (Order) trên màn hình POS dịch vụ.<br>2. Khách hàng yêu cầu thanh toán bằng cách chuyển phí về phòng (Charge to Room).<br>3. Nhân viên nhập số phòng và họ tên khách hàng.<br>4. Hệ thống kiểm tra chéo trạng thái phòng phải là "Occupied" và đối chiếu chính xác họ tên khách hàng.<br>5. Nếu thông tin khớp, hệ thống ghi nhận chi phí vào Folio phòng tương ứng và in biên lai ký nợ cho khách ký xác nhận. | - Giới hạn hạn mức ghi nợ phòng (Credit Limit) tối đa 10.000.000 VND đối với khách lẻ không có thẻ tín dụng bảo lãnh.<br>- Nếu vượt quá hạn mức, hệ thống POS yêu cầu khách thanh toán trực tiếp bằng tiền mặt hoặc thẻ tại quầy. |
| **REQ-AMN-003** | Khấu hao nguyên vật liệu tự động (Basic Inventory Deduct) | Hệ thống (Hệ thống tự động) | 1. Mỗi khi một món ăn hoặc thức uống được thanh toán thành công trên hệ thống POS.<br>2. Hệ thống truy vấn bảng định lượng nguyên vật liệu (Recipe Card) đã thiết lập sẵn.<br>3. Tự động trừ số lượng nguyên vật liệu tương ứng trong kho hàng của bộ phận đó. | - Hệ thống phải cảnh báo bằng email/thông báo hệ thống khi số lượng tồn kho nguyên vật liệu xuống dưới mức an toàn (Safety Stock Level) được cấu hình trước. |

---

### 3.5. Phân hệ Quản lý Khách hàng và Khuyến mãi (CRM & Loyalty Management)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-CRM-001** | Hồ sơ khách hàng duy nhất (Single Guest Profile) | Hệ thống, Nhân viên CRM | 1. Khách hàng đặt phòng mới qua bất kỳ kênh nào.<br>2. Hệ thống chạy thuật toán đối sánh tự động dữ liệu (Matching Algorithm) dựa trên Email, Số điện thoại và Số CMND/CCCD/Passport.<br>3. Nếu khớp thông tin, hệ thống tự động gộp giao dịch vào hồ sơ khách hàng cũ (Guest Profile) để tránh trùng lặp dữ liệu và tích lũy lịch sử. | - Nhân viên CRM có quyền gộp hồ sơ thủ công nếu thuật toán đối sánh nghi ngờ và gửi yêu cầu phê duyệt. |
| **REQ-CRM-002** | Tích điểm và Phân hạng thành viên (Loyalty Engine) | Hệ thống (Hệ thống tự động) | 1. Khi khách hàng check-out và thanh toán hóa đơn thành công.<br>2. Hệ thống tính số điểm thưởng tích lũy dựa trên tỷ lệ chi tiêu thực tế (mặc định 10.000 VND = 1 điểm).<br>3. Cập nhật tổng điểm tích lũy của khách hàng.<br>4. Tự động nâng hạng thành viên (Bạc, Vàng, Kim Cương) khi tổng điểm đạt hạn mức quy định. | - Chỉ tính điểm thưởng cho phần doanh thu mà khách hàng thực chi thanh toán (loại trừ phần doanh thu được giảm giá hoặc thanh toán bằng voucher khuyến mãi). |
| **REQ-CRM-003** | Quản lý Chiến dịch khuyến mãi & Voucher | Nhân viên Marketing, Trưởng bộ phận | 1. Tạo chương trình khuyến mãi trên hệ thống (ví dụ: Giảm giá mùa hè, Ưu đãi cuối tuần).<br>2. Phát hành mã Voucher giảm giá theo số tiền cố định hoặc theo tỷ lệ phần trăm.<br>3. Thiết lập điều kiện áp dụng (hạng phòng áp dụng, thời gian đặt phòng, số đêm tối thiểu). | - Mỗi Voucher phát hành phải có mã định danh duy nhất kèm mã QR mã hóa để quét kiểm tra trực tiếp khi thanh toán. |

---

### 3.6. Phân hệ Quản lý Doanh thu, Hóa đơn và Thanh toán (Billing & Payment)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-BIL-001** | Xử lý thanh toán đa phương thức | Lễ tân, Thu ngân | 1. Khi thanh toán hóa đơn phòng hoặc dịch vụ.<br>2. Cho phép người dùng chọn một hoặc phối hợp nhiều phương thức thanh toán: Tiền mặt, Thẻ ngân hàng (quẹt qua máy POS liên kết), Chuyển khoản, Ví điện tử (quét mã QR động).<br>3. Hệ thống ghi nhận chi tiết số tiền thu được theo từng phương thức và mã giao dịch ngân hàng đối chiếu. | - Đối với các thanh toán qua thẻ ngân hàng hoặc ví điện tử, hệ thống PMS phải ghi nhận chính xác mã giao dịch tham chiếu (Transaction Reference ID) trả về từ cổng thanh toán. |
| **REQ-BIL-002** | Xuất hóa đơn tài chính (e-Invoice Integration) | Lễ tân, Kế toán | 1. Khách hàng yêu cầu xuất hóa đơn đỏ (VAT).<br>2. Lễ tân nhập thông tin doanh nghiệp (Mã số thuế, Tên công ty, Địa chỉ) và kiểm tra lại thông tin tiền phòng, dịch vụ chịu thuế.<br>3. Nhấn nút "Xuất Hóa đơn", PMS gửi yêu cầu API sang hệ thống hóa đơn điện tử đối tác (VNPT/Viettel).<br>4. Nhận hóa đơn điện tử định dạng PDF/XML được ký số thành công và tự động gửi email cho khách hàng. | - Thông tin hóa đơn đã xuất thành công không được phép chỉnh sửa trên PMS. Mọi thay đổi phải được thực hiện bằng nghiệp vụ xuất hóa đơn điều chỉnh hoặc hóa đơn thay thế theo luật quản lý thuế. |
| **REQ-BIL-003** | Quy trình Kiểm toán đêm (Night Audit) | Nhân viên Kiểm toán đêm (Night Auditor) | 1. Chạy quy trình chốt ca cuối ngày vào khung giờ 00:00 - 02:00 sáng hàng ngày.<br>2. Hệ thống tự động kiểm tra các trường hợp đặt phòng chưa nhận phòng (No-Show) để xử lý phạt theo chính sách hoặc chuyển trạng thái.<br>3. Tự động áp phí tiền phòng đêm đó (Post Room Charge) vào Folio của tất cả các phòng đang ở.<br>4. Tạo các báo cáo doanh thu, công suất phòng cuối ngày và chốt sổ dữ liệu để chuyển ngày làm việc mới trên hệ thống PMS. | - Khi quy trình Night Audit đang chạy, hệ thống PMS sẽ tạm khóa các chức năng sửa đổi dữ liệu hóa đơn của ngày cũ để đảm bảo tính toàn vẹn số liệu tài chính. |

---

### 3.7. Phân hệ Báo cáo và Quản trị Tài chính (Analytics & Reporting)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-REP-001** | Dashboard Quản trị thời gian thực | Ban Giám đốc, Trưởng bộ phận | 1. Hiển thị báo cáo trực quan dưới dạng biểu đồ trên trang chủ quản trị.<br>2. Các chỉ số hiển thị gồm: Tỷ lệ lấp đầy phòng (Occupancy Rate), Doanh thu bình quân mỗi phòng khả dụng (RevPAR), Giá phòng bình quân mỗi ngày (ADR), Tổng doanh thu trong ngày phân tích theo từng dịch vụ. | - Dữ liệu biểu đồ phải được tự động làm mới sau mỗi 5 phút hoặc khi người dùng nhấn nút làm mới thủ công. |
| **REQ-REP-002** | Xuất báo cáo tài chính chi tiết | Kế toán trưởng, Quản lý | 1. Chọn loại báo cáo cần xuất (Báo cáo doanh thu theo ca, Báo cáo thuế GTGT đầu ra, Báo cáo công nợ công ty đối tác, Báo cáo hiệu quả phòng theo mùa vụ).<br>2. Chọn khoảng thời gian cần lọc báo cáo.<br>3. Nhấn "Xuất báo cáo", hệ thống tạo file và tải về dưới định dạng Excel (.xlsx) hoặc PDF. | - File báo cáo xuất ra phải có dấu bản quyền (Watermark) của khách sạn/resort và ghi rõ tên tài khoản nhân viên xuất, thời gian xuất báo cáo. |
| **REQ-REP-003** | Báo cáo khai báo tạm trú công an (Police Registration Report) | Lễ tân, Quản lý | 1. Hệ thống tự động tổng hợp danh sách khách lưu trú mới nhận phòng trong ngày (bao gồm các thông tin cá nhân bắt buộc: Họ tên, Ngày sinh, Quốc tịch, Số CCCD/Hộ chiếu, Ngày đến, Ngày đi).<br>2. Xuất file báo cáo định dạng XML/Excel chuẩn theo yêu cầu của Cổng dịch vụ công quản lý tạm trú công an địa phương. | - Quy trình xuất dữ liệu phải tuân thủ nghiêm ngặt chuẩn cấu trúc dữ liệu do Cơ quan Công an quy định. |

---

### 3.8. Phân hệ Quản trị Hệ thống và Phân quyền (System Administration)

| Mã yêu cầu (Req-ID) | Tên chức năng | Tác nhân thực hiện | Luồng xử lý chính | Quy tắc nghiệp vụ & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-ADM-001** | Phân quyền người dùng theo vai trò (RBAC) | Quản trị viên (Admin) | 1. Định nghĩa các vai trò trong khách sạn (Lễ tân, Buồng phòng, Kế toán, Quản lý bộ phận, Ban giám đốc).<br>2. Cấu hình chi tiết quyền hạn cho từng vai trò (Xem, Thêm mới, Sửa đổi, Xóa, Phê duyệt vượt cấp).<br>3. Gán tài khoản nhân viên vào vai trò tương ứng. | - Một nhân viên chỉ được sở hữu các quyền hạn tương thích với chức năng nghiệp vụ của mình.<br>- Mọi hành vi gán quyền hoặc thay đổi quyền của tài khoản phải được thực hiện bởi tài khoản Admin cao cấp nhất. |
| **REQ-ADM-002** | Nhật ký hoạt động hệ thống (System Audit Trail) | Quản trị viên (Admin) | 1. Hệ thống tự động ghi lại toàn bộ hành vi của người dùng trên hệ thống PMS.<br>2. Thông tin lưu trữ bao gồm: Mã tài khoản nhân viên, Địa chỉ IP thiết bị, Thời gian thực hiện, Loại hành động (Thêm/Sửa/Xóa/Xem), Dữ liệu trước khi sửa và Dữ liệu sau khi sửa. | - Nhật ký Audit Trail không thể bị sửa xóa hay vô hiệu hóa bởi bất kỳ người dùng nào, kể cả tài khoản Quản trị viên (Admin). Dữ liệu nhật ký phải được lưu trữ tối thiểu 5 năm để phục vụ công tác thanh tra, kiểm toán. |
| **REQ-ADM-003** | Quản lý Cấu hình tham số hệ thống | Quản trị viên (Admin) | 1. Cấu hình các tham số vận hành toàn hệ thống: Danh sách hạng phòng, Số lượng phòng, Giờ quy định nhận phòng (Check-in time: mặc định 14:00) và trả phòng (Check-out time: mặc định 12:00), Tỷ lệ thuế VAT, Phí phục vụ, Cấu hình múi giờ hệ thống. | - Các thay đổi về cấu hình tham số hệ thống chỉ có hiệu lực kể từ thời điểm thiết lập được lưu thành công, không làm thay đổi các giao dịch tài chính đã hoàn thành trong quá khứ. |

---

## 4. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 4.1. Yêu cầu về Hiệu năng (Performance Requirements)
- **Thời gian phản hồi hệ thống (System Latency):** 
  - Thời gian tải trang chính của sơ đồ phòng và hiển thị dữ liệu phòng trống phải dưới **1.5 giây** trong điều kiện mạng tiêu chuẩn.
  - Thời gian xử lý ghi dữ liệu giao dịch đặt phòng hoặc check-in thành công phải dưới **2.0 giây**.
- **Khả năng chịu tải (Concurrency):** Hệ thống phải đáp ứng tối thiểu **5,000 kết nối đồng thời** của khách hàng trên Cổng đặt phòng trực tuyến (Booking Engine) và **500 nhân viên thao tác đồng thời** trên hệ thống quản lý Back-office mà không xảy ra hiện tượng treo ứng dụng hoặc mất gói tin dữ liệu.
- **Tốc độ đồng bộ:** Việc đồng bộ cập nhật lượng phòng trống lên các kênh OTA (đồng bộ qua Channel Manager) phải hoàn thành trong vòng **30 giây** kể từ khi trạng thái phòng thay đổi trên PMS.

### 4.2. Yêu cầu về An toàn và Bảo mật (Security & Safety Requirements)
- **Mã hóa dữ liệu (Data Encryption):**
  - Toàn bộ dữ liệu truyền tải giữa thiết bị người dùng và máy chủ cloud phải được mã hóa bằng giao thức HTTPS với chứng chỉ bảo mật **TLS 1.3**.
  - Các thông tin cá nhân nhạy cảm của khách lưu trú (như số CMND/CCCD/Hộ chiếu, số điện thoại, mật khẩu tài khoản) phải được mã hóa một chiều hoặc hai chiều bằng thuật toán mã hóa mạnh (ví dụ: **bcrypt** đối với mật khẩu, **AES-256** đối với thông tin định danh cá nhân) khi lưu giữ trong cơ sở dữ liệu.
- **Bảo mật thẻ thanh toán (Payment Security):** Hệ thống không được lưu trữ thông tin số thẻ tín dụng (CVV, số thẻ đầy đủ) của khách hàng dưới dạng văn bản rõ. Việc xử lý thông tin thẻ phải tuân thủ nghiêm ngặt tiêu chuẩn **PCI-DSS** cấp độ mới nhất.
- **Bảo mật truy cập:** Hỗ trợ cơ chế đăng nhập một lần (SSO) và bắt buộc xác thực 2 yếu tố (MFA - Multi-Factor Authentication) đối với tất cả các tài khoản có quyền truy cập quản trị hệ thống hoặc xuất dữ liệu báo cáo tài chính.

### 4.3. Yêu cầu về Tính sẵn sàng và Khả năng chịu lỗi (Availability & Reliability)
- **Độ sẵn sàng hệ thống (SLA):** Hệ thống phải đảm bảo hoạt động liên tục **24/7/365** với thời gian hoạt động tối thiểu đạt **99.9%** mỗi năm (tương ứng tổng thời gian ngừng hoạt động ngoài kế hoạch không quá 8.76 giờ/năm).
- **Khả năng sao lưu và phục hồi dữ liệu (Backup & Disaster Recovery):**
  - Cơ sở dữ liệu phải được tự động sao lưu dự phòng hàng ngày (Daily Auto Backup) và lưu trữ phân tán tại ít nhất hai vùng địa lý (Multi-region Replication).
  - Chỉ số thời gian phục hồi mục tiêu (**RTO**) phải dưới **4 giờ** và chỉ số điểm phục hồi mục tiêu (**RPO**) phải dưới **1 giờ** trong trường hợp xảy ra thảm họa phần cứng máy chủ.

### 4.4. Yêu cầu về Khả năng mở rộng và Bảo trì (Scalability & Maintainability)
- **Kiến trúc dịch vụ (Microservices-ready):** Hệ thống phải được thiết kế theo hướng module hóa rõ ràng (Modular Monolith) hoặc kiến trúc vi dịch vụ (Microservices) để dễ dàng nâng cấp riêng biệt từng phân hệ (ví dụ: nâng cấp module POS nhà hàng mà không làm gián đoạn phân hệ Đặt phòng cốt lõi).
- **Định dạng dữ liệu chuẩn:** Mọi trao đổi dữ liệu giữa các module phải tuân thủ định dạng chuẩn JSON thông qua các API nội bộ được ghi chép tài liệu kỹ lưỡng (Swagger/OpenAPI).

### 4.5. Khả năng tương thích và Tiêu chuẩn hóa (Usability & Compliance)
- **Khả năng tương thích trình duyệt (Browser Compatibility):** Hệ thống giao diện web dành cho nhân viên (PMS Back-office) phải hiển thị và vận hành đồng nhất trên 99% các trình duyệt máy tính hiện hành mà không yêu cầu cài đặt thêm plugin bên ngoài.
- **Tiêu chuẩn thiết kế đáp ứng (Responsive Design):** Giao diện của Cổng đặt phòng trực tuyến (Booking Engine) phải tự động tối ưu hóa hiển thị (Responsive UI) trên mọi kích thước màn hình thiết bị di động (Smartphones, Tablets) và PC. Giao diện buồng phòng phải được tối ưu cho các thiết bị cầm tay màn hình nhỏ.

---

## 5. GIAO DIỆN HỆ THỐNG VÀ TÍCH HỢP BÊN NGOÀI (SYSTEM INTERFACES)

### 5.1. Giao diện Người dùng (User Interfaces)
- **Nguyên tắc thiết kế tổng quát (UI/UX Guidelines):** 
  - Giao diện người dùng phải tuân thủ triết lý thiết kế phẳng hiện đại (Flat Design), sử dụng các tông màu chủ đạo tạo cảm giác sạch sẽ, cao cấp (như màu xanh dương đậm Navy `#1E3A8A` cho thanh điều hướng, kết hợp màu vàng cát `#D97706` tạo cảm giác sang trọng của khu nghỉ dưỡng).
  - Mọi thao tác nghiệp vụ cốt lõi tại quầy lễ tân (như check-in, check-out nhanh) phải được thiết kế để hoàn tất trong tối đa **3 lượt click chuột**.
- **Hiển thị thông báo (Notification UI):** Hệ thống có thanh thông báo đẩy thời gian thực ở góc phải màn hình để hiển thị các cảnh báo quan trọng (ví dụ: phòng OOO đã sửa xong, yêu cầu dọn phòng khẩn cấp từ khách, giao dịch đặt phòng OTA bị lỗi cần xử lý thủ công).

### 5.2. Giao diện Phần cứng (Hardware Interfaces)
- **Tích hợp Bộ mã hóa thẻ từ phòng (RFID Keycard Encoder):** 
  - Hệ thống PMS kết nối với bộ ghi thẻ từ đặt tại quầy lễ tân qua cổng giao tiếp USB hoặc giao thức mạng TCP/IP.
  - PMS sẽ gọi thư viện SDK (Dynamic Link Library - DLL hoặc Web Service cục bộ) do hãng sản xuất khóa thẻ cung cấp để thực hiện thao tác: Đọc thông tin thẻ, Ghi thông tin mã hóa (Mã số phòng, Ngày giờ hết hạn thẻ trùng khớp với thông tin lưu trú của khách trên Folio).
- **Tích hợp Máy in hóa đơn (Receipt Printer) & Ngăn kéo đựng tiền (Cash Drawer):**
  - Kết nối với các loại máy in hóa đơn nhiệt chuyên dụng (khổ 80mm - K80) thông qua trình điều khiển máy in chuẩn của hệ điều hành.
  - Ngăn kéo đựng tiền tự động bật mở (Trigger Cash Drawer Open) khi nhân viên lễ tân thực hiện lệnh in hóa đơn thanh toán bằng tiền mặt trên PMS.

### 5.3. Giao diện Phần mềm và Tích hợp bên thứ ba (Software Interfaces & API Integrations)

```mermaid
flowchart LR
    PMS["Hệ thống PMS (HRMS)"]
    
    PG["Cổng Thanh toán\n(VNPAY, MoMo, Stripe)"]
    CM["Channel Manager\n(Siteminder, D-Edge)"]
    EI["Hóa đơn điện tử\n(VNPT, Viettel)"]
    KC["Phần mềm quản lý Khóa thẻ từ"]
    
    PMS <-->|REST API / JSON| PG
    PMS <-->|REST API / XML| CM
    PMS <-->|REST API / JSON| EI
    PMS <-->|Local API/SDK / C++| KC
```

Hệ thống cung cấp cơ chế tích hợp thông qua Webhooks và API RESTful bảo mật với các dịch vụ bên ngoài:

- **Tích hợp Cổng thanh toán (Payment Gateway Integration API):**
  - Tích hợp cổng thanh toán nội địa (VNPAY, MoMo) và quốc tế (Stripe) vào Cổng đặt phòng trực tuyến (Booking Engine) để thực hiện trừ tiền đặt cọc phòng trực tiếp.
  - Sử dụng cơ chế chữ ký số bảo mật (HMAC SHA512) để xác minh tính toàn vẹn của kết quả giao dịch thanh toán gửi về từ ngân hàng/cổng thanh toán.
- **Tích hợp Quản lý Kênh phân phối (Channel Manager API):**
  - Tích hợp thông qua giao thức API XML/JSON của các đơn vị cung cấp Channel Manager lớn (như SiteMinder, D-EDGE).
  - PMS xuất bản thông tin số phòng trống khả dụng (Room Inventory) và bảng giá phòng theo thời gian thực.
  - Channel Manager đẩy về PMS các gói tin đặt phòng mới chứa thông tin chi tiết: tên khách hàng, nguồn OTA đặt, thông tin thanh toán bảo lãnh của đại lý.
- **Tích hợp Phần mềm Hóa đơn Điện tử (e-Invoice Provider API):**
  - Kết nối trực tiếp với API của nhà cung cấp giải pháp hóa đơn điện tử (Viettel S-Invoice hoặc VNPT Invoice).
  - PMS tự động gửi gói tin XML chứa đầy đủ thông tin mã số thuế, tên khách hàng, chi tiết các mục dịch vụ lưu trú và số tiền trước thuế, thuế suất VAT, tổng tiền sau thuế để hệ thống hóa đơn điện tử ký số và xuất hóa đơn chính thức.
- **Tích hợp Hệ thống Khai báo tạm trú trực tuyến (Police Registration Portal):**
  - Cung cấp API hoặc công cụ xuất tệp tin dữ liệu chuẩn định dạng XML để đồng bộ tự động dữ liệu thông tin khách lưu trú hàng ngày gửi trực tiếp tới máy chủ dữ liệu quản lý lưu trú của Công an cấp Tỉnh/Thành phố.
