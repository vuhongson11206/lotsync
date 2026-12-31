# Trang web LotSync — Trang chủ, Chính sách quyền riêng tư & Điều khoản sử dụng

Thư mục này chứa sẵn 3 trang tĩnh bằng tiếng Việt để bạn đăng công khai làm **Application home page**, **Application privacy policy** và **Application terms of service** cho Google Auth Platform.

| Tệp | Nội dung |
| --- | --- |
| `index.html` | Trang chủ giới thiệu LotSync: tính năng, cách hoạt động, quyền riêng tư, câu hỏi thường gặp, liên hệ. |
| `privacy.html` | Chính sách quyền riêng tư: dữ liệu trên thiết bị, quyền Google Photos & OneDrive, cam kết Limited Use, lưu trữ/xóa, bảo mật, liên hệ. |
| `terms.html` | Điều khoản sử dụng: phạm vi dịch vụ, trách nhiệm người dùng, dịch vụ bên thứ ba, sở hữu trí tuệ, miễn trừ bảo đảm, giới hạn trách nhiệm, luật áp dụng. |
| `styles.css` | Giao diện chung (responsive, dark mode, tối ưu in ấn). |
| `assets/logo.svg` | Biểu tượng LotSync dùng làm favicon/logo. |

Trang dùng đường dẫn tương đối, không cần JavaScript, không tải font/biểu tượng từ bên ngoài — có thể đăng lên bất kỳ hosting tĩnh nào.

## 1. Kiểm tra trước khi đăng

1. **Email liên hệ** đã được thay bằng `vuhongson11206@gmail.com` trong cả 3 trang (không còn `EMAIL_CUA_BAN@example.com`). Nếu muốn dùng email khác, dùng Find & Replace trong `index.html`, `privacy.html`, `terms.html`; nên dùng email bạn kiểm tra thường xuyên và công khai được (Google có thể liên hệ qua email hỗ trợ).
2. Kiểm tra ngày **“Cập nhật lần cuối”** (`privacy.html`, `terms.html`: 31/12/2026) và phiên bản **1.0.0** (trong footer) — sửa nếu bạn đăng ở ngày khác hoặc đổi phiên bản.
3. Nếu sau này ứng dụng thay đổi cách xử lý dữ liệu (thêm nhà cung cấp đám mây, analytics, quyền mới...), cập nhật lại `privacy.html` cho khớp trước khi phát hành bản mới.

## 2. Đăng bằng GitHub Pages (khuyên dùng, miễn phí, có HTTPS)

1. Tạo repository **public** trên GitHub, ví dụ `lotsync-site` (không cần thêm README/gitignore). Với repo hiện tại của dự án là `vuhongson11206/lotsync`, tài khoản `vuhongson11206`:
2. Tải **các tệp bên trong thư mục `website/`** lên thư mục gốc repository (kéo-thả trên web GitHub hoặc dùng Git):
   - `index.html`
   - `privacy.html`
   - `terms.html`
   - `styles.css`
   - thư mục `assets/` chứa `logo.svg`

   Quan trọng: `index.html` phải nằm ở **thư mục gốc của repository**, không nằm trong thư mục `website/`. (Có thể tải `README.md` này lên cũng được, không ảnh hưởng.)
3. Trên GitHub: **Settings → Pages → Build and deployment**
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (hoặc `master`) — thư mục `/ (root)` → **Save**
4. Đợi 1–3 phút, GitHub hiện link. Ví dụ với repository `lotsync` của tài khoản `vuhongson11206`:
   - Trang chủ: `https://vuhongson11206.github.io/lotsync/` (hoặc `.../index.html`)
   - Chính sách quyền riêng tư: `https://vuhongson11206.github.io/lotsync/privacy.html`
   - Điều khoản sử dụng: `https://vuhongson11206.github.io/lotsync/terms.html`

   Nếu đặt repository tên `username.github.io` thì link tương ứng là `https://username.github.io/`, `https://username.github.io/privacy.html`, `https://username.github.io/terms.html`.

   Dùng Git (tùy chọn):
   ```powershell
   cd website
   git init
   git add index.html privacy.html terms.html styles.css assets/logo.svg
   git commit -m "Add LotSync homepage, privacy policy and terms of use"
   git branch -M main
   git remote add origin https://github.com/<username>/lotsync-site.git
   git push -u origin main
   ```

## 3. Điền link vào Google Auth Platform

Sau khi có link công khai, vào **Google Cloud Console → Google Auth Platform → Branding**:

