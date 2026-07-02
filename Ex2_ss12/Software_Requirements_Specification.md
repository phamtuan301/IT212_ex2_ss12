# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SOFTWARE REQUIREMENTS SPECIFICATION - SRS)
## HỆ THỐNG MỞ TÀI KHOẢN TRỰC TUYẾN QUA eKYC (ONLINE ACCOUNT OPENING VIA eKYC SYSTEM)

---

### THÔNG TIN TÀI LIỆU
* **Dự án**: Hệ thống Ngân hàng số - Phân hệ eKYC (Digital Banking - eKYC Module)
* **Tài liệu**: Software Requirements Specification (SRS)
* **Quy chuẩn áp dụng**: IEEE 830 / IEEE 29148
* **Phiên bản**: v1.0
* **Trạng thái**: Trình duyệt
* **Ngày tạo**: 02/07/2026
* **Bảo mật**: Nội bộ Ngân hàng (Confidential)

---

## 1. INTRODUCTION

### 1.1 Purpose
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu nghiệp vụ, yêu cầu chức năng, yêu cầu phi chức năng, kiến trúc hệ thống và giao thức tương tác giữa các phân hệ thuộc Giải pháp mở tài khoản trực tuyến qua phương thức định danh điện tử (eKYC) trên ứng dụng di động (Mobile Banking) thuộc Ngân hàng số.

Tài liệu này đóng vai trò là nguồn dữ liệu kỹ thuật và nghiệp vụ duy nhất để:
* **Đội ngũ Phát triển Phần mềm (Development Team)**: Thiết kế kiến trúc chi tiết, xây dựng cơ sở dữ liệu, viết mã nguồn cho các ứng dụng Front-end (iOS, Android) và các dịch vụ Backend API.
* **Đội ngũ Kiểm thử Chất lượng (QA/QC Team)**: Xây dựng kịch bản kiểm thử (Test Cases), quy trình kiểm thử tự động, kiểm thử hiệu năng và bảo mật nhằm đảm bảo hệ thống vận hành đúng đặc tả.
* **Đội ngũ Quản lý Dự án và Vận hành (Project Management & DevOps)**: Theo dõi tiến độ triển khai, cấu hình các môi trường kiểm thử và vận hành chính thức (UAT, Production).
* **Đội ngũ Kiểm soát viên & Quản trị viên (eKYC Checkers & Admin)**: Hiểu rõ cơ chế hoạt động, luồng phê duyệt và các quy tắc nghiệp vụ để thực hiện công tác quản trị và phê duyệt hàng ngày.

---

### 1.2 Scope
Hệ thống eKYC được phát triển nhằm tự động hóa toàn bộ quy trình tiếp nhận thông tin, định danh khách hàng cá nhân và kích hoạt tài khoản thanh toán trực tuyến. Phạm vi chức năng của hệ thống bao gồm:

* **Đăng ký tài khoản và Xác thực thiết bị**: Tiếp nhận thông tin số điện thoại, email, gửi và xác thực mã OTP.
* **Chụp ảnh và Nhận dạng ký tự quang học (OCR)**: Chụp ảnh thẻ Căn cước công dân (CCCD) gắn chip, kiểm tra chất lượng ảnh chụp và trích xuất dữ liệu tự động.
* **Đọc dữ liệu CCCD qua NFC (NFC Reading)**: Truy cập và giải mã thông tin mã hóa bảo mật được lưu trữ trong chip của thẻ CCCD bằng giao thức NFC trên thiết bị di động.
* **Định danh sinh trắc học khuôn mặt (Liveness Detection & Face Matching)**: Kiểm tra thực thể sống để chống giả mạo sinh trắc học và so khớp ảnh selfie trực tiếp của khách hàng với ảnh chân dung kỹ thuật số được lưu trong chip CCCD.
* **Tra cứu phòng chống rửa tiền và nợ xấu (AML & Blacklist Screening)**: Tự động đối chiếu thông tin khách hàng với danh sách đen (Blacklist) rửa tiền, khủng bố, danh sách PEP và thông tin nợ xấu CIC.
* **Tích hợp Core Banking và Kích hoạt tài khoản (Core Banking Integration)**: Khởi tạo mã định danh khách hàng (CIF), số tài khoản thanh toán và các dịch vụ đi kèm, gửi thông báo kích hoạt thành công qua SMS và Email Gateway.
* **Hàng đợi Phê duyệt thủ công (Backoffice Dashboard)**: Cung cấp giao diện cho Kiểm soát viên eKYC thực hiện phê duyệt thủ công các hồ sơ nghi vấn hoặc nằm trong ngưỡng cảnh báo.

---

### 1.3 Definitions, Acronyms

Dưới đây là danh sách các thuật ngữ, từ viết tắt được sử dụng trong toàn bộ tài liệu:

| Thuật ngữ / Từ viết tắt | Giải thích chi tiết |
| :--- | :--- |
| **eKYC** | Electronic Know Your Customer - Định danh khách hàng bằng phương thức điện tử từ xa mà không cần gặp mặt trực tiếp. |
| **OCR** | Optical Character Recognition - Nhận dạng ký tự quang học, công nghệ chuyển đổi ảnh chụp giấy tờ thành dữ liệu văn bản. |
| **NFC** | Near Field Communication - Công nghệ giao tiếp trường gần, cho phép truyền tải dữ liệu giữa thẻ CCCD gắn chip và đầu đọc của thiết bị di động. |
| **AML** | Anti-Money Laundering - Quy trình phòng chống rửa tiền theo các quy định pháp luật hiện hành. |
| **API** | Application Programming Interface - Giao diện lập trình ứng dụng, phương thức kết nối giữa các thành phần phần mềm. |
| **OTP** | One-Time Password - Mật khẩu sử dụng một lần, dùng để xác thực giao dịch hoặc quyền sở hữu số điện thoại trong thời gian ngắn. |
| **CIF** | Customer Information File - Mã định danh khách hàng duy nhất trên hệ thống Core Banking của ngân hàng. |
| **Core Banking** | Hệ thống ngân hàng lõi, quản lý toàn bộ dữ liệu tài khoản, giao dịch, số dư và thông tin khách hàng của ngân hàng. |
| **Liveness Detection** | Thuật toán kiểm tra thực thể sống, phát hiện xem khuôn mặt trước camera là người thật đang tương tác hay là ảnh chụp/video/mặt nạ giả mạo. |
| **Face Matching** | Thuật toán so khớp sinh trắc học khuôn mặt, tính toán mức độ tương đồng giữa hai hình ảnh chân dung khác nhau. |
| **STP** | Straight Through Processing - Luồng xử lý tự động xuyên suốt từ đầu đến cuối mà không cần có sự can thiệp thủ công của con người. |
| **KYC** | Know Your Customer - Quy trình nhận biết và xác minh danh tính của khách hàng trước khi cung cấp dịch vụ ngân hàng. |
| **Blacklist** | Danh sách đen chứa thông tin các cá nhân, tổ chức bị hạn chế hoặc cấm giao dịch do liên quan đến rửa tiền, tài trợ khủng bố, hoặc nợ xấu nhóm cao. |
| **PEP** | Politically Exposed Person - Cá nhân có ảnh hưởng chính trị, thuộc đối tượng cần giám sát đặc biệt trong quy trình phòng chống rửa tiền. |
| **FATCA** | Foreign Account Tax Compliance Act - Đạo luật tuân thủ thuế đối với chủ tài khoản nước ngoài của Hoa Kỳ. |
| **CIC** | Credit Information Center - Trung tâm Thông tin Tín dụng Quốc gia Việt Nam, nơi lưu trữ lịch sử tín dụng của khách hàng. |
| **ICAO** | International Civil Aviation Organization - Tổ chức Hàng không Dân dụng Quốc tế, định nghĩa tiêu chuẩn bảo mật cho hộ chiếu và thẻ căn cước gắn chip điện tử. |
| **NHNN** | Ngân hàng Nhà nước Việt Nam. |

---

## 2. OVERALL DESCRIPTION

### 2.1 Product Perspective
Hệ thống eKYC được thiết kế theo kiến trúc hướng dịch vụ (Service-Oriented Architecture - SOA) kết hợp API Gateway để kết nối các kênh Front-end với các dịch vụ Backend Core Banking và bên thứ ba. Sơ đồ khối tương tác giữa các thành phần phần mềm được mô tả dưới đây:

* **Mobile App (iOS/Android)**: Kênh tương tác trực tiếp với Khách hàng. Thực hiện thu thập ảnh chụp CCCD, đọc NFC, quay video khuôn mặt và gửi các yêu cầu đăng ký về Backend eKYC qua kết nối HTTPS bảo mật.
* **Backend eKYC (API Gateway & Logic Services)**: Phân hệ trung tâm tiếp nhận yêu cầu từ Mobile App, điều phối luồng nghiệp vụ eKYC, lưu trữ trạng thái hồ sơ, xử lý các quy tắc thẩm định tự động và điều hướng dữ liệu sang các dịch vụ vệ tinh.
* **OCR API**: Dịch vụ xử lý ảnh chụp CCCD để trích xuất dữ liệu text và trả về kết quả kiểm tra chất lượng ảnh (mờ, lóa, mất góc).
* **Face Matching & Liveness API**: Dịch vụ xử lý sinh trắc học nhận dạng thực thể sống và thực hiện tính toán độ tương đồng giữa ảnh chụp selfie và ảnh kỹ thuật số gốc trích xuất từ chip.
* **AML Service**: Dịch vụ đối chiếu danh tính khách hàng với danh sách cấm vận toàn cầu, danh sách PEP và hệ thống kiểm tra nợ xấu nội bộ.
* **Cơ sở dữ liệu Quốc gia về Dân cư / Cổng xác thực của Bộ Công An**: Xác thực tính hợp lệ của dữ liệu thẻ CCCD dựa trên chữ ký số ICAO lưu trong chip thông qua cổng tích hợp.
* **Core Banking System**: Hệ thống Core chính của ngân hàng, tiếp nhận yêu cầu khởi tạo CIF và Tài khoản thanh toán từ Backend eKYC khi hồ sơ đạt trạng thái Phê duyệt.
* **SMS & Email Gateway**: Hệ thống gửi tin nhắn SMS OTP và Email thông báo thông tin tài khoản cho khách hàng.
* **Database**: Hệ thống cơ sở dữ liệu lưu trữ tạm thời thông tin phiên đăng ký, hồ sơ eKYC chi tiết, kết quả đối chiếu sinh trắc học và lịch sử phê duyệt của Kiểm soát viên (Audit Log).

---

### 2.2 User Classes and Characteristics

Hệ thống phục vụ ba nhóm người dùng chính được phân quyền rõ ràng:

