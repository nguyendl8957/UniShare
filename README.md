# UniShare

**Nền tảng chia sẻ và mua bán tài liệu học tập dành cho sinh viên.**

*Chia sẻ tri thức — Cùng nhau tiến bộ.*

![Version](https://img.shields.io/badge/Version-1.0.0-2E7D32)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28)
![SePay](https://img.shields.io/badge/Payment-SePay-0863CE)
![Gemini](https://img.shields.io/badge/AI-Google_Gemini-4285F4)

UniShare là ứng dụng Android được phát triển nhằm hỗ trợ sinh viên tìm kiếm, chia sẻ, mua bán và khai thác tài liệu học tập trên một nền tảng tập trung.

Ứng dụng kết hợp hệ thống quản lý tài liệu PDF, thanh toán chuyển khoản thực tế, xác nhận giao dịch tự động và trợ lý AI hỗ trợ học tập. Người dùng có thể linh hoạt chuyển đổi giữa vai trò người mua (Buyer) và người bán (Seller) trong cùng một tài khoản.

Dự án được thực hiện trong khuôn khổ môn **Lập trình thiết bị di động** tại **Trường Đại học Giao thông vận tải TP. Hồ Chí Minh (UTH)**.

## Download

**[Download APK](https://github.com/nguyendl8957/UniShare/releases/download/v1.0.0/UniShare-v1.0.0.apk)** · **[GitHub Releases](https://github.com/nguyendl8957/UniShare/releases)** · **[Google Drive](https://drive.google.com/file/d/1Rkh_4lT_J-LUemBsr65nz8YbxpcdcKbL/view?usp=sharing)**

<table>
<tr>
<td align="center" width="240">
<img src="docs/assets/qr-unishare-download.png" width="190" alt="UniShare APK Download QR">
<br>
<strong>Quét mã QR để tải ứng dụng</strong>
</td>
<td>

<strong>Thông tin phiên bản</strong>

<br><br>

- Phiên bản phát hành: v1.0.0
- Nền tảng: Android
- Yêu cầu: Android 8.0 trở lên
- Định dạng: Signed APK
- Kết nối Internet để sử dụng dịch vụ trực tuyến

</td>
</tr>
</table>

### Hướng dẫn cài đặt

1. Tải file `UniShare-v1.0.0.apk` từ GitHub Releases hoặc Google Drive.
2. Mở file APK trên thiết bị Android.
3. Cho phép cài đặt ứng dụng từ nguồn bên ngoài Google Play nếu thiết bị yêu cầu.
4. Hoàn tất cài đặt và mở UniShare.
5. Đăng ký tài khoản hoặc đăng nhập để sử dụng các chức năng của ứng dụng.

> **Lưu ý:** UniShare hiện chỉ hỗ trợ thiết bị Android. File APK không thể cài đặt trực tiếp trên iPhone hoặc iPad.

> **Cảnh báo thanh toán:** UniShare là sản phẩm đồ án có tích hợp giao dịch tiền thật trong phạm vi thử nghiệm. Người dùng không nên thực hiện giao dịch ngoài phạm vi thử nghiệm đã được nhóm phát triển thống nhất.

## App Preview

Các ảnh dưới đây được ghi nhận từ ứng dụng chạy trên thiết bị Android thực tế.

### Authentication & Discovery

| Đăng nhập | Trang chủ Buyer | Khám phá | Chi tiết tài liệu |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/01-auth-login.png" width="200"> | <img src="docs/assets/02-buyer-home.png" width="200"> | <img src="docs/assets/03-buyer-explore.png" width="200"> | <img src="docs/assets/04-document-detail.png" width="200"> |

### Preview, Payment & Library

| Xem trước | Thanh toán VietQR | Thanh toán thành công | Tài liệu đã mua |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/05-document-preview.png" width="200"> | <img src="docs/assets/06-payment-vietqr.png" width="200"> | <img src="docs/assets/07-payment-success.png" width="200"> | <img src="docs/assets/08-purchased-library.png" width="200"> |

### Reading, AI & Profile

| PDF Reader | Gemini AI | Hồ sơ Buyer | Chỉnh sửa hồ sơ |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/09-pdf-reader.png" width="200"> | <img src="docs/assets/10-gemini-ai-chat.png" width="200"> | <img src="docs/assets/11-buyer-profile.png" width="200"> | <img src="docs/assets/12-edit-profile.png" width="200"> |

### Seller Experience

| Hồ sơ Seller | Dashboard | Khám phá | Quản lý tài liệu |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/13-seller-profile.png" width="200"> | <img src="docs/assets/14-seller-dashboard.png" width="200"> | <img src="docs/assets/15-seller-explore.png" width="200"> | <img src="docs/assets/16-seller-documents.png" width="200"> |

### Revenue & Document Publishing

| Doanh thu | Chọn ảnh preview | Upload PDF | Thông tin tài liệu |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/17-seller-revenue.png" width="200"> | <img src="docs/assets/18-upload-preview.png" width="200"> | <img src="docs/assets/19-upload-pdf.png" width="200"> | <img src="docs/assets/20-upload-information.png" width="200"> |

## Features

### Guest

- Khám phá danh sách tài liệu công khai.
- Tìm kiếm và lọc tài liệu theo danh mục.
- Xem thông tin chi tiết và ảnh preview.
- Đăng ký hoặc đăng nhập khi cần thực hiện giao dịch.

### Buyer

- Đăng ký và đăng nhập bằng Email hoặc Google.
- Tìm kiếm tài liệu theo tên, môn học và danh mục.
- Xem thông tin tài liệu và người bán.
- Xem trước nội dung trước khi mua.
- Thanh toán bằng chuyển khoản ngân hàng qua VietQR.
- Theo dõi trạng thái thanh toán.
- Tự động nhận quyền đọc tài liệu sau khi giao dịch thành công.
- Quản lý thư viện tài liệu đã mua.
- Đọc PDF trực tiếp trong ứng dụng.
- Xem lịch sử giao dịch.
- Sử dụng trợ lý AI để hỏi đáp nội dung tài liệu.

### Seller

- Chuyển đổi từ Buyer sang Seller trong cùng tài khoản.
- Theo dõi tổng quan hoạt động trên Seller Dashboard.
- Đăng bán tài liệu thông qua quy trình ba bước.
- Tải ảnh preview và file PDF từ thiết bị.
- Thiết lập tên, danh mục, môn học, trường, giá bán và mô tả.
- Chỉnh sửa thông tin tài liệu.
- Ẩn, mở bán lại hoặc lưu trữ tài liệu.
- Theo dõi đơn hàng và doanh thu được ghi nhận.
- Quản lý hồ sơ người bán.

### User Profile

- Chỉnh sửa thông tin cá nhân.
- Thay đổi ảnh đại diện từ thiết bị.
- Quản lý thông tin trường và khoa.
- Xem hồ sơ công khai.
- Chuyển đổi giữa Buyer và Seller.
- Xác nhận trước khi đăng xuất.

### Role-based Experience

UniShare sử dụng hai giao diện nhận diện riêng biệt:

| Buyer | Seller |
| :--- | :--- |
| Màu chủ đạo xanh lá | Màu chủ đạo xanh dương |
| Tập trung khám phá và mua tài liệu | Tập trung đăng bán và quản lý |
| Thư viện tài liệu đã mua | Quản lý tài liệu và doanh thu |
| Trợ lý AI hỗ trợ học tập | Dashboard theo dõi hoạt động |

Người dùng không cần tạo hai tài khoản riêng để sử dụng hai vai trò.

## Payment System

UniShare tích hợp **SePay và VietQR** để thực hiện thanh toán chuyển khoản ngân hàng và xác nhận giao dịch tự động.

### Quy trình thanh toán

```mermaid
flowchart TD
    A[Buyer chọn tài liệu] --> B[Backend tạo đơn hàng]
    B --> C[Ứng dụng hiển thị VietQR]
    C --> D[Buyer chuyển khoản ngân hàng]
    D --> E[SePay nhận thông tin giao dịch]
    E --> F[Webhook gửi dữ liệu đến Backend]
    F --> G[Kiểm tra mã và số tiền]
    G --> H{Giao dịch hợp lệ?}
    H -->|Có| I[Cập nhật đơn hàng PAID]
    I --> J[Cấp quyền đọc tài liệu]
    J --> K[Hiển thị trong thư viện Đã mua]
    K --> L[Buyer mở PDF]
    H -->|Không| M[Không cấp quyền đọc]
```

Mã VietQR được tạo theo từng đơn hàng với thông tin tài khoản nhận tiền, số tiền và nội dung chuyển khoản tương ứng.

Backend chịu trách nhiệm xác minh giao dịch và cập nhật trạng thái đơn hàng. Ứng dụng Android không được tự xác nhận thanh toán thành công.

Hệ thống xử lý các trường hợp webhook trùng lặp, mã thanh toán không hợp lệ, số tiền không khớp và đơn hàng hết hạn.

## AI Study Assistant

UniShare tích hợp Google Gemini API để hỗ trợ sinh viên khai thác nội dung tài liệu đã mua.

Các chức năng chính:

- Tóm tắt nội dung tài liệu.
- Giải thích kiến thức và thuật ngữ.
- Đưa ra ví dụ minh họa.
- Trả lời câu hỏi liên quan đến nội dung PDF.
- Cung cấp trích dẫn theo số trang.
- Điều hướng từ trích dẫn về trang PDF tương ứng.

Yêu cầu AI được gửi thông qua backend thay vì gọi Gemini API trực tiếp từ ứng dụng Android.

Backend kiểm tra quyền truy cập tài liệu trước khi xử lý yêu cầu và sử dụng API key được quản lý phía máy chủ.

## System Architecture

```mermaid
flowchart TD
    U[Guest / Buyer / Seller] --> A[Android Application]

    A --> UI[Jetpack Compose UI]
    UI --> VM[ViewModel]
    VM --> R[Repository]

    R --> FA[Firebase Authentication]
    R --> FS[Cloud Firestore]
    R --> CS[Cloud Storage]
    R --> API[Firebase Cloud Functions]

    API --> FS
    API --> CS
    API --> AI[Google Gemini API]

    BANK[Bank Transfer] --> SP[SePay]
    SP -->|Webhook| API

    SM[Secret Manager] --> API
```

### Android Application

Ứng dụng được phát triển bằng Kotlin và Jetpack Compose, sử dụng ViewModel, Repository và tổ chức mã nguồn theo từng nhóm chức năng.

### Backend

Backend được phát triển bằng TypeScript trên Node.js và triển khai thông qua Firebase Cloud Functions Gen 2.

Backend đảm nhiệm:

- Xác thực và kiểm tra quyền truy cập.
- Quản lý nghiệp vụ tài liệu.
- Tạo và xử lý đơn hàng.
- Tiếp nhận webhook thanh toán.
- Cấp quyền đọc PDF.
- Tổng hợp doanh thu.
- Trung gian xử lý yêu cầu Gemini AI.

### Cloud Infrastructure

Firebase được sử dụng để quản lý tài khoản, dữ liệu, file tài liệu và các dịch vụ backend của ứng dụng.

## Tech Stack

| Thành phần | Công nghệ |
| --- | --- |
| Programming Language | Kotlin |
| Android UI | Jetpack Compose, Material 3 |
| Architecture | MVVM, Repository Pattern |
| Navigation | Navigation Compose |
| Asynchronous Processing | Kotlin Coroutines, Flow |
| Authentication | Firebase Authentication, Google Sign-In |
| Database | Cloud Firestore |
| File Storage | Firebase Cloud Storage |
| Backend | TypeScript, Node.js 22 |
| Cloud Runtime | Firebase Cloud Functions Gen 2 |
| Payment | SePay, VietQR |
| Artificial Intelligence | Google Gemini API |
| PDF Rendering | Android PDF Renderer |
| Secret Management | Google Cloud Secret Manager |
| Design | Figma |
| IDE | Android Studio |
| Version Control | Git, GitHub |
| Testing | Android Unit Test, Instrumentation Test, Firebase Emulator Suite |

## Project Structure

Cấu trúc thư mục chính của dự án:

```text
UniShare/
├── android/
│   └── app/
│       └── src/
│           ├── main/
│           │   └── java/vn/unishare/
│           │       ├── core/
│           │       ├── data/
│           │       ├── domain/
│           │       └── feature/
│           │           ├── auth/
│           │           ├── explore/
│           │           ├── library/
│           │           ├── payment/
│           │           ├── profile/
│           │           ├── seller/
│           │           └── ai/
│           ├── test/
│           └── androidTest/
├── backend/
│   ├── src/
│   └── tests/
├── firebase/
│   ├── firestore.rules
│   ├── firestore.indexes.json
│   ├── storage.rules
│   └── tests/
├── docs/
│   └── assets/
├── firebase.json
└── README.md
```

## Security & Access Control

UniShare áp dụng các cơ chế bảo mật và phân quyền phù hợp với phạm vi đồ án.

| Cơ chế | Mục đích |
| --- | --- |
| Firebase Authentication | Xác thực tài khoản người dùng |
| Firestore Security Rules | Kiểm soát quyền truy cập dữ liệu |
| Storage Security Rules | Bảo vệ file và quyền lưu trữ |
| Backend Authorization | Kiểm tra quyền thực hiện nghiệp vụ |
| Document Entitlement | Kiểm soát quyền đọc tài liệu đã mua |
| Webhook Authentication | Xác thực thông báo giao dịch |
| Payment Idempotency | Hạn chế xử lý trùng giao dịch |
| Secret Manager | Quản lý thông tin bí mật phía máy chủ |
| APK Signing | Xác thực nguồn gốc bản phát hành |

Các tài liệu đã mua được đọc thông qua trình đọc PDF tích hợp thay vì cung cấp đường dẫn tải file công khai.

Hệ thống hướng đến hạn chế truy cập và chia sẻ tài liệu trái phép, nhưng không cam kết bảo vệ bản quyền tuyệt đối.

## Build From Source

### Requirements

- Android Studio.
- Android SDK phù hợp với cấu hình Gradle của dự án.
- JDK tương thích với Android Gradle Plugin.
- Node.js 22 và npm.
- Firebase CLI nếu cần làm việc với backend và Firebase.

### Clone Repository

```bash
git clone https://github.com/nguyendl8957/UniShare.git
cd UniShare
```

### Android

1. Mở thư mục `android/` bằng Android Studio.
2. Đồng bộ Gradle.
3. Chọn thiết bị Android hoặc Emulator.
4. Chạy ứng dụng với build variant `debug`.

Có thể sử dụng Gradle Wrapper trên Windows:

```powershell
cd android
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
```

### Backend

Từ thư mục gốc của repository:

```bash
npm --prefix backend ci
npm --prefix backend run build
```

Việc triển khai backend độc lập yêu cầu cấu hình Firebase Project, quyền truy cập cloud, biến môi trường và các secret tương ứng.

Repository không cung cấp private key, mật khẩu keystore hoặc thông tin bí mật dùng để vận hành các dịch vụ của nhóm.

## Testing & Release

Dự án đã trải qua các giai đoạn kiểm thử:

- Android Unit Testing.
- Android Instrumentation Testing.
- Android Lint.
- Backend Unit và Integration Testing.
- Firebase Security Rules Testing.
- Firebase Emulator Testing.
- Kiểm thử thanh toán và xử lý webhook.
- Kiểm thử phân quyền đọc PDF.
- Kiểm thử đăng bán và quản lý tài liệu.
- Kiểm thử Gemini AI.
- Kiểm thử giao diện và điều hướng Buyer/Seller.
- Nghiệm thu trên thiết bị Android thực tế.

Phiên bản v1.0.0 được đóng gói dưới dạng Signed Release APK và phân phối thông qua GitHub Releases và Google Drive.

Thông tin kiểm thử kỹ thuật được ghi nhận tại [Release Readiness](docs/RELEASE_READINESS.md).

## Known Limitations

UniShare v1.0.0 đã hoàn thiện các luồng nghiệp vụ chính trong phạm vi đồ án. Tuy nhiên, ứng dụng vẫn còn những giới hạn sau.

### Payment & Settlement

- Hệ thống hiện sử dụng một tài khoản ngân hàng thử nghiệm do thành viên nhóm quản lý để tiếp nhận tiền chuyển khoản từ Buyer.
- Chưa hỗ trợ cấu hình tài khoản nhận tiền riêng cho từng Seller.
- Chưa triển khai cơ chế tự động chi trả, rút tiền hoặc đối soát tài chính giữa nền tảng và Seller.
- Doanh thu Seller là số liệu được ghi nhận từ các đơn hàng đã thanh toán thành công, không phải số dư thực tế có thể rút.

### Document Management & Copyright

- Chưa có hệ thống kiểm duyệt nội dung hoàn chỉnh.
- Chưa tự động phát hiện tài liệu trùng lặp hoặc vi phạm bản quyền.
- Chưa xác minh quyền sở hữu tài liệu của người đăng một cách tự động.
- Chưa triển khai hệ thống chống sao chép tài liệu ở mức DRM chuyên dụng.
- Dung lượng PDF đăng bán hiện được giới hạn tối đa 25 MiB.

### Ratings & Community

- Chưa triển khai chức năng đánh giá và xếp hạng Seller.
- Chưa có hệ thống nhận xét và đánh giá tài liệu hoàn chỉnh.
- Chưa hoàn thiện quy trình báo cáo vi phạm, giải quyết tranh chấp và kiểm duyệt cộng đồng.

### Artificial Intelligence

- Khả năng xử lý tài liệu phụ thuộc vào giới hạn dung lượng, số trang và cấu hình backend.
- Tốc độ phản hồi phụ thuộc vào kết nối Internet và dịch vụ Gemini API.
- Gemini có thể tạo câu trả lời chưa chính xác hoặc chưa đầy đủ.
- Người dùng cần đối chiếu câu trả lời AI với nội dung tài liệu gốc.

### Performance & Scalability

- Catalog và một số truy vấn dữ liệu chưa được tối ưu toàn diện cho quy mô người dùng lớn.
- Chưa thực hiện kiểm thử tải ở quy mô nền tảng thương mại.
- Khả năng vận hành phụ thuộc vào quota, tài nguyên cloud và chi phí dịch vụ.

### Platform & Distribution

- Hiện chỉ hỗ trợ Android.
- Chưa phát hành trên Google Play.
- Chưa có phiên bản iOS hoặc Web.
- Các chức năng trực tuyến yêu cầu kết nối Internet.

## Future Improvements

Các hướng phát triển tiếp theo của UniShare:

- Tích hợp thanh toán và chi trả riêng cho từng Seller.
- Xây dựng hệ thống đánh giá và xếp hạng người bán.
- Hoàn thiện chức năng báo cáo tài liệu và xử lý vi phạm.
- Phát triển hệ thống kiểm duyệt nội dung.
- Phát hiện tài liệu trùng lặp và vi phạm bản quyền.
- Hạn chế gian lận giao dịch và gian lận học thuật.
- Tối ưu phân trang, truy vấn và tải dữ liệu.
- Cải thiện khả năng bảo vệ tài liệu số.
- Nâng cao khả năng xử lý PDF và chất lượng trả lời của AI.
- Hoàn thiện khả năng vận hành ở quy mô lớn.
- Phát hành ứng dụng trên các nền tảng phân phối chính thức.

## Development Team

UniShare được phát triển bởi nhóm ba sinh viên trong khuôn khổ môn Lập trình thiết bị di động.

Các nhóm công việc chính:

- Android Core, Firebase, Backend và Cloud Infrastructure.
- Payment, Transaction Management và Seller Revenue.
- UI/UX, Jetpack Compose, User Flow và AI Chat Interface.

Lịch sử phát triển, phân công và đóng góp được ghi nhận thông qua:

- [Contributors](https://github.com/nguyendl8957/UniShare/graphs/contributors)
- [Commit History](https://github.com/nguyendl8957/UniShare/commits/main)
- [Pull Requests](https://github.com/nguyendl8957/UniShare/pulls?q=is%3Apr)
- [Issues](https://github.com/nguyendl8957/UniShare/issues?q=is%3Aissue)
- [Releases](https://github.com/nguyendl8957/UniShare/releases)

## Acknowledgements

- Trường Đại học Giao thông vận tải TP. Hồ Chí Minh (UTH).
- Giảng viên hướng dẫn môn Lập trình thiết bị di động.
- Android Developers.
- Firebase và Google Cloud.
- SePay.
- Google Gemini.
- Cộng đồng phát triển phần mềm mã nguồn mở.

---

<p align="center">
<strong>UniShare</strong><br>
Chia sẻ tri thức — Cùng nhau tiến bộ.<br><br>
Mobile Application Development Project · UTH · 2026
</p>
