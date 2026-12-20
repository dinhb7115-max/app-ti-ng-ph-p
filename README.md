# 🇫🇷 Français Quotidien

Web app (PWA) luyện tiếng Pháp mỗi ngày: nghe · nói · đọc · viết, thư viện tài liệu cá nhân và bài kiểm tra trình độ B2–C2.

## Chạy trên GitHub Pages
1. Tạo repo mới trên GitHub (ví dụ `francais-quotidien`), đẩy toàn bộ file trong thư mục này lên nhánh `main`.
2. Vào **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
3. Sau 1–2 phút, app chạy tại `https://<tên-github>.github.io/francais-quotidien/`.

## Cài như app
- Android (Chrome): menu ⋮ → *Cài đặt ứng dụng* / *Thêm vào màn hình chính*
- iPhone (Safari): Chia sẻ → *Thêm vào MH chính*
- Máy tính (Chrome/Edge): biểu tượng cài đặt trên thanh địa chỉ

## Cấu trúc
- `index.html` – toàn bộ giao diện và logic
- `manifest.json` – thông tin app và icon
- `service-worker.js` – chạy offline (đổi `CACHE = "fq-v2"` mỗi khi cập nhật để người dùng nhận bản mới)
- `icons/` – icon 192 và 512

## Chỉnh nội dung
Các bài học nằm ở đầu phần `<script>` trong `index.html`: `LISTEN`, `SPEAK`, `READ`, `WRITE`, `TEST`. Thêm phần tử vào các mảng này để có thêm bài.