| Đối tượng người dùng | Mô tả vai trò | Quyền hạn trên hệ thống |
| :--- | :--- | :--- |
| **Khách hàng** | Người dùng vãng lai sử dụng thiết bị di động cá nhân để đăng ký mở tài khoản ngân hàng số. | * Sử dụng ứng dụng di động để nhập thông tin cá nhân.<br>* Chụp ảnh CCCD, thực hiện quét NFC, và quay video nhận diện sinh trắc học.<br>* Xác nhận thông tin và gửi yêu cầu đăng ký mở tài khoản. |
| **Kiểm soát viên eKYC (Checker)** | Nhân viên Backoffice thuộc Phòng Vận hành Ngân hàng số hoặc Trung tâm Định danh eKYC. | * Truy cập Backoffice Portal để xem danh sách hồ sơ ở trạng thái "Chờ duyệt thủ công".<br>* So sánh đối chiếu trực quan thông tin OCR, dữ liệu chip, ảnh chụp gốc và ảnh selfie.<br>* Thực hiện phê duyệt hoặc từ chối hồ sơ eKYC kèm theo lý do cụ thể. |
| **Quản trị viên hệ thống (Admin)** | Nhân viên kỹ thuật hoặc vận hành nghiệp vụ cao cấp của ngân hàng. | * Quản lý danh mục tài khoản người dùng Backoffice (Checker).<br>* Thiết lập và thay đổi cấu hình tham số hệ thống (Ngưỡng điểm so khớp khuôn mặt, Hạn mức giao dịch, Thời gian timeout, Cấu hình thông số OTP).<br>* Truy xuất báo cáo thống kê hiệu năng, tỷ lệ STP, tỷ lệ phê duyệt và xem log kiểm toán (Audit Logs). |

---

### 2.3 Constraints

Quá trình xây dựng và vận hành hệ thống eKYC phải tuân thủ nghiêm ngặt các ràng buộc sau:

#### 2.3.1 Business Constraints (Ràng buộc nghiệp vụ)
* **Độ tuổi đăng ký**: Khách hàng phải từ đủ 18 tuổi trở lên (tính theo ngày sinh trên CCCD đến ngày đăng ký).
* **Độc bản thông tin**: Mỗi Số điện thoại và Số CCCD chỉ được liên kết với một khách hàng duy nhất. Hệ thống không cho phép mở tài khoản trùng lặp thông tin đã tồn tại trên Core Banking.
* **Hạn mức giao dịch mặc định**: Tài khoản mở qua phương thức eKYC trực tuyến không được vượt quá hạn mức giao dịch ghi nợ 100.000.000 VND/khách hàng/tháng theo quy định của Ngân hàng Nhà nước Việt Nam.

#### 2.3.2 Technology Constraints (Ràng buộc công nghệ)
* **Hỗ trợ phần cứng di động**:
  * Chức năng quét NFC yêu cầu thiết bị chạy hệ điều hành iOS (từ iPhone 7 trở lên, iOS 13+) hoặc Android hỗ trợ chip NFC vật lý đang bật.
  * Camera trước của thiết bị di động phải có độ phân giải tối thiểu 5 Megapixels, camera sau hỗ trợ Autofocus để đảm bảo chất lượng ảnh chụp CCCD và video liveness.
* **Kết nối mạng**: Thiết bị di động của khách hàng cần có kết nối mạng Internet ổn định (tốc độ tối thiểu 3G/4G/Wifi từ 5Mbps trở lên) để đảm bảo không bị ngắt kết nối trong lúc truyền tải tệp tin ảnh và video dung lượng lớn.
* **Mã hóa truyền tin**: Toàn bộ luồng giao tiếp dữ liệu giữa Client và Server phải sử dụng giao thức TLS 1.3 bảo mật, ngăn chặn các cuộc tấn công trung gian (Man-in-the-Middle).
* **Mã hóa lưu trữ**: Dữ liệu định danh cá nhân nhạy cảm phải được mã hóa bằng thuật toán AES-256 trước khi ghi xuống cơ sở dữ liệu.

#### 2.3.3 Legal Constraints (Ràng buộc pháp lý)
* **Thông tư 16/2020/TT-NHNN**: Tuân thủ quy định của Ngân hàng Nhà nước về việc hướng dẫn mở và sử dụng tài khoản thanh toán bằng phương thức điện tử.
* **Quyết định 2345/QĐ-NHNN**: Tuân thủ các giải pháp an toàn, bảo mật trong thanh toán trực tuyến và thanh toán thẻ ngân hàng, đảm bảo tính xác thực sinh trắc học trùng khớp dữ liệu gốc của Bộ Công An.
* **Nghị định 13/2023/NĐ-CP**: Tuân thủ Quy định về Bảo vệ dữ liệu cá nhân, đảm bảo sự đồng ý của khách hàng trước khi thu thập, xử lý dữ liệu nhạy cảm và không được lưu trữ dữ liệu sinh trắc học thô sau khi so khớp hoàn tất.

---

## 3. SPECIFIC FUNCTIONAL REQUIREMENTS

---

### MODULE 1: ĐĂNG KÝ TÀI KHOẢN (ACCOUNT REGISTRATION)

#### Mục tiêu:
Thiết lập phiên đăng ký mới cho khách hàng thông qua việc thu thập và xác thực thông tin số điện thoại di động cá nhân và email, đảm bảo quyền sở hữu thiết bị của khách hàng thông qua mã xác thực sử dụng một lần (OTP).

#### Luồng xử lý tổng quan:
Khách hàng nhập Số điện thoại và Email -> Hệ thống gửi OTP SMS -> Khách hàng nhập OTP -> Xác thực thành công -> Khởi tạo ID phiên đăng ký (Session ID) và cho phép chuyển sang bước tiếp theo.

#### Dữ liệu đầu vào (Input):
* Số điện thoại di động (Chuỗi ký tự, tối đa 10 chữ số tại Việt Nam).
* Địa chỉ Email (Chuỗi ký tự, định dạng RFC 5322).
* Đồng ý Điều khoản & Điều kiện (Boolean, bắt buộc chọn true).

#### Dữ liệu đầu ra (Output):
* Mã OTP được gửi qua SMS Gateway.
* Trạng thái xác thực OTP (Success/Failed).
* Phiên làm việc (Session ID) có hiệu lực 10 phút.

#### Quy tắc nghiệp vụ (Business Rules):
* Số điện thoại phải thuộc các đầu số nhà mạng đang hoạt động hợp pháp tại Việt Nam (Viettel, VinaPhone, MobiFone, Vietnamobile, Gmobile, Wintel, v.v.).
* Số điện thoại chưa được đăng ký tài khoản hoạt động nào tại ngân hàng (xác thực thời gian thực qua Core Banking).
* Mã OTP gồm 6 chữ số ngẫu nhiên, có thời hạn sử dụng trong vòng 120 giây kể từ thời điểm gửi tin nhắn thành công.

#### Ràng buộc kiểm tra dữ liệu (Validation Rules):
* Kiểm tra định dạng số điện thoại: Phải bắt đầu bằng số `0`, tổng chiều dài đúng 10 ký tự số, không chứa khoảng trắng hoặc ký tự đặc biệt.
* Kiểm tra định dạng email: Phải có ký tự `@`, tên miền hợp lệ (ví dụ: `gmail.com`, `yahoo.com`, `outlook.com`...).
* Người dùng phải tích chọn checkbox đồng ý với điều khoản sử dụng của ngân hàng. Nếu chưa chọn, nút "Gửi mã OTP" sẽ bị vô hiệu hóa (Disabled).

#### Xử lý ngoại lệ (Exception Handling):
* Số điện thoại đã tồn tại trên Core Banking: Hệ thống dừng luồng đăng ký, hiển thị thông báo: *"Số điện thoại đã được đăng ký tài khoản tại ngân hàng. Vui lòng sử dụng tính năng Khôi phục mật khẩu hoặc liên hệ hotline 1900xxxx để được hỗ trợ"*.
* Nhập sai mã OTP quá 3 lần: Hệ thống khóa phiên đăng ký và không cho phép thực hiện lại quy trình đăng ký bằng số điện thoại này trong vòng 15 phút.
* OTP hết hạn (quá 120 giây): Ứng dụng hiển thị thông báo *"Mã OTP đã hết hiệu lực. Vui lòng nhấn Gửi lại để nhận mã mới"*. Hệ thống chỉ cho phép khách hàng nhấn nút "Gửi lại OTP" sau khi thời gian đếm ngược 60 giây kếtthuốc.

#### Tiêu chí nghiệm thu (Acceptance Criteria):
* Đảm bảo tin nhắn OTP được gửi đến điện thoại khách hàng trong vòng tối đa 10 giây kể từ khi nhấn nút.
* Giao diện Mobile App phải hiển thị chính xác đồng hồ đếm ngược từ 120 giây xuống 0 giây.

---

#### Đặc tả chức năng chi tiết Module 1:

##### Requirement ID: FR-01.1
* **Requirement Name**: Đăng ký thông tin liên hệ và Đồng ý Điều khoản dịch vụ
* **Description**: Hệ thống cho phép người dùng nhập Số điện thoại, Email và lựa chọn đồng ý với các Điều khoản & Điều kiện sử dụng dịch vụ eKYC của ngân hàng để bắt đầu quy trình.
* **Priority**: High
* **Actor**: Khách hàng vãng lai
* **Pre-condition**: Khách hàng đã mở ứng dụng Mobile Banking lần đầu và chọn tính năng "Mở tài khoản trực tuyến".
* **Main Flow**:
  1. Khách hàng nhập Số điện thoại vào trường "Số điện thoại".
  2. Khách hàng nhập Email cá nhân vào trường "Địa chỉ Email".
  3. Khách hàng nhấn đọc các điều khoản và tích chọn vào ô "Tôi đồng ý với các Điều khoản & Điều kiện sử dụng dịch vụ".
  4. Hệ thống kiểm tra tính hợp lệ của dữ liệu đầu vào.
  5. Nút "Tiếp tục" được kích hoạt, khách hàng nhấn chọn để chuyển sang bước tiếp theo.
* **Alternative Flow**:
  * *Hành vi 1*: Khách hàng nhập số điện thoại không hợp lệ (ví dụ: `012345678` - chỉ có 9 số). Hệ thống hiển thị thông báo lỗi ngay dưới trường nhập liệu: *"Số điện thoại không đúng định dạng. Vui lòng kiểm tra lại"*. Nút "Tiếp tục" vẫn ở trạng thái vô hiệu hóa.
  * *Hành vi 2*: Khách hàng nhập số điện thoại đã đăng ký tài khoản ngân hàng trước đó. Hệ thống hiển thị thông báo dạng Pop-up: *"Số điện thoại đã tồn tại trong hệ thống. Vui lòng đăng nhập hoặc liên hệ hotline để được hỗ trợ"* và dừng luồng xử lý.
* **Post-condition**: Hệ thống ghi nhận thông tin liên hệ tạm thời và kích hoạt yêu cầu tạo mã OTP.
* **Acceptance Criteria**:
  * Trường "Số điện thoại" chỉ cho phép nhập ký tự số (0-9).
  * Nút "Tiếp tục" chỉ sáng lên khi toàn bộ các validation kiểm tra dữ liệu đầu vào thành công.

##### Requirement ID: FR-01.2
* **Requirement Name**: Gửi và Xác thực mã OTP qua SMS
* **Description**: Hệ thống tự động tạo mã OTP gồm 6 chữ số, gửi qua SMS Gateway tới số điện thoại đăng ký và thực hiện xác thực tính hợp lệ của mã do người dùng nhập vào.
* **Priority**: High
* **Actor**: Khách hàng vãng lai, SMS Gateway
* **Pre-condition**: Khách hàng hoàn thành thành công bước đăng ký thông tin liên hệ (FR-01.1).
* **Main Flow**:
  1. Hệ thống Backend sinh mã xác thực OTP ngẫu nhiên gồm 6 chữ số.
  2. Hệ thống gọi dịch vụ của SMS Gateway để gửi tin nhắn SMS chứa mã OTP tới số điện thoại khách hàng đăng ký.
  3. Ứng dụng di động chuyển sang màn hình nhập OTP, hiển thị bộ đếm ngược 120 giây.
  4. Khách hàng nhận được tin nhắn SMS, đọc và nhập mã OTP vào các ô nhập liệu tương ứng trên giao diện.
  5. Hệ thống so khớp mã OTP do người dùng nhập với mã đã sinh trên Backend.
  6. OTP trùng khớp và còn hiệu lực, hệ thống hiển thị thông báo xác thực thành công và tự động chuyển tiếp sang Module 2.