| Trường | Giá trị |
| --- | --- |
| Application home page | Link trang chủ, ví dụ `https://vuhongson11206.github.io/lotsync/` |
| Application privacy policy link | Link chính sách, ví dụ `https://vuhongson11206.github.io/lotsync/privacy.html` |
| Application terms of service link (tùy chọn) | Link điều khoản, ví dụ `https://vuhongson11206.github.io/lotsync/terms.html` |
| Authorized domains | `vuhongson11206.github.io` (chỉ tên miền, không có `https://`, không có đường dẫn) |

- **Lưu ý “Missing domain: …”**: nếu Console báo lỗi này, bấm **+ Add domain** ở mục **Authorized domains**, nhập tên miền (ví dụ `vuhongson11206.github.io`), bấm **Add** rồi **Save**. Không nhập `https://`, không nhập đường dẫn.
- **App logo**: tùy chọn, có thể để trống. Google chỉ nhận JPG/PNG/BMP ≤ 1 MB (khuyến nghị 120×120 px); với ứng dụng External ở production, tải logo lên sẽ cần xác minh thương hiệu trước khi logo hiển thị. Bỏ trống sẽ không ảnh hưởng việc lưu Branding hay Publish app.
- Chỉ điền **Application terms of service link** sau khi `terms.html` đã đăng thành công (mở thử trong cửa sổ ẩn danh, không để link 404); nếu chưa đăng kịp thì để trống — trường này không bắt buộc.

Sau đó lưu Branding và vào **Audience → Publish app** để chuyển sang **In production**. Link khai trong Branding phải trùng với link thực tế bạn gửi; trang chủ phải có link dẫn tới trang chính sách quyền riêng tư (đã có sẵn ở header, hero, mục quyền riêng tư, FAQ và footer) và trang điều khoản (ở footer).

> Ghi chú: nếu sau này bạn nộp hồ sơ xác minh Google (OAuth verification/CASA), Google thường yêu cầu xác minh quyền sở hữu miền trong Google Search Console. Khi đó nên dùng tên miền riêng hoặc xem hướng dẫn chi tiết trong `HUONG-DAN-CHIA-SE-APP-GOOGLE-ONEDRIVE.md` (mục 2.8). Với nhu cầu chia sẻ nội bộ dưới 100 người và chấp nhận cảnh báo ứng dụng chưa xác minh, chỉ cần Publish app là đủ.

## 4. Kiểm tra trước khi gửi đồng nghiệp

- [ ] Mở cả 3 link trong cửa sổ ẩn danh (không đăng nhập) — `index.html`, `privacy.html`, `terms.html` đều trả về trang bình thường (không 404), không còn `EMAIL_CUA_BAN@example.com`.
- [ ] Trên trang chủ, bấm “Chính sách quyền riêng tư” và “Điều khoản sử dụng” ở header/footer đều tới đúng trang.
- [ ] Trên trang chính sách và điều khoản, các liên kết mục lục hoạt động; hiển thị tốt trên điện thoại.
- [ ] Nội dung chính sách khớp với ứng dụng thực tế: có tên ứng dụng, email liên hệ, mô tả quyền Google Photos (`photoslibrary.appendonly`, `photoslibrary.readonly.appcreateddata`, `photoslibrary.edit.appcreateddata`), quyền Microsoft (`Files.ReadWrite`, `User.Read`, `offline_access`), tuyên bố **Limited Use**, cách xóa dữ liệu và thu hồi quyền.
- [ ] Dán đúng link vào Branding của Google Auth Platform (nhớ **+ Add domain** cho miền), lưu thành công rồi bấm **Publish app**.

## 5. Nội dung chính sách đã bao gồm

- Dữ liệu lưu trên thiết bị (ảnh/video trong `DCIM/LotSync`, tệp tạm, lô hàng, Serial/OCR, dữ liệu chia sẻ, tài khoản đã kết nối).
- Quyền trên thiết bị: Camera, Micro, Internet/trạng thái mạng, ảnh/video chọn qua Photo Picker.
- **Google Photos:** 3 quyền Photos + `openid/email/profile`, giới hạn API từ 31/03/2025 (chỉ dữ liệu do app tạo, không xóa vĩnh viễn, không chia sẻ album qua API), access token do Google Play services quản lý.
- **Limited Use:** cam kết bằng tiếng Việt và câu chuẩn tiếng Anh theo yêu cầu của Google (`Google API Services User Data Policy, including the Limited Use requirements`).
- **OneDrive:** quyền Microsoft Graph, token mã hóa AES-GCM bằng Android Keystore, cơ chế chia sẻ link/email và thu hồi.
- Lưu trữ, xóa dữ liệu, gỡ cài đặt, bảo mật, trẻ em, thay đổi chính sách và liên hệ.
