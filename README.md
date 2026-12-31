# Trang web LotSync — Trang chủ & Chính sách quyền riêng tư

Thư mục này chứa sẵn 2 trang tĩnh bằng tiếng Việt để bạn đăng công khai làm **Application home page** và **Application privacy policy** cho Google Auth Platform.

| Tệp | Nội dung |
| --- | --- |
| `index.html` | Trang chủ giới thiệu LotSync: tính năng, cách hoạt động, quyền riêng tư, câu hỏi thường gặp, liên hệ. |
| `privacy.html` | Chính sách quyền riêng tư: dữ liệu trên thiết bị, quyền Google Photos & OneDrive, cam kết Limited Use, lưu trữ/xóa, bảo mật, liên hệ. |
| `styles.css` | Giao diện chung (responsive, dark mode, tối ưu in ấn). |
| `assets/logo.svg` | Biểu tượng LotSync dùng làm favicon/logo. |

Trang dùng đường dẫn tương đối, không cần JavaScript, không tải font/biểu tượng từ bên ngoài — có thể đăng lên bất kỳ hosting tĩnh nào.

## 1. Sửa trước khi đăng (bắt buộc)

1. **Thay email liên hệ giả** `EMAIL_CUA_BAN@example.com` bằng email thật của bạn trong:
   - `index.html`: 2 chỗ (phần Liên hệ ở footer).
   - `privacy.html`: 4 chỗ (mục 11 Liên hệ và footer).
   - Dùng Find & Replace toàn thư mục, sau đó mở lại kiểm tra không còn `EMAIL_CUA_BAN@example.com`.
   - Nên dùng email bạn kiểm tra thường xuyên và công khai được (Google có thể liên hệ qua email hỗ trợ).
2. Kiểm tra ngày **“Cập nhật lần cuối: 30/12/2026”** và phiên bản **1.0.0** (trong `privacy.html` và footer) — sửa nếu bạn đăng ở ngày khác hoặc đổi phiên bản.
3. Nếu sau này ứng dụng thay đổi cách xử lý dữ liệu (thêm nhà cung cấp đám mây, analytics, quyền mới...), cập nhật lại `privacy.html` cho khớp trước khi phát hành bản mới.

## 2. Đăng bằng GitHub Pages (khuyên dùng, miễn phí, có HTTPS)

1. Tạo repository **public** trên GitHub, ví dụ `lotsync-site` (không cần thêm README/gitignore).
2. Tải **các tệp bên trong thư mục `website/`** lên thư mục gốc repository (kéo-thả trên web GitHub hoặc dùng Git):
   - `index.html`
   - `privacy.html`
   - `styles.css`
   - thư mục `assets/` chứa `logo.svg`

   Quan trọng: `index.html` phải nằm ở **thư mục gốc của repository**, không nằm trong thư mục `website/`. (Có thể tải `README.md` này lên cũng được, không ảnh hưởng.)
3. Trên GitHub: **Settings → Pages → Build and deployment**
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (hoặc `master`) — thư mục `/ (root)` → **Save**
4. Đợi 1–3 phút, GitHub hiện link. Với repository `lotsync-site` của tài khoản `username`:
   - Trang chủ: `https://username.github.io/lotsync-site/`
   - Chính sách quyền riêng tư: `https://username.github.io/lotsync-site/privacy.html`

   Nếu đặt repository tên `username.github.io` thì link tương ứng là `https://username.github.io/` và `https://username.github.io/privacy.html`.

   Dùng Git (tùy chọn):
   ```powershell
   cd website
   git init
   git add index.html privacy.html styles.css assets/logo.svg
   git commit -m "Add LotSync homepage and privacy policy"
   git branch -M main
   git remote add origin https://github.com/<username>/lotsync-site.git
   git push -u origin main
   ```

## 3. Điền link vào Google Auth Platform

Sau khi có 2 link công khai, vào **Google Cloud Console → Google Auth Platform → Branding**:

| Trường | Giá trị |
| --- | --- |
| Application home page | Link trang chủ, ví dụ `https://username.github.io/lotsync-site/` |
| Application privacy policy link | Link chính sách, ví dụ `https://username.github.io/lotsync-site/privacy.html` |
| Authorized domains | `username.github.io` (chỉ tên miền, không có `https://`, không có đường dẫn) |

Sau đó lưu Branding và vào **Audience → Publish app** để chuyển sang **In production**. Link khai trong Branding phải trùng với link thực tế bạn gửi; trang chủ phải có link dẫn tới trang chính sách quyền riêng tư (đã có sẵn ở header, hero, mục quyền riêng tư, FAQ và footer).

> Ghi chú: nếu sau này bạn nộp hồ sơ xác minh Google (OAuth verification/CASA), Google thường yêu cầu xác minh quyền sở hữu miền trong Google Search Console. Khi đó nên dùng tên miền riêng hoặc xem hướng dẫn chi tiết trong `HUONG-DAN-CHIA-SE-APP-GOOGLE-ONEDRIVE.md` (mục 2.8). Với nhu cầu chia sẻ nội bộ dưới 100 người và chấp nhận cảnh báo ứng dụng chưa xác minh, chỉ cần Publish app là đủ.

## 4. Kiểm tra trước khi gửi đồng nghiệp

- [ ] Mở cả 2 link trong cửa sổ ẩn danh (không đăng nhập) — cả hai trang hiển thị bình thường, không còn `EMAIL_CUA_BAN@example.com`.
- [ ] Trên trang chủ, bấm “Chính sách quyền riêng tư” ở header/footer đều tới đúng trang.
- [ ] Trên trang chính sách, các liên kết mục lục hoạt động; hiển thị tốt trên điện thoại.
- [ ] Nội dung chính sách khớp với ứng dụng thực tế: có tên ứng dụng, email liên hệ, mô tả quyền Google Photos (`photoslibrary.appendonly`, `photoslibrary.readonly.appcreateddata`, `photoslibrary.edit.appcreateddata`), quyền Microsoft (`Files.ReadWrite`, `User.Read`, `offline_access`), tuyên bố **Limited Use**, cách xóa dữ liệu và thu hồi quyền.
- [ ] Dán đúng 2 link vào Branding của Google Auth Platform, lưu thành công rồi bấm **Publish app**.

## 5. Nội dung chính sách đã bao gồm

- Dữ liệu lưu trên thiết bị (ảnh/video trong `DCIM/LotSync`, tệp tạm, lô hàng, Serial/OCR, dữ liệu chia sẻ, tài khoản đã kết nối).
- Quyền trên thiết bị: Camera, Micro, Internet/trạng thái mạng, ảnh/video chọn qua Photo Picker.
- **Google Photos:** 3 quyền Photos + `openid/email/profile`, giới hạn API từ 31/03/2025 (chỉ dữ liệu do app tạo, không xóa vĩnh viễn, không chia sẻ album qua API), access token do Google Play services quản lý.
- **Limited Use:** cam kết bằng tiếng Việt và câu chuẩn tiếng Anh theo yêu cầu của Google (`Google API Services User Data Policy, including the Limited Use requirements`).
- **OneDrive:** quyền Microsoft Graph, token mã hóa AES-GCM bằng Android Keystore, cơ chế chia sẻ link/email và thu hồi.
- Lưu trữ, xóa dữ liệu, gỡ cài đặt, bảo mật, trẻ em, thay đổi chính sách và liên hệ.