* **Alternative Flow**:
  * *Hành vi 1 (OTP hết hạn)*: Bộ đếm ngược trở về 0 giây mà khách hàng chưa nhập xong mã. Hệ thống hiển thị thông báo dưới dạng nhãn cảnh báo: *"Mã OTP đã hết hạn. Vui lòng bấm Gửi lại để nhận mã xác thực mới"*. Ứng dụng hiển thị nút "Gửi lại OTP" (nút này chỉ nhấn được sau 60 giây kể từ khi màn hình hiển thị).
  * *Hành vi 2 (OTP nhập sai)*: Khách hàng nhập sai mã OTP. Hệ thống hiển thị cảnh báo: *"Mã xác thực không chính xác. Bạn còn X lần thử"* (trong đó X giảm dần từ 3 về 0).
  * *Hành vi 3 (Khóa phiên)*: Khách hàng nhập sai OTP quá 3 lần liên tiếp. Hệ thống hiển thị thông báo khóa: *"Bạn đã nhập sai OTP quá số lần quy định. Số điện thoại đăng ký bị tạm khóa trong vòng 15 phút. Vui lòng thử lại sau"*. Trạng thái đăng ký chuyển về Hủy.
* **Post-condition**: Khách hàng xác thực thành công quyền sở hữu số điện thoại, hệ thống khởi tạo Session ID duy nhất cho phiên eKYC hiện tại.
* **Acceptance Criteria**:
  * Thời gian nhận tin nhắn OTP không được vượt quá 10 giây kể từ khi chuyển màn hình.
  * Mã OTP chỉ được chấp nhận nếu nhập đúng cả 6 chữ số và trong thời gian đếm ngược.

---

### MODULE 2: UPLOAD CCCD VÀ QUÉT NFC (CCCD UPLOAD & NFC PROCESSING)

#### Mục tiêu:
Thu thập hình ảnh vật lý của thẻ Căn cước công dân gắn chip (mặt trước và mặt sau) nhằm trích xuất thông tin qua công nghệ OCR, đồng thời giao tiếp trực tiếp qua sóng NFC với chip bảo mật của thẻ để đọc thông tin gốc có chữ ký số của Bộ Công An, đảm bảo tính toàn vẹn và chống giấy tờ giả mạo.

#### Luồng xử lý tổng quan:
Mở camera -> Hướng dẫn chụp mặt trước -> Chụp mặt trước -> Hướng dẫn chụp mặt sau -> Chụp mặt sau -> Gọi OCR API để trích xuất thông tin và xác thực chất lượng ảnh -> Hướng dẫn áp thẻ NFC -> Thực hiện quét kết nối NFC -> Đọc và giải mã dữ liệu mã hóa trong chip -> Đối chiếu dữ liệu OCR với dữ liệu NFC -> Khách hàng xác nhận thông tin.

#### Dữ liệu đầu vào (Input):
* Hình ảnh mặt trước CCCD gắn chip (Độ phân giải JPEG/PNG tối thiểu 1080p).
* Hình ảnh mặt sau CCCD gắn chip (Độ phân giải JPEG/PNG tối thiểu 1080p).
* Luồng tín hiệu NFC truyền từ chip CCCD qua ăng-ten của thiết bị di động (giải mã thông tin cá nhân và ảnh gốc độ phân giải cao).

#### Dữ liệu đầu ra (Output):
* Bộ dữ liệu ký tự văn bản trích xuất được từ OCR (Họ tên, Số CCCD, Ngày sinh, Quê quán, Thường trú...).
* Bộ dữ liệu ký tự văn bản gốc đọc từ chip NFC.
* File ảnh chân dung gốc trích xuất trực tiếp từ chip (Ảnh của Bộ Công An).
* Trạng thái kiểm tra chữ ký số ICAO (Valid/Invalid).

#### Quy tắc nghiệp vụ (Business Rules):
* Giấy tờ tùy thân hợp lệ bắt buộc phải là thẻ Căn cước công dân gắn chip của nước Cộng hòa Xã hội Chủ nghĩa Việt Nam và còn hạn sử dụng tại thời điểm thực hiện đăng ký eKYC (BR-02).
* Không chấp nhận Chứng minh nhân dân 9 số, 12 số cũ hoặc thẻ Căn cước công dân cũ không có chip.
* Thông tin trích xuất từ dữ liệu chip điện tử (thông qua NFC) được coi là dữ liệu gốc có giá trị pháp lý cao nhất và không được phép sửa đổi bởi khách hàng. Khách hàng chỉ được phép chỉnh sửa các trường thông tin không có trên thẻ chip hoặc mang tính chất biến động như: địa chỉ liên lạc, nghề nghiệp, chi nhánh quản lý (BR-05).

#### Ràng buộc kiểm tra dữ liệu (Validation Rules):
* Kiểm tra chất lượng hình ảnh giấy tờ (FR-02.2):
  * Độ sáng (brightness): Phải nằm trong khoảng [30-220] trên thang độ xám 256 mức.
  * Độ sắc nét (blur/sharpness): Giá trị sai số Variance of Laplacian của ảnh phải > 100 để đảm bảo chữ không bị nhòe.
  * Lóa sáng (glare): Tổng diện tích vùng lóa sáng trắng trên thẻ không được vượt quá 2% diện tích bề mặt thẻ.
  * Toàn vẹn thẻ: 4 góc của thẻ CCCD bắt buộc phải nằm hoàn toàn trong khung camera chụp ảnh, không bị cắt góc.
* Kiểm tra hạn dùng: Ngày hết hạn trên thẻ CCCD (trích xuất từ OCR/NFC) phải lớn hơn Ngày hiện tại của hệ thống.
* So khớp dữ liệu chéo: Thông tin Số CCCD, Họ tên, Ngày sinh đọc được từ OCR mặt trước phải khớp hoàn toàn (100% không tính dấu cách và chữ hoa/thường) với dữ liệu tương ứng đọc ra từ chip điện tử qua NFC.

#### Xử lý ngoại lệ (Exception Handling):
* Ảnh chụp lỗi chất lượng: Hệ thống hiển thị thông báo lỗi cụ thể như *"Ảnh chụp bị mờ nét, vui lòng giữ chắc tay và chụp lại"* hoặc *"Ảnh chụp bị lóa sáng bởi đèn, vui lòng chụp ở khu vực có ánh sáng tự nhiên"* và yêu cầu khách hàng chụp lại mặt thẻ bị lỗi.
* Thiết bị di động không hỗ trợ NFC: Hệ thống hiển thị màn hình cảnh báo thiết bị không tương thích và tự động chuyển hướng khách hàng sang luồng xử lý eKYC thông thường (cần duyệt thủ công bởi Checker - BR-06) hoặc hướng dẫn khách hàng ra quầy giao dịch.
* Kết nối NFC bị gián đoạn trong quá trình đọc: Hiển thị thông báo *"Kết nối NFC bị mất tín hiệu. Vui lòng áp sát thẻ vào mặt sau điện thoại, giữ nguyên vị trí trong vòng 5 giây và nhấn Thử lại"*.
* Thẻ giả mạo chữ ký số: Nếu hệ thống Backend kiểm tra chữ ký số ICAO của dữ liệu NFC trả về kết quả Không hợp lệ (Invalid), hệ thống chặn luồng đăng ký ngay lập tức, chuyển trạng thái hồ sơ về "Từ chối" và ghi log gửi báo cáo cảnh báo bảo mật về hệ thống giám sát Gian lận (Fraud Detection System).

#### Tiêu chí nghiệm thu (Acceptance Criteria):
* OCR phải trích xuất chính xác tiếng Việt có dấu.
* Thời gian xử lý đọc NFC và giải mã dữ liệu không được quá 5 giây dưới điều kiện mạng ổn định.

---

#### Đặc tả chức năng chi tiết Module 2:

##### Requirement ID: FR-02.1
* **Requirement Name**: Chụp ảnh thẻ Căn cước công dân gắn chip
* **Description**: Hệ thống cung cấp giao diện camera hướng dẫn người dùng tự thực hiện việc chụp ảnh mặt trước và mặt sau của thẻ CCCD gắn chip, tự động phát hiện vị trí thẻ trong khung hình.
* **Priority**: High
* **Actor**: Khách hàng vãng lai
* **Pre-condition**: Khách hàng đã xác thực OTP thành công (FR-01.2).
* **Main Flow**:
  1. Ứng dụng hiển thị màn hình hướng dẫn chụp ảnh mặt trước CCCD.
  2. Hệ thống kích hoạt camera sau của thiết bị di động, hiển thị một khung chữ nhật giả định trên màn hình.
  3. Khách hàng đặt mặt trước của thẻ CCCD khớp vào khung hình chữ nhật.
  4. Hệ thống tự động phân tích khung hình, khi phát hiện thẻ CCCD đã căn chỉnh chuẩn xác và ảnh đạt độ sắc nét cần thiết, hệ thống tự động thực hiện thao tác chụp (Auto-capture).
  5. Ứng dụng chuyển sang màn hình hướng dẫn chụp mặt sau CCCD.
  6. Khách hàng lật mặt sau thẻ CCCD và đặt khớp vào khung hình chữ nhật.
  7. Hệ thống tự động chụp mặt sau và lưu trữ tạm thời hai tệp tin ảnh.
* **Alternative Flow**:
  * *Hành vi 1 (Chụp thủ công)*: Hệ thống không thể tự động chụp sau 10 giây do ánh sáng yếu hoặc camera lấy nét chậm. Ứng dụng kích hoạt nút bấm chụp thủ công để khách hàng tự nhấn nút chụp.
  * *Hành vi 2 (Cảnh báo lỗi chụp)*: Khách hàng đặt thẻ nằm nghiêng quá góc 15 độ so với mặt phẳng camera hoặc đặt thẻ quá xa/quá gần. Ứng dụng hiển thị thông báo trực tiếp trên giao diện camera: *"Vui lòng đưa camera lại gần hơn"* hoặc *"Vui lòng giữ điện thoại vuông góc với thẻ"*.
* **Post-condition**: Hệ thống thu thập thành công 2 file ảnh CCCD và chuẩn bị gửi lên OCR API.
* **Acceptance Criteria**:
  * Giao diện camera phải hiển thị rõ các chỉ dẫn bằng tiếng Việt: *"Đặt mặt trước thẻ vào khung hình"* và *"Đặt mặt sau thẻ vào khung hình"*.
  * Ảnh chụp thu được phải định dạng JPEG hoặc PNG, dung lượng tối thiểu 500KB và tối đa 4MB để đảm bảo chất lượng truyền tải.

