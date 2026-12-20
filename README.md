# Polyglot Daily (PWA)

Luyện Pháp / Anh / Trung / Việt. Giao diện và phần giải thích đổi được giữa Việt, Pháp, Anh, Trung.
HTML/CSS/JS thuần, không cần build.

## Đưa lên GitHub Pages
1. Tạo repo, upload toàn bộ file trong thư mục này lên nhánh `main`.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Mở `https://<tên-github>.github.io/<tên-repo>/`.

## Chỉnh nội dung (đầu phần <script> trong index.html)
- `Q`: câu ngữ pháp (ngôn ngữ, câu có ___, [đáp án đúng, sai, sai], mã quy tắc, [mã từ vựng])
- `R`: giải thích quy tắc theo 4 ngôn ngữ [vi, en, fr, zh]
- `C`: từ vựng [fr, en, zh, pinyin, vi]
- `SM`: bài báo mẫu và 1 câu hỏi cho mỗi ngôn ngữ
- Tiếng Trung: viết `chữ|pinyin` cách nhau bằng dấu cách để hiện pinyin phía trên chữ Hán.
- Mỗi lần cập nhật, đổi `pd-v1` thành `pd-v2`… trong `service-worker.js`.
