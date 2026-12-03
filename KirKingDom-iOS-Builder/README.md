# KirKingDom iOS – build IPA từ Windows

Dự án này được dựng từ hai file Swift ban đầu (`ContentView.swift` và `SampleHandler.swift`) và bổ sung phần khung Xcode cần thiết để GitHub Actions build trên máy chủ macOS.

## Cấu trúc

- `Sources/App/ContentView.swift`: giao diện gốc của bạn.
- `Sources/App/KirKingDomApp.swift`: điểm vào SwiftUI được bổ sung.
- `Sources/BroadcastExtension/SampleHandler.swift`: Broadcast Upload Extension gốc của bạn.
- `Config/App-Info.plist`: cấu hình ứng dụng.
- `Config/BroadcastExtension-Info.plist`: cấu hình ReplayKit Broadcast Extension.
- `project.yml`: cấu hình XcodeGen tạo Xcode project.
- `.github/workflows/build-ipa.yml`: workflow build IPA trên GitHub Actions.

Bundle ID đã được đặt là `com.kirkingdom.app`; Broadcast Extension là `com.kirkingdom.app.BroadcastExtension`, khớp với `preferredExtension` trong `ContentView.swift`.

## Build bằng Windows

### Bước 1 – Tạo repository GitHub

1. Giải nén file ZIP này trên Windows.
2. Tạo một repository mới trên GitHub (có thể để Private). Không cần thêm README hoặc `.gitignore` từ GitHub.
3. Cài Git for Windows nếu máy chưa có Git.

### Bước 2 – Đẩy source lên GitHub

Mở PowerShell tại thư mục vừa giải nén và chạy lần lượt các lệnh sau. Thay `TEN_GITHUB` và `TEN_REPOSITORY` bằng thông tin repository của bạn:

```powershell
git init
git add .
git commit -m "Add KirKingDom iOS project"
git branch -M main
git remote add origin https://github.com/TEN_GITHUB/TEN_REPOSITORY.git
git push -u origin main
```

### Bước 3 – Chạy build

1. Mở repository trên GitHub.
2. Chọn tab **Actions**.
3. Chọn workflow **Build iOS IPA**.
4. Nhấn **Run workflow** và xác nhận chạy.
5. Khi workflow hoàn tất màu xanh, mở lượt chạy đó và tải artifact **KirKingDom-IPA** ở cuối trang.
6. Giải nén artifact để lấy `KirKingDom-unsigned.ipa`.

Workflow cũng tự chạy mỗi khi bạn push commit mới lên nhánh `main`.

## Cài IPA lên iPhone

IPA được đóng gói ở dạng **unsigned** (chưa ký). Dùng Sideloadly hoặc công cụ sideload tương thích để ký bằng tài khoản Apple của bạn trong lúc cài. Việc cài đặt vẫn phụ thuộc vào khả năng cấp provisioning/signing cho cả app và Broadcast Extension.

## Giới hạn chức năng hiện tại

Đây mới là bộ khung build. `SampleHandler.swift` hiện chỉ nhận diện sample buffer loại video rồi `break`; nó **chưa mã hóa, gửi video qua USB/Wi‑Fi, hay giao tiếp với KirKingDom App Player trên PC**. Vì vậy, IPA build thành công chưa đồng nghĩa chức năng truyền màn hình đã hoạt động. Muốn hoàn thiện tính năng đó cần có giao thức truyền dữ liệu và phần receiver trên PC.