##### Requirement ID: FR-02.2
* **Requirement Name**: Kiểm tra chất lượng ảnh và Trích xuất thông tin tự động qua OCR
* **Description**: Hệ thống tự động gửi ảnh chụp CCCD lên máy chủ OCR API để đánh giá chất lượng ảnh chụp và trích xuất toàn bộ các trường thông tin dạng văn bản hiển thị trên thẻ.
* **Priority**: High
* **Actor**: Hệ thống OCR Engine, Khách hàng vãng lai
* **Pre-condition**: Khách hàng đã hoàn thành chụp ảnh CCCD 2 mặt (FR-02.1).
* **Main Flow**:
  1. Ứng dụng di động gửi 2 file ảnh chụp CCCD lên Backend eKYC qua kết nối HTTPS mã hóa.
  2. Backend eKYC chuyển tiếp ảnh sang dịch vụ OCR API để phân tích chất lượng ảnh.
  3. Dịch vụ OCR API xác nhận chất lượng ảnh đạt chuẩn (độ sáng, độ nét, không lóa, không bị cắt góc).
  4. Dịch vụ OCR API thực hiện nhận dạng ký tự quang học và trích xuất dữ liệu: *Họ tên, Số CCCD, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Ngày hết hạn*.
  5. Dịch vụ trả dữ liệu dạng JSON về Backend eKYC.
  6. Backend eKYC phản hồi dữ liệu về ứng dụng di động để hiển thị lên màn hình thông tin cho khách hàng kiểm tra.
* **Alternative Flow**:
  * *Hành vi 1 (Ảnh không đạt chất lượng)*: OCR API phát hiện ảnh chụp bị mờ nhòe (Variance of Laplacian < 100). Hệ thống trả mã lỗi về Client. Ứng dụng hiển thị thông báo: *"Ảnh chụp bị mờ, vui lòng thực hiện chụp lại"* và hiển thị nút "Chụp lại mặt trước" (hoặc mặt sau tương ứng).
  * *Hành vi 2 (Ảnh bị lóa sáng)*: OCR API phát hiện vùng phản sáng che mất thông tin trên thẻ. Hệ thống báo lỗi lóa sáng. Ứng dụng hiển thị thông báo: *"Ảnh bị lóa sáng do ánh đèn. Vui lòng chụp ở nơi không có ánh đèn rọi trực tiếp"* và hướng dẫn chụp lại.
* **Post-condition**: Thông tin cá nhân trích xuất từ OCR được hiển thị trên giao diện của khách hàng.
* **Acceptance Criteria**:
  * Tỷ lệ nhận dạng ký tự đúng của hệ thống OCR phải đạt tối thiểu 98.5% đối với các thẻ CCCD không bị trầy xước vật lý.
  * Thời gian xử lý OCR của API kể từ khi nhận được ảnh chụp đến khi trả kết quả về thiết bị di động không vượt quá 1.5 giây.

##### Requirement ID: FR-02.3
* **Requirement Name**: Đọc dữ liệu thẻ chip CCCD qua kết nối NFC
* **Description**: Hệ thống hướng dẫn khách hàng bật kết nối NFC, áp sát thẻ CCCD vào điện thoại và thực hiện việc đọc dữ liệu bảo mật lưu trong chip của thẻ.
* **Priority**: High
* **Actor**: Khách hàng vãng lai, NFC Engine
* **Pre-condition**: Thiết bị di động của khách hàng có hỗ trợ NFC và thông tin OCR đã được trích xuất thành công (FR-02.2).
* **Main Flow**:
  1. Ứng dụng hiển thị màn hình hướng dẫn quét NFC. Giao diện hiển thị hình ảnh động minh họa vị trí đặt thẻ CCCD tiếp xúc với đầu đọc NFC ở mặt lưng điện thoại.
  2. Khách hàng áp sát thẻ CCCD gắn chip vào mặt sau của điện thoại.
  3. Ứng dụng di động tự động phát hiện kết nối NFC và khởi tạo phiên giao tiếp truyền dữ liệu (NFC Session).
  4. Hệ thống đọc các thông tin bảo mật chứa trong chip bằng cách gửi các mã khóa xác thực bảo mật tương ứng.
  5. Ứng dụng hiển thị thanh tiến trình (%) và thông báo *"Đang đọc dữ liệu chip bảo mật..."*.
  6. Quá trình đọc hoàn tất 100%. Ứng dụng nhận được bộ thông tin cá nhân gốc và tệp tin ảnh chân dung chất lượng cao lưu trong chip (ảnh kỹ thuật số do Bộ Công An ký số).
  7. Ứng dụng gửi dữ liệu NFC vừa đọc (đã mã hóa) lên Backend eKYC để lưu trữ và chuẩn bị đối chiếu.
* **Alternative Flow**:
  * *Hành vi 1 (Không có NFC)*: Ứng dụng phát hiện thiết bị di động không hỗ trợ tính năng NFC hoặc tính năng NFC đang tắt. Hệ thống hiển thị Pop-up thông báo: *"Thiết bị của bạn không hỗ trợ tính năng đọc NFC hoặc NFC đang bị tắt. Hệ thống sẽ chuyển bạn sang luồng xác thực thông thường (Cần phê duyệt thủ công)"*. Khách hàng bấm nút "Đồng ý" để tiếp tục luồng eKYC thường (không quét NFC).
  * *Hành vi 2 (Mất kết nối giữa chừng)*: Trong khi thanh tiến trình đang chạy (ví dụ: đến 45%), khách hàng di chuyển thẻ làm mất kết nối. Ứng dụng hiển thị Pop-up báo lỗi: *"Mất kết nối với thẻ CCCD. Vui lòng áp sát thẻ, giữ nguyên vị trí và bấm Thử lại"*.
* **Post-condition**: Dữ liệu gốc trong chip CCCD được trích xuất thành công và gửi lên Backend để phục vụ bước xác thực.
* **Acceptance Criteria**:
  * Thời gian đọc dữ liệu NFC hoàn tất trong vòng tối đa 5 giây khi kết nối không bị ngắt quãng.
  * Ảnh chân dung trích xuất từ chip phải có độ phân giải gốc tối thiểu 600x800 pixels, định dạng file chuẩn PNG/JPEG.

##### Requirement ID: FR-02.4
* **Requirement Name**: Xác thực chữ ký số dữ liệu NFC
* **Description**: Hệ thống Backend eKYC gửi thông tin chữ ký số đọc được từ chip CCCD qua API kết nối với Cơ sở dữ liệu Quốc gia về Dân cư để xác thực tính toàn vẹn và nguồn gốc hợp pháp của thẻ chip.
* **Priority**: High
* **Actor**: Hệ thống Xác thực Bộ Công An / Đối tác xác thực tích hợp, Backend eKYC
* **Pre-condition**: Dữ liệu NFC đã được đọc và gửi lên Backend eKYC thành công (FR-02.3).
* **Main Flow**:
  1. Backend eKYC trích xuất chữ ký số của dữ liệu NFC (ICAO SOD Signature).
  2. Backend gửi chữ ký số này kèm các tham số xác thực đến API của Cơ sở dữ liệu Quốc gia về Dân cư (hoặc qua đối tác trung gian được Bộ Công An cấp phép).
  3. Hệ thống xác thực kiểm tra chữ ký số dựa trên chứng thư số quốc gia (ICAO Certificate).
  4. Trả về kết quả xác thực: **Hợp lệ (Valid / Passed)**.
  5. Backend ghi nhận trạng thái xác thực NFC thành công của hồ sơ eKYC.
* **Alternative Flow**:
  * *Hành vi 1 (Chữ ký số không hợp lệ - Thẻ giả mạo)*: Hệ thống xác thực trả về kết quả **Không hợp lệ (Invalid / Altered)** do dữ liệu trong chip đã bị chỉnh sửa hoặc sử dụng chứng thư giả mạo. Backend lập tức đánh dấu hồ sơ là "Từ chối tự động (Fraud Detected)", hủy phiên đăng ký hiện tại trên ứng dụng di động, đồng thời ghi nhận mã log bảo mật đặc biệt gửi cảnh báo tới quản trị viên.
* **Post-condition**: Thẻ CCCD gắn chip được xác nhận là thẻ thật do Bộ Công An cấp và dữ liệu chưa bị can thiệp chỉnh sửa.
* **Acceptance Criteria**:
  * Quy trình xác thực chữ ký số bắt buộc phải được thực hiện hoàn toàn ở phía Backend nhằm ngăn chặn hành vi giả mạo kết quả ở thiết bị Client.

##### Requirement ID: FR-02.5
* **Requirement Name**: Xác nhận thông tin trích xuất
* **Description**: Hệ thống hiển thị các thông tin trích xuất được từ giấy tờ CCCD lên màn hình để khách hàng kiểm tra lại, bổ sung các thông tin liên hệ và chi nhánh trước khi tiếp tục.
* **Priority**: High
* **Actor**: Khách hàng vãng lai
* **Pre-condition**: OCR và NFC thành công, dữ liệu được ghi nhận hợp lệ.
* **Main Flow**:
  1. Ứng dụng hiển thị màn hình "Kiểm tra thông tin cá nhân".
  2. Giao diện hiển thị các thông tin bị khóa (chỉ đọc - Read only) lấy từ dữ liệu gốc NFC: *Họ và tên, Số CCCD, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú*. Khách hàng không thể sửa đổi các trường này.
  3. Giao diện hiển thị các trường cho phép nhập/sửa đổi: *Địa chỉ liên lạc/Địa chỉ nhận thẻ, Nghề nghiệp, Email*.
  4. Khách hàng kiểm tra thông tin, điền thêm các trường thông tin còn thiếu.
  5. Khách hàng lựa chọn Chi nhánh quản lý tài khoản mong muốn từ danh sách dropdown.
  6. Khách hàng nhấn "Xác nhận thông tin" để hoàn tất Module 2.
* **Alternative Flow**:
  * *Hành vi 1 (Thông tin trống)*: Khách hàng nhấn "Xác nhận" nhưng bỏ trống trường địa chỉ liên lạc hoặc email. Ứng dụng hiển thị thông báo lỗi ngay tại trường đó: *"Thông tin này là bắt buộc, vui lòng không bỏ trống"*.
* **Post-condition**: Thông tin cá nhân chính xác của khách hàng được cập nhật và lưu trữ vào hồ sơ đăng ký.
* **Acceptance Criteria**:
  * Các trường thông tin cố định trích xuất từ NFC phải được hiển thị rõ ràng dưới dạng nhãn hoặc input bị disable (màu xám nhạt), không cho phép con trỏ chuột/con trỏ nhập liệu tác động.

---

### MODULE 3: ĐỊNH DANH SINH TRẮC HỌC KHUÔN MẶT (BIOMETRIC VERIFICATION)

#### Mục tiêu:
Xác thực khuôn mặt của người đang thực hiện đăng ký mở tài khoản là thực thể sống thật sự (chống gian lận hình ảnh/video giả mạo) và so sánh mức độ tương đồng giữa ảnh selfie trực tiếp đó với ảnh chân dung gốc trích xuất từ chip bảo mật CCCD để đưa ra kết luận định danh chính xác.

#### Luồng xử lý tổng quan:
Mở camera trước -> Hướng dẫn Liveness Check -> Khách hàng thực hiện các cử động khuôn mặt -> Hệ thống Liveness xác nhận Đạt (Passed) -> Chụp ảnh chân dung selfie -> Gọi Face Matching API so khớp ảnh Selfie với ảnh đọc từ chip CCCD qua NFC -> Tính toán điểm phần trăm tương đồng -> Đưa ra quyết định Pass/Fail hoặc Chờ duyệt thủ công dựa trên ngưỡng điểm.

#### Dữ liệu đầu vào (Input):
* Tín hiệu luồng video trực tiếp từ camera trước của thiết bị di động (quay khuôn mặt khách hàng thời gian thực).
* Ảnh chân dung Selfie được tự động chụp trong luồng kiểm tra.
* Ảnh chân dung kỹ thuật số gốc trích xuất từ chip CCCD qua NFC (được truyền nội bộ từ Backend).

