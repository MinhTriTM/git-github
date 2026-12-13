# Web Thực Hành Git & GitHub

Trang học Git/GitHub bằng thực hành, chạy tại https://davucinst.me/git-github/ — slide báo cáo 86 trang tại https://davucinst.me/git-github/slides.html

Tác giả: Đoàn Minh Trí — Lê Tuấn Kiệt (14/12/2026).

## Nội dung

- **Lộ trình thật**: 13 nhiệm vụ từ `git init` tới Fork → Pull Request. Mỗi nhiệm vụ làm hai lần: thử an toàn trên web (terminal mô phỏng, Pull Request mô phỏng, bài tập conflict) rồi làm lại trên Git/GitHub thật, tick đủ 3 tiêu chí kiểm tra.
- **Bài tập**: 100 bài theo phần, làm theo lượt hoặc tìm kiếm/lọc theo trạng thái, đánh dấu từng bước, ghi chú riêng.
- **Luyện lệnh**: 300 câu gõ lệnh trong terminal mô phỏng, chấm linh hoạt, có gợi ý và giải thích.
- **Trắc nghiệm**: 600 câu, đáp án xáo trộn, phím 1–4 chọn nhanh.
- **Ôn câu sai**: tự gom câu luyện lệnh chưa đúng và trắc nghiệm hay sai để ôn đúng chỗ yếu.
- **Thi thử**: 20 câu trong 15 phút, không hiện đáp án tới khi nộp, hết giờ tự nộp.
- **Thành tích**: 12 mốc theo lộ trình, bài tập, luyện lệnh và trắc nghiệm.
- **Tra cứu nhanh**: tìm kiếm và chép một chạm 16 nhóm lệnh cấu hình/SSH, nhánh, hoàn tác, Fork và xử lý lỗi thường gặp.
- **Slide báo cáo** (`slides.html`): 86 slide 16:10, phím `G` bản đồ slide, `N` ghi chú, `F` toàn màn hình, `Ctrl + P` xuất PDF. Lời thoại tại `docs/Git-GitHub-Loi-thoai-14-12-2026.md`.
- Ngân hàng đúng **1.000 mục** trong `assets/practice-data.json` (91 bài tập + 9 bài phụ lục + 300 luyện lệnh + 600 trắc nghiệm). Tiến độ lưu trong localStorage của trình duyệt, xuất/nhập bằng file JSON.

## Hướng dẫn giáo viên

1. Cho lớp làm Lộ trình thật theo thứ tự; mỗi nhiệm vụ tick đủ 3 tiêu chí mới qua nhiệm vụ sau.
2. Bài tập theo lượt 5 bài/tuần; luyện lệnh 10 câu đầu giờ; thi thử 20 câu 15 phút để kiểm tra nhanh.
3. Thu tiến độ: học viên bấm **Xuất tiến độ (JSON)** ở Dashboard và nộp file; giáo viên nhập file để xem Dashboard của từng em.
4. Phím tắt: mũi tên trái/phải chuyển tab, phím 1–4 chọn đáp án trắc nghiệm, Enter chấm luyện lệnh.

## Cấu trúc repo

- `index.html` — toàn bộ giao diện và logic web thực hành, không cần build.
- `slides.html` — bộ slide báo cáo 86 trang.
- `assets/practice-data.json` — ngân hàng 1.000 mục; sửa câu hỏi chỉ cần sửa file này. Lưu ý: tiến độ khóa theo vị trí mục trong mảng, không chèn/xóa/sắp xếp lại mục đã phát hành.
- `docs/` — lời thoại và kịch bản báo cáo. `.github/` — workflow triển khai Pages, mẫu Issue/Pull Request.

## Chạy cục bộ

```bash
git clone https://github.com/MinhTriTM/git-github.git
cd git-github
python3 -m http.server 8000
```

Mở `http://localhost:8000` (web thực hành) hoặc `http://localhost:8000/slides.html` (slide).

## Đóng góp

Fork repo, tạo nhánh `feat/...` hoặc `fix/...`, commit theo Conventional Commits, mở Pull Request về `main` theo mẫu có sẵn. Không commit secret; giữ ngân hàng đúng 1.000 mục và không sắp xếp lại mục đã phát hành.

## Giấy phép

MIT — xem [LICENSE](LICENSE).

<!-- kich hoat lai trien khai Pages sau loi deploy tam thoi 14/12/2026 -->
