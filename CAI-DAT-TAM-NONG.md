# Cài đặt Tam Nông Ăn Gì ? – những chỗ PHẢI thay bằng thông tin của bạn

Mọi khóa/ID của Lâm Thao Ăn Gì đã được gỡ. Thay các mục sau (tìm chuỗi `YOUR_` để thấy hết):

| File | Cần điền |
| --- | --- |
| `firebase-config.js` | Tạo project Firebase mới → Project settings → copy `apiKey`, `projectId`, `messagingSenderId`, `appId`… |
| `firebase-messaging-sw.js` | Cùng bộ cấu hình Firebase như trên |
| `google-apps-script.gs` | `FOLDER_ID` (thư mục Drive), `FIREBASE_PROJECT`, `FIREBASE_API_KEY`, `ADMIN_EMAIL`, `SITE_ORIGIN`, `SITE_URL` |
| `upload-config.js` | `UPLOAD_URL` = địa chỉ Web app sau khi Deploy Apps Script |
| `push-config.js` | `VAPID_KEY` (Firebase → Cloud Messaging → Web Push certificates) |
| `goong-config.js` | 2 khóa Goong (bỏ trống = dùng bản đồ miễn phí OpenStreetMap) |
| `index.html` | Số Zalo nổi (`zalo.me/0900000000`) |
| `app.js` | Danh sách khu vực `AREAS` (thị trấn Hưng Hóa + 19 xã của huyện Tam Nông, theo địa giới trước sáp nhập), số hotline mặc định |
| `sitemap.xml`, `robots.txt`, `manifest.json`, `index.html` | Tên miền `tamnongangi.com` (đang là giữ chỗ) và email `phuninhfood@gmail.com` (giữ chỗ) |

Thứ tự làm: Firebase (Auth Email/Password + Firestore) → dán `firestore.rules` → Apps Script (`google-apps-script.gs` + `appsscript.json`) → điền các file cấu hình → đưa lên GitHub Pages → đăng ký tài khoản, vào Firebase đổi `role` của bạn thành `admin`. Chi tiết từng bước xem `HUONG-DAN.md`.

Email đăng nhập nội bộ của khách có dạng `SĐT@phuninhfood.app` (đã đổi từ `@lamthaoangi.app`), nên tài khoản Lâm Thao không dùng chung được.