#### Dữ liệu đầu ra (Output):
* Kết quả xác thực Liveness (Passed/Failed - Thực thể sống hay giả mạo).
* Điểm phần trăm tương đồng khuôn mặt - Face Match Confidence Score (Kiểu số thực, khoảng từ 0.00% đến 100.00%).
* Trạng thái phân luồng của phân hệ Sinh trắc học (Auto-Pass / Manual-Review / Auto-Reject).

#### Quy tắc nghiệp vụ (Business Rules):
* Thiết lập ngưỡng điểm phân luồng tự động (BR-05, BR-06, BR-07):
  * **Ngưỡng phê duyệt tự động (STP Threshold)**: Điểm so khớp khuôn mặt **>= 85.00%** và Liveness Check phải đạt trạng thái **Passed**.
  * **Ngưỡng chờ duyệt thủ công (Manual Review Threshold)**: Điểm so khớp khuôn mặt nằm trong khoảng **từ 70.00% đến dưới 85.00%** và Liveness Check đạt trạng thái **Passed**. Hoặc các trường hợp cảnh báo hệ thống khác.
  * **Ngưỡng từ chối tự động (Auto-Reject Threshold)**: Điểm so khớp khuôn mặt **< 70.00%** hoặc Liveness Check nhận kết quả **Failed** (Phát hiện giả mạo).
* Không sử dụng hoặc lưu trữ bản đồ điểm khuôn mặt thô (raw biometric data) trong cơ sở dữ liệu sau khi thực hiện xong tính toán so khớp để bảo vệ quyền riêng tư của khách hàng theo Nghị định 13/2023/NĐ-CP (NFR-3.2). Chỉ lưu trữ kết quả điểm số và hai tệp tin ảnh chân dung đã mã hóa để đối chiếu lịch sử phê duyệt.

#### Ràng buộc kiểm tra dữ liệu (Validation Rules):
* Kiểm tra khoảng cách khuôn mặt: Khuôn mặt khách hàng phải nằm trọn vẹn trong vòng tròn định vị hiển thị trên màn hình ứng dụng (khoảng cách tối ưu từ camera đến khuôn mặt là 30-40cm).
* Kiểm tra độ sáng môi trường xung quanh: Cảnh báo người dùng nếu môi trường quá tối (ánh sáng < 20 lux) hoặc quá chói sáng để chụp lại.
* Yêu cầu thực hiện hành động kiểm tra liveness: Khách hàng phải hoàn thành tối thiểu 2 hành động ngẫu nhiên do hệ thống yêu cầu trong thời gian thực (ví dụ: Chớp mắt liên tục 3 lần, Quay đầu sang bên phải, Mỉm cười) trong vòng tối đa 30 giây.

#### Xử lý ngoại lệ (Exception Handling):
* Phát hiện giả mạo khuôn mặt (Liveness Failed): Hệ thống ngay lập tức kết thúc phiên đăng ký, hiển thị thông báo lỗi bảo mật chung: *"Đăng ký không thành công. Hệ thống phát hiện dữ liệu hình ảnh không hợp lệ. Vui lòng thử lại tại khu vực đủ ánh sáng hoặc liên hệ hotline để được hướng dẫn"* (BR-07).
* Điểm so khớp quá thấp (Face Match < 70%): Hệ thống tự động từ chối hồ sơ, gửi tin nhắn SMS thông báo mở tài khoản thất bại do khuôn mặt không khớp với giấy tờ tùy thân.
* Điểm so khớp nằm trong vùng nghi vấn (70% - 85%): Hệ thống không chặn luồng đăng ký của khách hàng trên App. Hồ sơ tiếp tục chạy đến bước cuối cùng và được Backend lưu trữ dưới trạng thái *"Chờ phê duyệt thủ công (Pending Approval)"*. Ứng dụng di động hiển thị thông báo thân thiện: *"Hồ sơ mở tài khoản của bạn đang được hệ thống xem xét. Kết quả sẽ được gửi đến bạn trong vòng 15 phút"*.
* Lỗi timeout kiểm tra cử động: Khách hàng không thực hiện các hành động quay đầu/chớp mắt đúng hạn trong 30 giây. Hệ thống dừng camera và hiển thị nút *"Thực hiện lại"* để khách hàng thử lại luồng quay khuôn mặt.

#### Tiêu chí nghiệm thu (Acceptance Criteria):
* Hệ thống Face Matching API phải có tỷ lệ chấp nhận sai (FAR - False Acceptance Rate) dưới 0.001% và tỷ lệ từ chối sai (FRR - False Rejection Rate) dưới 1.0% (NFR-2.2).
* Thời gian xử lý kiểm tra sinh trắc học và so khớp trên server không vượt quá 2.0 giây cho một giao dịch.

---

#### Đặc tả chức năng chi tiết Module 3:

##### Requirement ID: FR-03.1
* **Requirement Name**: Kiểm tra thực thể sống (Liveness Detection)
* **Description**: Hệ thống kích hoạt camera trước, hướng dẫn khách hàng đưa khuôn mặt vào khung định dạng và thực hiện các tương tác ngẫu nhiên để xác định khách hàng là thực thể sống thật sự.
* **Priority**: High
* **Actor**: Khách hàng vãng lai, Liveness Engine
* **Pre-condition**: Khách hàng đã xác nhận thông tin cá nhân ở Module 2 (FR-02.5).
* **Main Flow**:
  1. Ứng dụng hiển thị màn hình hướng dẫn định danh khuôn mặt.
  2. Hệ thống kích hoạt camera trước của thiết bị di động, hiển thị vòng tròn định vị màu xanh lá cây trên màn hình.
  3. Khách hàng đưa khuôn mặt vào trong vòng tròn định vị.
  4. Hệ thống phát sinh ngẫu nhiên yêu cầu hành động đầu tiên (Ví dụ: *"Vui lòng chớp mắt"*).
  5. Khách hàng thực hiện hành động. Liveness Engine nhận diện cử động chớp mắt thành công.
  6. Hệ thống phát sinh ngẫu nhiên yêu cầu hành động thứ hai (Ví dụ: *"Vui lòng quay đầu sang bên trái"*).
  7. Khách hàng quay đầu sang trái. Liveness Engine nhận diện góc nghiêng đầu thành công.
  8. Hệ thống xác nhận Liveness đạt trạng thái **Passed**, tự động chụp một bức ảnh chân dung rõ nét (Selfie Photo) của khách hàng tại thời điểm đó và chuyển sang bước tiếp theo.
* **Alternative Flow**:
  * *Hành vi 1 (Phát hiện giả mạo)*: Liveness Engine phát hiện khách hàng đang sử dụng ảnh in trên giấy, màn hình máy tính bảng chiếu video quay sẵn, hoặc mặt nạ silicon. Hệ thống trả về kết quả **Failed (Spoof detected)**. Ứng dụng đóng camera, hiển thị thông báo từ chối dịch vụ và Backend lưu log cảnh báo hành vi gian lận (Fraud Attempt).
  * *Hành vi 2 (Quá thời gian thực hiện)*: Khách hàng không thực hiện hành động chớp mắt hoặc quay đầu trong vòng 15 giây cho mỗi yêu cầu. Ứng dụng hiển thị Pop-up thông báo: *"Thời gian thực hiện đã hết. Vui lòng thực hiện lại trong môi trường ánh sáng tốt hơn và giữ điện thoại ổn định"*. Khách hàng bấm nút "Thử lại" để bắt đầu lại luồng Liveness.
* **Post-condition**: Hệ thống thu thập được ảnh Selfie của khách hàng thực tế tại thời điểm đăng ký và xác nhận Liveness hợp lệ.
* **Acceptance Criteria**:
  * Các yêu cầu hành động phải được sinh ngẫu nhiên từ bộ quy tắc (chớp mắt, quay đầu trái/phải, mỉm cười) để tránh trường hợp khách hàng quay video sẵn.
  * Tín hiệu video truyền tải từ thiết bị di động lên server kiểm tra liveness phải được mã hóa đầu cuối (End-to-End Encryption).

##### Requirement ID: FR-03.2
* **Requirement Name**: So khớp khuôn mặt (Face Matching)
* **Description**: Hệ thống tự động so khớp ảnh Selfie vừa chụp từ luồng Liveness với ảnh chân dung gốc trích xuất từ chip CCCD qua kết nối NFC để tính toán điểm số tương đồng sinh trắc học.
* **Priority**: High
* **Actor**: Face Matching Engine, Backend eKYC
* **Pre-condition**: Liveness Check đạt Passed (FR-03.1) và ảnh chân dung gốc từ chip CCCD đã sẵn có.
* **Main Flow**:
  1. Backend eKYC gửi tệp tin ảnh Selfie trực tiếp và tệp tin ảnh gốc trích xuất từ chip CCCD lên dịch vụ Face Matching API.
  2. Face Matching API phân tích các đặc trưng sinh trắc học của khuôn mặt trên hai bức ảnh.
  3. API thực hiện so khớp và tính toán điểm số tương đồng (Confidence Score).
  4. Dịch vụ trả dữ liệu điểm số tương đồng dạng phần trăm (%) về Backend eKYC.
  5. Backend đối chiếu điểm số với các ngưỡng cấu hình hệ thống: Điểm so khớp đạt 88.50% (lớn hơn ngưỡng STP 85.00%).
  6. Backend ghi nhận trạng thái So khớp sinh trắc học của hồ sơ eKYC là **Passed (STP)**.
* **Alternative Flow**:
  * *Hành vi 1 (Điểm so khớp thấp - Từ chối)*: Điểm số trả về đạt 62.00% (nhỏ hơn ngưỡng từ chối 70.00%). Backend cập nhật hồ sơ trạng thái **Rejected**, ghi nhận lý do từ chối: *"Sinh trắc học không khớp với giấy tờ tùy thân"*. Ứng dụng di động nhận phản hồi từ Backend, hiển thị thông báo: *"Đăng ký không thành công. Khuôn mặt của bạn không trùng khớp với thông tin trên thẻ CCCD. Vui lòng thử lại hoặc đến quầy giao dịch gần nhất"*.
  * *Hành vi 2 (Điểm so khớp nghi vấn - Duyệt thủ công)*: Điểm số trả về đạt 76.50% (nằm trong khoảng 70.00% đến 85.00%). Backend cập nhật trạng thái hồ sơ sinh trắc học là **Passed (Manual)** và đánh dấu hồ sơ cần chuyển luồng phê duyệt thủ công Backoffice.
* **Post-condition**: Điểm số so khớp sinh trắc học được tính toán thành công và ghi nhận vào hồ sơ eKYC của khách hàng trên Database.
* **Acceptance Criteria**:
  * Thời gian chạy thuật toán so khớp giữa hai hình ảnh trên máy chủ Face Matching không được quá 1.0 giây.
  * Thuật toán so khớp phải hoạt động chính xác cả trong trường hợp khách hàng thay đổi kiểu tóc, đeo kính cận mỏng (không gọng dày) hoặc thay đổi góc chụp nhẹ.

---

### MODULE 4: KÍCH HOẠT TÀI KHOẢN VÀ PHÊ DUYỆT THỦ CÔNG (ACCOUNT ACTIVATION & BACKOFFICE APPROVAL)

#### Mục tiêu:
Thực hiện các bước thẩm định bảo mật ngầm (tra cứu thông tin, AML, Blacklist, CIC), tự động khởi tạo thông tin CIF và Tài khoản thanh toán trên Core Banking đối với luồng tự động (STP) hoặc định tuyến hồ sơ vào hàng đợi xử lý thủ công của Kiểm soát viên eKYC (Checker). Cuối cùng, thực hiện kích hoạt dịch vụ Ngân hàng số và gửi thông tin tài khoản qua SMS/Email cho khách hàng.

