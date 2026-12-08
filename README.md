# Tam Nông Ăn Gì ? – Website đặt đồ ăn

Website tĩnh (HTML + CSS + JavaScript thuần, không cần build), chạy trên GitHub Pages. Dữ liệu thật bằng Firebase (Auth + Firestore), ảnh lưu Google Drive, báo đơn qua Gmail + Zalo Bot bằng Google Apps Script.

Đây là bản sao đầy đủ chức năng của "Lâm Thao Ăn Gì?", đổi sang thương hiệu **Tam Nông Ăn Gì ?**, giao diện đỏ cam #E23E1E.
**Bản này chưa gắn với bất kỳ Firebase / Google Drive / Zalo nào.** Làm theo `CAI-DAT-TAM-NONG.md` để nối hệ thống riêng. Khi chưa điền `firebase-config.js`, web tự chạy chế độ DEMO với dữ liệu mẫu.

## Cấu trúc
- `index.html`, `app.js`, `style.css` – website khách hàng (Trang chủ, Tìm kiếm, Đơn hàng, Ưu đãi, Tôi; Giao hàng, Mua hộ).
- `quanly.html` + `quanly.js`, `panel.js`, `admin.js`, `seller.js`, `shipper.js`, `panel.css` – cổng quản lý chung (Admin / Nhà bán hàng / Shipper).
- `fb.js`, `firebase-config.js`, `upload-config.js`, `goong-config.js`, `push-config.js` – cấu hình và lớp dữ liệu.
- `firestore.rules` – luật bảo mật (dán vào Firebase Console → Firestore → Rules → Publish).
- `google-apps-script.gs` + `appsscript.json` – dán vào script.google.com.
- `manifest.json`, `icon-*.png` – cài lên màn hình chính điện thoại (PWA).
- Hướng dẫn chi tiết: `HUONG-DAN.md`. Việc cần làm trước khi mở bán: `KIEM-TRA-TRUOC-KHI-MO.md`.

## Đưa lên GitHub Pages
Settings → Pages → Deploy from a branch → `main` / root. Nếu dùng tên miền riêng, tạo file `CNAME` chứa tên miền.

## Cập nhật
Sửa file xong, đổi số phiên bản `?v=...` trong các file (tìm/thay toàn bộ) để trình duyệt tải bản mới.
