# Nạp tiền ví & Hoa hồng đơn hàng (cập nhật 09/12/2026)

## 1. Nạp / trừ tiền vào ví quán và ví tài xế (Admin)
- Admin → tab **🏪 Ví quán** hoặc **👛 Ví tài xế** → thẻ **"Nạp / trừ tiền ví"**.
- Chọn quán / tài xế, nhập số tiền (tối thiểu 1.000đ), ghi chú (người nhận thấy được) rồi bấm **➕ Nạp tiền** hoặc **➖ Trừ tiền**.
- Giao dịch lưu ở Firestore `walletTx`. Bấm **Xóa** ở lịch sử để hoàn tác nhầm lẫn.
- Quán / tài xế thấy số dư mới và dòng "Admin nạp tiền / Admin trừ tiền" trong **Lịch sử biến động ví**.

## 2. Hoa hồng % mỗi đơn, trừ thẳng vào ví quán
- **Cắt đồng loạt:** Admin → tab **Ví quán** → thẻ **"Hoa hồng chung cho TẤT CẢ quán"** → nhập % (0–50) → Lưu. Áp cho mọi quán, không cần sửa từng quán.
- **Mức riêng (tuỳ chọn):** Cửa hàng → Sửa quán → ô **"Hoa hồng riêng"**. Để trống = dùng mức chung; nhập 0 = miễn hoa hồng cho quán đó; nhập số khác = mức riêng.
- Chỉ Admin sửa được, quán không tự đổi.
- Khi khách đặt, đơn lưu `commission` (số tiền) và `commissionPct`. Hoa hồng = % × (tiền món − giảm giá + phần Admin tài trợ), chưa tính phí ship.
- Đơn **giao thành công** mới bị trừ vào ví quán. Đơn hủy thì không trừ. Đơn cũ (chưa có `commission`) không bị trừ.
- Số dư ví quán = tiền Admin tài trợ + tiền Admin nạp − tiền Admin trừ − hoa hồng − tiền đã rút / đang chờ. Có thể **âm**; quán chỉ rút được khi số dư ≥ 200.000đ.
- Firestore Rules kiểm tra hoa hồng đúng với % Admin đặt (sai số ≤ 1đ), khách không tự bớt được.

## 3. Cách cập nhật
1. **Firebase → Firestore → Rules**: dán toàn bộ `firestore.rules` mới → Publish.
2. **Apps Script**: dán `google-apps-script.gs` mới → Deploy → Manage deployments → Edit → New version. Script tự thêm 2 cột `commission`, `commissionPct` vào cuối tab DonHang.
3. Đẩy toàn bộ file website lên hosting (đã đổi số phiên bản `?v=20261209a` để trình duyệt tải bản mới).
4. Admin vào Ví quán → **Tải lại** để lấy dữ liệu đơn từ Google Sheet.

> Lưu ý: nên làm bước 1 và 3 gần nhau. Trình duyệt khách còn giữ bản web cũ sẽ không gửi `commission`, và đơn đặt ở quán đang bị cắt hoa hồng sẽ bị Rules từ chối cho đến khi họ tải lại trang.