#### Luồng xử lý tổng quan:
* **Đối với luồng STP (Happy Path)**: Thẩm định thông tin trùng lặp & AML -> Đạt -> Gọi API Core Banking tạo CIF & Tài khoản -> Thành công -> Kích hoạt tài khoản -> Gửi SMS/Email thông báo tên đăng nhập và mật khẩu tạm thời -> Hiển thị màn hình thành công trên App.
* **Đối với luồng Duyệt thủ công (Maker-Checker)**: Hồ sơ nghi vấn chuyển vào Hàng đợi -> Kiểm soát viên xem chi tiết hồ sơ eKYC -> Quyết định Phê duyệt (Approve) hoặc Từ chối (Reject) -> Nếu Phê duyệt: Gọi Core Banking mở tài khoản -> Gửi SMS/Email thông báo -> Nếu Từ chối: Gửi SMS thông báo lý do từ chối.

#### Dữ liệu đầu vào (Input):
* Toàn bộ hồ sơ eKYC đã lưu trên Database (Thông tin cá nhân, ảnh CCCD 2 mặt, ảnh Selfie, ảnh chip, điểm Face Match, trạng thái Liveness).
* Thao tác chọn phê duyệt (Approve/Reject) và lý do từ chối của Kiểm soát viên.
* Thiết lập cấu hình tham số hệ thống của Quản trị viên (Admin).

#### Dữ liệu đầu ra (Output):
* Mã CIF (Customer Information File) mới được khởi tạo trên Core Banking.
* Số tài khoản thanh toán VND mới.
* Tên đăng nhập và mật khẩu tạm thời được gửi qua SMS/Email Gateway.
* Log audit ghi nhận lịch sử phê duyệt của Kiểm soát viên.

#### Quy tắc nghiệp vụ (Business Rules):
* Hồ sơ mở tài khoản eKYC chỉ được chuyển sang Core Banking để kích hoạt khi tất cả các kiểm tra bảo mật ngầm (AML/Blacklist/Trùng thông tin) đều có kết quả HỢP LỆ (Clear) (BR-03, BR-05).
* Quy tắc kiểm tra AML & Blacklist (BR-05, BR-06):
  * **Trùng khớp hoàn toàn (Exact Match)**: Thông tin Họ tên và Số CCCD trùng khớp với cá nhân trong danh sách đen rửa tiền/khủng bố hoặc nợ xấu CIC nhóm 5 -> Tự động Từ chối hồ sơ lập tức.
  * **Trùng khớp một phần (Fuzzy Match)**: Tên khách hàng không dấu trùng khớp với đối tượng trong danh sách cấm ở tỷ lệ tương đồng > 70% -> Chuyển trạng thái hồ sơ sang Chờ duyệt thủ công để Checker thẩm định lại.
* Log Audit bắt buộc ghi lại đầy đủ các thông tin: Mã tài khoản Kiểm soát viên xử lý hồ sơ, thời gian truy cập, thời gian đưa ra quyết định, lý do phê duyệt/từ chối, địa chỉ IP của thiết bị Backoffice sử dụng (NFR-3.1).

#### Ràng buộc kiểm tra dữ liệu (Validation Rules):
* Kiểm soát viên bắt buộc phải chọn ít nhất 01 lý do từ danh sách lý do từ chối mẫu (ví dụ: *"Ảnh chụp CCCD mờ góc"*, *"Hình ảnh selfie không khớp thực tế"*, *"Giấy tờ có dấu hiệu cạo sửa"*...) hoặc nhập lý do chi tiết vào ô ghi chú văn bản (tối thiểu 10 ký tự, tối đa 500 ký tự) khi thực hiện Từ chối hồ sơ (Reject) (UC-06).
* Thời gian timeout của phiên đăng nhập Backoffice Portal của Kiểm soát viên là 15 phút. Nếu không phát sinh tương tác, hệ thống tự động đăng xuất để bảo mật thông tin.

#### Xử lý ngoại lệ (Exception Handling):
* Lỗi kết nối hệ thống Core Banking (Timeout/Core Banking sập): Backend eKYC không thể kết nối hoặc nhận phản hồi lỗi từ Core Banking.
  * Hệ thống tự động chuyển trạng thái hồ sơ eKYC về *"Chờ xử lý lại (Queue for Retry)"*.
  * Hệ thống gửi cảnh báo kỹ thuật (Alert) tới bộ phận vận hành DevOps.
  * Đối với luồng Backoffice, hiển thị thông báo lỗi cho Checker: *"Lỗi kết nối Core Banking. Hệ thống đã đưa hồ sơ vào hàng đợi chờ xử lý lại tự động. Vui lòng không thực hiện lại thao tác này"*.
* Lỗi gửi tin nhắn SMS/Email thông báo: Tài khoản đã tạo thành công trên Core nhưng SMS/Email gửi thông tin mật khẩu tạm thời bị lỗi do nhà mạng.
  * Hệ thống Backend lưu trạng thái *"Tài khoản đã tạo - SMS Lỗi"*.
  * Cho phép Kiểm soát viên hoặc Quản trị viên kích hoạt nút *"Gửi lại thông báo đăng nhập"* từ Backoffice Portal để gửi lại thông tin tài khoản cho khách hàng.

#### Tiêu chí nghiệm thu (Acceptance Criteria):
* Đối với luồng STP, tổng thời gian từ khi khách hàng bấm xác nhận đến khi nhận thông báo mở tài khoản thành công dưới 5.0 giây (NFR-1.1).
* Mật khẩu tạm thời gửi qua SMS/Email phải được sinh ngẫu nhiên theo chuẩn bảo mật (chữ hoa, chữ thường, số, ký tự đặc biệt, độ dài tối thiểu 8 ký tự) và bắt buộc yêu cầu đổi mật khẩu trong lần đăng nhập ứng dụng Mobile Banking đầu tiên.

---

#### Đặc tả chức năng chi tiết Module 4:

##### Requirement ID: FR-04.1
* **Requirement Name**: Tra cứu thông tin trùng lặp và AML/Blacklist
* **Description**: Hệ thống Backend eKYC tự động chạy các tiến trình truy vấn dữ liệu ngầm để đảm bảo khách hàng chưa có tài khoản tại ngân hàng và không nằm trong các danh sách đen cấm giao dịch.
* **Priority**: High
* **Actor**: Hệ thống AML & Blacklist Screening, Core Banking, Backend eKYC
* **Pre-condition**: Hồ sơ eKYC đã hoàn tất các bước sinh trắc học ở Module 3.
* **Main Flow**:
  1. Backend eKYC gửi số CCCD và Số điện thoại khách hàng sang Core Banking để kiểm tra trùng lặp. Core Banking phản hồi: **Không trùng khớp (No Match / New Customer)**.
  2. Backend eKYC gửi thông tin Họ tên, Ngày sinh, Số CCCD của khách hàng sang hệ thống AML & Blacklist.
  3. Hệ thống AML rà soát danh sách đen rửa tiền, PEP và danh sách cấm vận quốc tế.
  4. Hệ thống AML trả kết quả: **Không trùng khớp (Clear)**.
  5. Backend eKYC ghi nhận trạng thái Thẩm định ngầm thành công và tiếp tục luồng STP.
* **Alternative Flow**:
  * *Hành vi 1 (Trùng khách hàng hiện hữu)*: Core Banking phản hồi phát hiện Số CCCD hoặc Số điện thoại đã liên kết với một CIF đang hoạt động tại ngân hàng. Backend eKYC dừng luồng STP, cập nhật trạng thái hồ sơ là **Rejected (Duplicate Account)**. Ứng dụng hiển thị thông báo lỗi phù hợp cho khách hàng.
  * *Hành vi 2 (Trùng Blacklist hoàn toàn)*: Hệ thống AML phản hồi kết quả trùng khớp 100% thông tin cá nhân khách hàng với đối tượng trong danh sách đen khủng bố. Backend eKYC lập tức cập nhật trạng thái hồ sơ thành **Rejected (AML Blacklisted)**, từ chối mở tài khoản và ghi nhận log bảo mật đặc biệt gửi cảnh báo tới Đội ngũ Phòng chống rửa tiền của Ngân hàng.
  * *Hành vi 3 (Nghi vấn AML một phần)*: Hệ thống AML phản hồi kết quả trùng khớp một phần (Fuzzy Match > 70%) về mặt họ tên không dấu hoặc năm sinh. Backend eKYC cập nhật trạng thái thẩm định là **Warning (AML Pending)** và tự động định tuyến hồ sơ sang hàng đợi duyệt thủ công của Checker.
* **Post-condition**: Khách hàng được xác nhận đủ điều kiện pháp lý để mở tài khoản thanh toán tại ngân hàng.
* **Acceptance Criteria**:
  * Quy trình tra cứu AML/Blacklist phải được thực hiện hoàn tất dưới 1.5 giây cho một giao dịch.

##### Requirement ID: FR-04.2
* **Requirement Name**: Khởi tạo CIF và Tài khoản thanh toán tự động (STP)
* **Description**: Đối với các hồ sơ eKYC thỏa mãn quy tắc duyệt tự động (BR-05), Backend eKYC tự động gọi API sang Core Banking để tạo CIF mới, mở tài khoản thanh toán VND và kích hoạt trạng thái tài khoản hoạt động bình thường.
* **Priority**: High
* **Actor**: Backend eKYC, Core Banking
* **Pre-condition**: Hồ sơ eKYC đạt đủ các điều kiện phê duyệt tự động của quy tắc BR-05 và đã vượt qua bước tra cứu trùng lặp & AML (FR-04.1).
* **Main Flow**:
  1. Backend eKYC đóng gói toàn bộ dữ liệu cá nhân của khách hàng (lấy từ dữ liệu gốc NFC và thông tin bổ sung).
  2. Backend gửi yêu cầu API khởi tạo CIF (Create Customer CIF) sang Core Banking.
  3. Core Banking thực hiện tạo CIF thành công và trả về số CIF duy nhất cho Backend.
  4. Backend tiếp tục gửi yêu cầu API mở tài khoản thanh toán VND (Open Demand Deposit Account) liên kết với số CIF vừa tạo.
  5. Core Banking thực hiện mở tài khoản thành công, trả về Số tài khoản thanh toán mới.
  6. Backend cập nhật trạng thái hồ sơ eKYC thành **Success (STP_Auto)**, lưu thông tin CIF và Số tài khoản vào cơ sở dữ liệu hệ thống.
* **Alternative Flow**:
  * *Hành vi 1 (Lỗi Timeout Core Banking)*: API gọi sang Core Banking không nhận được phản hồi sau 5.0 giây. Backend eKYC ghi nhận trạng thái hồ sơ là **Queue_Pending**, thiết lập tiến trình tự động thử lại (Auto-retry) tối đa 3 lần sau mỗi 5 phút. Nếu vẫn lỗi, chuyển hồ sơ sang hàng đợi xử lý kỹ thuật của quản trị viên và gửi cảnh báo hệ thống.
* **Post-condition**: CIF và Số tài khoản thanh toán được khởi tạo thành công trên Core Banking ở trạng thái sẵn sàng giao dịch.
* **Acceptance Criteria**:
  * Số tài khoản thanh toán được sinh ra phải tuân thủ đúng định luật cấu trúc số tài khoản của ngân hàng (ví dụ: mã chi nhánh + mã sản phẩm + số tăng tự động).

