# Web Thực Hành Git & GitHub

Trang học Git/GitHub bằng thực hành, chạy tại https://davucinst.me/git-github/

## Nội dung

- **Lộ trình thật**: 13 nhiệm vụ từ `git init` tới Fork → Pull Request. Mỗi nhiệm vụ làm hai lần: thử an toàn trên web (terminal mô phỏng, Pull Request mô phỏng, bài tập conflict) rồi làm lại trên Git/GitHub thật, tick đủ 3 tiêu chí kiểm tra.
- **Bài tập**: 100 bài theo phần, làm theo lượt hoặc tìm kiếm/lọc theo trạng thái, đánh dấu từng bước, ghi chú riêng.
- **Luyện lệnh**: 300 câu gõ lệnh trong terminal mô phỏng, chấm linh hoạt, có gợi ý và giải thích.
- **Trắc nghiệm**: 600 câu, đáp án xáo trộn, phím 1–4 chọn nhanh.
- **Ôn câu sai**: tự gom câu luyện lệnh chưa đúng và trắc nghiệm hay sai để ôn đúng chỗ yếu.
- **Thi thử**: 20 câu trong 15 phút, không hiện đáp án tới khi nộp, hết giờ tự nộp.
- **Thành tích**: 12 mốc theo lộ trình, bài tập, luyện lệnh và trắc nghiệm.
- Ngân hàng đúng **1.000 mục** trong `assets/practice-data.json` (91 bài tập + 9 bài phụ lục + 300 luyện lệnh + 600 trắc nghiệm). Tiến độ lưu trong localStorage của trình duyệt, xuất/nhập bằng file JSON.

## Hướng dẫn giáo viên

1. Cho lớp làm Lộ trình thật theo thứ tự; mỗi nhiệm vụ tick đủ 3 tiêu chí mới qua nhiệm vụ sau.
2. Bài tập theo lượt 5 bài/tuần; luyện lệnh 10 câu đầu giờ; thi thử 20 câu 15 phút để kiểm tra nhanh.
3. Thu tiến độ: học viên bấm **Xuất tiến độ (JSON)** ở Dashboard và nộp file; giáo viên nhập file để xem Dashboard của từng em.
4. Phím tắt: mũi tên trái/phải chuyển tab, phím 1–4 chọn đáp án trắc nghiệm, Enter chấm luyện lệnh.

## Cấu trúc repo

- `index.html` — toàn bộ giao diện và logic, không cần build.
- `assets/practice-data.json` — ngân hàng 1.000 mục; sửa câu hỏi chỉ cần sửa file này. Lưu ý: tiến độ khóa theo vị trí mục trong mảng, không chèn/xóa/sắp xếp lại mục đã phát hành.