##### Requirement ID: FR-04.3
* **Requirement Name**: Gửi thông tin kích hoạt qua SMS & Email Gateway
* **Description**: Hệ thống tự động kích hoạt dịch vụ Ngân hàng số (Digital Banking), tạo mật khẩu tạm thời và gửi thông báo đăng nhập đến số điện thoại và email của khách hàng.
* **Priority**: High
* **Actor**: Backend eKYC, SMS Gateway, Email Gateway
* **Pre-condition**: CIF và Số tài khoản đã được khởi tạo thành công trên Core Banking (FR-04.2).
* **Main Flow**:
  1. Backend eKYC tự động đăng ký dịch vụ Mobile Banking cho khách hàng liên kết với số điện thoại đăng ký (tên đăng nhập mặc định là Số điện thoại của khách hàng).
  2. Backend sinh mật khẩu tạm thời ngẫu nhiên gồm 8 ký tự (đáp ứng độ phức tạp bảo mật: có chữ hoa, chữ thường, số và ký tự đặc biệt).
  3. Backend gửi yêu cầu dịch vụ SMS Gateway gửi tin nhắn SMS đến số điện thoại khách hàng với nội dung: *"Ngan hang [Name] thong bao: Tai khoan cua Quy khach da duoc kich hoat. So tai khoan: XXXXXXXXXX. Ten dang nhap App: YYYYYYYYYY. Mat khau tam thoi: ZZZZZZZZ. Vui long dang nhap va doi mat khau trong vong 24h"*.
  4. Đồng thời, Backend gửi email chào mừng qua Email Gateway tới email khách hàng, đính kèm thông tin hướng dẫn sử dụng dịch vụ ngân hàng số và các lưu ý bảo mật.
  5. Hệ thống cập nhật trạng thái thông báo thành công cho hồ sơ eKYC.
* **Alternative Flow**:
  * *Hành vi 1 (SMS Gateway báo lỗi gửi tin)*: SMS Gateway trả về mã lỗi không thể gửi tin nhắn (ví dụ do thuê bao bị khóa chiều nhận hoặc lỗi mạng viễn thông). Backend eKYC cập nhật trạng thái gửi thông tin là **SMS_Failed**, lưu trữ mật khẩu tạm thời đã sinh ở dạng mã hóa một chiều trong Database để phục vụ luồng gửi lại thủ công bởi Checker/Admin trên Backoffice Portal.
* **Post-condition**: Khách hàng nhận được thông tin số tài khoản và thông tin đăng nhập dịch vụ Mobile Banking.
* **Acceptance Criteria**:
  * Tin nhắn SMS và Email phải được gửi đi trong vòng 5 giây kể từ khi tài khoản được tạo thành công trên Core Banking.
  * Mật khẩu tạm thời gửi qua SMS phải được mã hóa ngay khi ghi nhận vào log hệ thống để đảm bảo nhân viên ngân hàng không thể đọc được mật khẩu này.

##### Requirement ID: FR-04.4
* **Requirement Name**: Dashboard Hàng đợi Phê duyệt eKYC thủ công
* **Description**: Cung cấp giao diện Backoffice Portal cho Kiểm soát viên eKYC (Checker) để quản lý, tìm kiếm và truy cập danh sách các hồ sơ eKYC cần phê duyệt thủ công.
* **Priority**: High
* **Actor**: Kiểm soát viên eKYC (Checker)
* **Pre-condition**: Kiểm soát viên đã đăng nhập thành công vào hệ thống Backoffice Portal bằng tài khoản được phân quyền Checker hợp lệ.
* **Main Flow**:
  1. Kiểm soát viên truy cập vào menu "Hàng đợi duyệt eKYC".
  2. Hệ thống hiển thị danh sách các hồ sơ eKYC đang ở trạng thái **Pending Approval** (Chờ duyệt thủ công).
  3. Danh sách hồ sơ mặc định được sắp xếp theo thứ tự thời gian nộp từ cũ nhất đến mới nhất (Nguyên tắc FIFO - First In, First Out).
  4. Mỗi dòng hồ sơ trong danh sách hiển thị các thông tin cơ bản: *Mã hồ sơ, Họ và tên khách hàng, Số CCCD, Số điện thoại, Điểm số Face Match, Thời gian nộp, Cảnh báo lỗi hệ thống (nếu có)*.
  5. Kiểm soát viên sử dụng bộ lọc tìm kiếm theo các tiêu chí: Mã hồ sơ, Số CCCD, Tên khách hàng, Trạng thái (Chờ duyệt, Đã duyệt, Đã từ chối).
  6. Kiểm soát viên nhấn vào một dòng hồ sơ cụ thể để mở màn hình xem chi tiết hồ sơ cần duyệt.
* **Alternative Flow**:
  * *Hành vi 1 (Hàng đợi trống)*: Không có hồ sơ nào ở trạng thái chờ duyệt. Giao diện hiển thị thông báo: *"Không có hồ sơ nào cần phê duyệt vào lúc này"*.
* **Post-condition**: Kiểm soát viên chọn được hồ sơ cần thẩm định và mở màn hình chi tiết.
* **Acceptance Criteria**:
  * Danh sách hàng đợi phải cập nhật dữ liệu tự động (Auto-refresh) sau mỗi 30 giây để hiển thị các hồ sơ mới chuyển trạng thái.

##### Requirement ID: FR-04.5
* **Requirement Name**: Thẩm định và Quyết định phê duyệt hồ sơ thủ công
* **Description**: Giao diện chi tiết hồ sơ hiển thị đầy đủ hình ảnh đối chiếu sinh trắc học và thông tin OCR/NFC để Kiểm soát viên thực hiện kiểm tra trực quan và bấm nút Phê duyệt (Approve) hoặc Từ chối (Reject) hồ sơ mở tài khoản của khách hàng.
* **Priority**: High
* **Actor**: Kiểm soát viên eKYC (Checker), Core Banking
* **Pre-condition**: Kiểm soát viên đã mở chi tiết một hồ sơ eKYC ở trạng thái Chờ duyệt (FR-04.4).
* **Main Flow**:
  1. Hệ thống hiển thị màn hình chi tiết phê duyệt hồ sơ bao gồm các tab thông tin:
     * **Thông tin cá nhân**: Bảng so sánh thông tin trích xuất từ OCR mặt trước CCCD và dữ liệu gốc đọc ra từ chip điện tử qua NFC.
     * **So sánh hình ảnh**: Khung hiển thị ba bức ảnh nằm cạnh nhau: (1) Ảnh mặt trước CCCD chụp thực tế, (2) Ảnh gốc trích xuất từ chip CCCD qua NFC, (3) Ảnh chân dung Selfie của khách hàng chụp tại bước Liveness.
     * **Thông số hệ thống**: Điểm số Face Match (ví dụ: 78.50%), Trạng thái Liveness (Passed), Kết quả tra cứu AML/Blacklist (Clear/Warning).
  2. Kiểm soát viên thực hiện rà soát trực quan bằng mắt các thông tin và hình ảnh.
  3. Kiểm soát viên xác nhận hồ sơ hợp lệ và nhấn nút **"Phê duyệt (Approve)"**.
  4. Hệ thống hiển thị Pop-up yêu cầu xác nhận hành động: *"Bạn có chắc chắn muốn phê duyệt hồ sơ mở tài khoản này?"*. Kiểm soát viên nhấn "Xác nhận".
  5. Hệ thống Backend eKYC tiếp nhận lệnh phê duyệt, thực hiện gọi API sang Core Banking khởi tạo CIF và Tài khoản thanh toán (tương tự luồng FR-04.2).
  6. Core Banking trả kết quả thành công. Hệ thống cập nhật trạng thái hồ sơ thành **Success (STP_Manual)**.
  7. Hệ thống tự động kích hoạt gửi SMS/Email thông báo mật khẩu tạm thời cho khách hàng (FR-04.3) và điều hướng Kiểm soát viên quay lại màn hình danh sách hàng đợi.
* **Alternative Flow**:
  * *Hành vi 1 (Từ chối hồ sơ)*: Kiểm soát viên xác định hình ảnh selfie và ảnh căn cước không khớp nhau, hoặc ảnh chụp CCCD bị nhòe mờ không thể xác minh. Kiểm soát viên nhấn nút **"Từ chối (Reject)"**.
    * Hệ thống hiển thị Pop-up yêu cầu: (1) Chọn lý do từ chối mẫu từ danh sách dropdown (ví dụ: *"Ảnh chân dung không trùng khớp"*, *"Giấy tờ bị lóa sáng/mờ"*, *"Nghi ngờ giấy tờ giả mạo"*), (2) Nhập ghi chú chi tiết bắt buộc (tối thiểu 10 ký tự).
    * Kiểm soát viên chọn lý do *"Giấy tờ bị lóa sáng/mờ"*, nhập ghi chú *"Ảnh chụp mặt sau bị lóa đèn flash che mất ngày cấp"* và nhấn "Xác nhận từ chối".
    * Backend eKYC cập nhật trạng thái hồ sơ thành **Rejected**, lưu thông tin lý do từ chối vào Database.
    * Backend gọi SMS Gateway gửi tin nhắn thông báo đến khách hàng: *"Ngan hang [Name] thong bao: Ho so mo tai khoan cua Quy khach khong duoc phe duyet do anh chup giay to bi loa sang/mo. Vui long thuc hien dang ky lai trong moi truong du sang va khong bat den flash. Tran trong!"*.
    * Hệ thống quay lại giao diện hàng đợi hồ sơ.
* **Post-condition**: Hồ sơ eKYC được xử lý dứt điểm (chuyển sang trạng thái Đã phê duyệt hoặc Đã từ chối). Lịch sử xử lý được ghi nhận vào Audit Log.
* **Acceptance Criteria**:
  * Kiểm soát viên không được phép phê duyệt hồ sơ nếu hệ thống ghi nhận trạng thái kiểm tra Liveness là **Failed**.
  * Giao diện phải hiển thị rõ ràng thông số cảnh báo lỗi của hệ thống (ví dụ: khoanh đỏ các trường thông tin OCR lệch với NFC) để Checker tập trung thẩm định.

##### Requirement ID: FR-04.6
* **Requirement Name**: Cấu hình quy tắc nghiệp vụ eKYC
* **Description**: Cung cấp giao diện Backoffice Portal cho Quản trị viên hệ thống (Admin) thực hiện điều chỉnh cấu hình các tham số và luật nghiệp vụ áp dụng cho luồng xử lý eKYC tự động.
* **Priority**: Medium
* **Actor**: Quản trị viên hệ thống (Admin)
* **Pre-condition**: Quản trị viên đã đăng nhập thành công vào Backoffice Portal với quyền Admin.
* **Main Flow**:
  1. Quản trị viên truy cập vào menu "Cấu hình quy tắc nghiệp vụ eKYC".
  2. Giao diện hiển thị các tham số hệ thống hiện tại dưới dạng các trường nhập liệu số (input fields) và các nút bật/tắt (toggle switches):
     * **Ngưỡng phê duyệt tự động (STP Face Match Score)**: Giá trị mặc định là 85.00% (cho phép nhập từ 50.00% đến 100.00%).
     * **Ngưỡng phê duyệt thủ công (Manual Face Match Score)**: Giá trị mặc định là 70.00% (cho phép nhập từ 50.00% đến 100.00%).
     * **Thời gian hiệu lực của mã OTP (giây)**: Mặc định là 120 giây (cho phép cấu hình từ 30 đến 300 giây).
     * **Hạn mức giao dịch ghi nợ mặc định tháng (VND)**: Mặc định là 100.000.000 VND.
     * **Thời gian hiệu lực của phiên đăng ký eKYC (phút)**: Mặc định là 10 phút.
  3. Quản trị viên thay đổi giá trị Ngưỡng phê duyệt tự động từ 85.00% thành 80.00% và nhấn nút "Lưu cấu hình".
  4. Hệ thống hiển thị Pop-up yêu cầu xác nhận hành động và nhập mật khẩu quản trị.
  5. Quản trị viên nhập mật khẩu quản trị và nhấn "Xác nhận".
  6. Hệ thống Backend eKYC cập nhật tham số mới vào bảng tham số hệ thống trong Database, áp dụng ngay lập tức cho toàn bộ các giao dịch đăng ký eKYC mới phát sinh.
  7. Hệ thống ghi nhận lịch sử thay đổi tham số của Admin vào Audit Log.
* **Alternative Flow**:
  * *Hành vi 1 (Nhập giá trị sai quy định)*: Quản trị viên nhập ngưỡng phê duyệt tự động là 110.00% hoặc nhỏ hơn ngưỡng phê duyệt thủ công (ví dụ nhập 65.00% trong khi ngưỡng thủ công là 70.00%). Hệ thống hiển thị thông báo lỗi ngay dưới trường nhập liệu: *"Ngưỡng phê duyệt tự động phải nằm trong khoảng từ 50% đến 100% và lớn hơn ngưỡng phê duyệt thủ công"* và khóa nút "Lưu cấu hình".
* **Post-condition**: Tham số hệ thống được cập nhật thành công và áp dụng cho các phiên eKYC mới.
* **Acceptance Criteria**:
  * Việc thay đổi cấu hình tham số hệ thống phải được ghi log audit chi tiết, bao gồm: giá trị cũ, giá trị mới, ID người thực hiện và thời gian thay đổi.

---

## 4. NON FUNCTIONAL REQUIREMENTS

Các yêu cầu phi chức năng (NFR) của Hệ thống mở tài khoản trực tuyến qua eKYC được quy định chi tiết trong bảng dưới đây:

| Phân nhóm NFR | Mã NFR | Tên yêu cầu phi chức năng | Mô tả chi tiết các tiêu chuẩn kỹ thuật áp dụng |
| :--- | :--- | :--- | :--- |
| **SECURITY & COMPLIANCE** | **NFR-1.1** | Bảo mật truyền tải dữ liệu | Toàn bộ các kết nối truyền dữ liệu giữa Mobile App, Backend eKYC và các hệ thống API bên thứ ba (OCR, Face Matching, AML) bắt buộc phải sử dụng giao thức bảo mật **TLS 1.3**. Không chấp nhận các giao thức cũ hơn (TLS 1.0, 1.1, 1.2). |
| | **NFR-1.2** | Mã hóa lưu trữ dữ liệu | Các dữ liệu cá nhân nhạy cảm của khách hàng lưu trữ trong Cơ sở dữ liệu (Số CCCD, Số điện thoại, Email, Ảnh chân dung, Ảnh chụp 2 mặt giấy tờ) bắt buộc phải được mã hóa bằng thuật toán **AES-256** ở cấp độ trường dữ liệu (Field-level encryption) với khóa mã hóa được quản lý bảo mật trên hệ thống quản lý khóa chuyên dụng (HSM / Key Management System). |
| | **NFR-1.3** | Xác thực và Ủy quyền API | Hệ thống Backend API phải sử dụng công nghệ **JWT (JSON Web Token)** kết hợp chữ ký bảo mật để xác thực các yêu cầu gửi từ Mobile App. Phân quyền người dùng Backoffice truy cập hệ thống phải tuân thủ chặt chẽ mô hình kiểm soát truy cập dựa trên vai trò **RBAC (Role-Based Access Control)**. |
| | **NFR-1.4** | Ghi log kiểm toán (Audit Log) | Hệ thống phải ghi lại nhật ký kiểm toán không thể sửa xóa (Read-only/Append-only Audit Log) đối với tất cả các thao tác nghiệp vụ nhạy cảm: phê duyệt/từ chối hồ sơ của Kiểm soát viên, thay đổi tham số của Quản trị viên, truy cập xem ảnh giấy tờ của nhân viên Backoffice. |
| | **NFR-1.5** | Bảo vệ dữ liệu cá nhân | Tuân thủ tuyệt đối **Nghị định 13/2023/NĐ-CP**. Hệ thống Backend eKYC không được lưu giữ bản đồ điểm khuôn mặt thô (biometric map) sau khi so khớp xong. Ảnh chân dung và thông tin định danh chỉ được lưu trữ nhằm mục đích đối chứng hồ sơ mở tài khoản thanh toán và phải được quản lý bằng quyền truy cập nghiêm ngặt. |
| | **NFR-1.6** | Bảo mật phiên giao dịch | Phiên đăng ký eKYC trên Mobile App sẽ bị tự động hủy (Session Timeout) sau **10 phút** không có tương tác. Phiên làm việc của Kiểm soát viên trên Backoffice Portal tự động đăng xuất sau **15 phút** không hoạt động. |
| **PERFORMANCE** | **NFR-2.1** | Thời gian phản hồi OCR | Thời gian xử lý của OCR API kể từ khi nhận được ảnh chụp từ Backend eKYC đến khi trả kết quả văn bản không được vượt quá **1.5 giây** cho mỗi giao dịch. |
| | **NFR-2.2** | Thời gian phản hồi sinh trắc học | Thời gian xử lý so khớp sinh trắc học và kiểm tra Liveness trên máy chủ không được vượt quá **2.0 giây** cho một giao dịch. |
| | **NFR-2.3** | Tổng thời gian hoàn tất STP | Tổng thời gian thực hiện quy trình mở tài khoản tự động (tính từ thời điểm khách hàng xác nhận thông tin đến lúc kích hoạt tài khoản thành công trên Core Banking và gửi SMS thông báo) phải nhỏ hơn **5.0 giây** đối với luồng tự động (STP). |
| | **NFR-2.4** | Hỗ trợ số lượng người dùng đồng thời | Hệ thống Backend eKYC phải có khả năng hỗ trợ tối thiểu **500 giao dịch đồng thời (TPS - Transactions Per Second)** tại giờ cao điểm mà không xảy ra hiện tượng nghẽn mạng hay rớt kết nối. |
| | **NFR-2.5** | Khả năng mở rộng (Throughput) | Hệ thống được thiết kế theo dạng microservices, có thể tự động mở rộng theo chiều ngang (Auto-scaling) trên môi trường Kubernetes để tăng thông lượng lên gấp 3 lần (1500 TPS) khi tải hệ thống vượt quá 80% dung lượng tài nguyên máy chủ. |
| **AVAILABILITY** | **NFR-3.1** | Tỷ lệ hoạt động liên tục | Hệ thống eKYC (bao gồm Backend API và Backoffice Portal) phải đạt tỷ lệ sẵn sàng hoạt động tối thiểu **99.9%** (Uptime 24/7/365). Thời gian gián đoạn hoạt động ngoài kế hoạch không quá 8.76 giờ trong một năm. |
| | **NFR-3.2** | Sao lưu dữ liệu dự phòng | Hệ thống cơ sở dữ liệu phải thực hiện cơ chế sao lưu tự động hàng ngày (Daily Full Backup) vào khung giờ thấp điểm và sao lưu gia tăng sau mỗi 1 giờ (Hourly Incremental Backup). Bản sao lưu phải được lưu trữ tại trung tâm dữ liệu dự phòng (DR Site). |
| | **NFR-3.3** | Phòng ngừa và Khôi phục thảm họa | Hệ thống phải triển khai giải pháp Khôi phục thảm họa (Disaster Recovery) hoạt động theo mô hình Active-Active hoặc Active-Standby giữa hai Trung tâm dữ liệu (Primary Data Center và Disaster Recovery Site). Thời gian khôi phục dịch vụ tối đa (RTO) khi xảy ra sự cố sập trung tâm dữ liệu chính là **30 phút** và sai số mất mát dữ liệu tối đa (RPO) là **5 phút**. |
| | **NFR-3.4** | Giám sát và Cảnh báo chủ động | Triển khai công cụ giám sát hệ thống (như Prometheus, Grafana, ELK Stack) để theo dõi thời gian thực các chỉ số: CPU, RAM, Network I/O, thời gian phản hồi API, tỷ lệ lỗi HTTP 5xx. Hệ thống phải tự động gửi cảnh báo (Email, Slack, SMS) đến đội ngũ kỹ thuật khi phát hiện các chỉ số vượt ngưỡng cảnh báo quá 3 phút liên tiếp. |

---

## 5. VISUAL DIAGRAM

Dưới đây là mã nguồn Mermaid hoàn chỉnh mô tả sơ đồ Use Case của Hệ thống mở tài khoản trực tuyến qua eKYC (eKYC Online Account Opening System Use Case Diagram). Sơ đồ thể hiện đầy đủ các tác nhân (Customer, Checker, Admin) và các chức năng tương ứng của hệ thống, bao gồm cả các luồng xử lý chính và các chức năng phê duyệt, gửi thông báo.

```mermaid
usecaseDiagram
    actor "Khách hàng" as Customer
    actor "Kiểm soát viên" as Checker
    actor "Quản trị viên" as Admin

    rectangle "Hệ thống eKYC Ngân hàng số" {
        usecase "Xác thực số điện thoại & OTP" as UC_OTP
        usecase "Chụp ảnh & Tải lên CCCD" as UC_Upload_CCCD
        usecase "Đọc dữ liệu CCCD qua NFC" as UC_Read_NFC
        usecase "Trích xuất thông tin qua OCR" as UC_OCR
        usecase "Kiểm tra thực thể sống khuôn mặt" as UC_Liveness
        usecase "So khớp sinh trắc học khuôn mặt" as UC_FaceMatching
        usecase "Tra cứu thông tin & AML Screening" as UC_AML
        usecase "Đăng ký dịch vụ ngân hàng" as UC_RegisterService
        usecase "Khởi tạo CIF & Mở tài khoản" as UC_CreateAccount
        usecase "Gửi thông báo SMS & Email" as UC_Notify
        usecase "Duyệt hồ sơ eKYC thủ công" as UC_Approve
        usecase "Từ chối hồ sơ eKYC thủ công" as UC_Reject
        usecase "Cấu hình tham số & Quy tắc nghiệp vụ" as UC_Configure
    }

    %% Kết nối của Khách hàng
    Customer --> UC_OTP
    Customer --> UC_Upload_CCCD
    Customer --> UC_Read_NFC
    Customer --> UC_Liveness
    Customer --> UC_RegisterService

    %% Kết nối của Kiểm soát viên
    Checker --> UC_Approve
    Checker --> UC_Reject

    %% Kết nối của Quản trị viên
    Admin --> UC_Configure

    %% Các mối quan hệ phụ thuộc giữa các Use Case (Include / Extend)
    UC_Upload_CCCD ..> UC_OCR : <<include>>
    UC_Liveness ..> UC_FaceMatching : <<include>>
    
    UC_CreateAccount ..> UC_AML : <<include>>
    UC_CreateAccount ..> UC_Notify : <<include>>

    UC_Approve ..> UC_CreateAccount : <<include>>
    UC_Reject ..> UC_Notify : <<include>>
```

---
*Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) của Hệ thống mở tài khoản trực tuyến qua eKYC được phê duyệt và ban hành làm tài liệu thiết kế và kiểm thử chính thức.*
