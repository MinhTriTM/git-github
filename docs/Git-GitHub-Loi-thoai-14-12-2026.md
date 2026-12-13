# Giáo trình & Lời thoại báo cáo nâng cấp: Hướng dẫn Git và GitHub (30 · 60 · 120 phút)

**Người báo cáo:** Đoàn Minh Trí — Lê Tuấn Kiệt · **Ngày báo cáo:** 14/12/2026
**Web thực hành (Lớp 1):** `davucinst.me/git-github` (1.000 mục: bài tập, luyện lệnh, trắc nghiệm)
**Cấu trúc bản nâng cấp (74 slide):** Hợp nhất trọn vẹn bộ báo cáo gốc (Lịch sử BitKeeper 2005, 5 nền tảng Git, Scion của Anthropic 13/10/2026, Phụ lục A–I), bổ sung kiến thức chuyên sâu A–Z (Git Internals `.git/objects`, Config 3 cấp, Undo/Rollback, 3 Workflows, 3 kiểu Merge PR, Conventional Commits, SemVer, SSH `ed25519`) và **lộ trình thực hành 2 lớp cho cả lớp học** (Web Demo → 4 bài Lab thật trên máy Local & GitHub cá nhân).

## 1. Phân bổ thời gian linh hoạt (30 · 60 · 120 phút)

| Chặng | Nội dung chính | Bản 30 phút (Báo cáo ngắn) | Bản 60 phút (Buổi dạy chuẩn) | Bản 120 phút (Workshop thực chiến) |
| :--- | :--- | :--- | :--- | :--- |
| **Mở đầu** | Nỗi đau phiên bản, lộ trình & lịch sử BitKeeper → Git (2005) | 3 phút | 5 phút | 8 phút |
| **Phần 1: Lý thuyết** | Git Internals, 4 vùng, Config, Lệnh cốt lõi, Branch, Merge/Rebase, Undo, Remote, GitHub/PR/CI/Workflows/Bảo mật, Conflict | 8 phút | 14 phút | 24 phút |
| **Phần 2: Web Demo (Lớp 1)** | Thực hành trực quan trên `davucinst.me/git-github` (1.000 mục) — làm mẫu + thử thách cả lớp | 6 phút | 12 phút | 22 phút |
| **Giải lao** | Nghỉ giữa giờ (chỉ áp dụng bản 120 phút) | — | — | 8 phút |
| **Phần 3: Thực hành thật (Lớp 2)** | Lab 1 (Cá nhân + `.gitignore`) → Lab 2 (Branch & PR) → Lab 3 (Nhóm & Conflict) → Lab 4 (Fork & PR Repo lớp) | 10 phút (Demo) | 22 phút (Lab 1–2) | 45 phút (Lab 1–4) |
| **Phần 4: Mở rộng & Tổng kết** | 5 nền tảng Git, Scion (Anthropic), 6 lỗi phòng máy, Phụ lục A–I & Q&A | 3 phút | 7 phút | 13 phút |

**Phím tắt trên file slide HTML mới:**
- `←` / `→` / `Space`: Chuyển slide
- `G`: Mở **Bản đồ toàn bộ 74 slide** để nhảy tức thì tới đúng phần hoặc phụ lục khi Q&A
- `T`: Bật / tạm dừng **Đồng hồ đếm giờ** góc trên phải (nhấn đúp để reset về `00:00`)
- `N`: Hiện / ẩn **Lời thoại người nói**
- `F`: Toàn màn hình

## 2. Kịch bản lời thoại chi tiết — Phần 1: Lý thuyết từ gốc đến nâng cao

### Mở đầu: Nỗi đau quản lý phiên bản (1:15)
*(Slide bìa & Slide nỗi đau. Chào thầy/cô và các bạn.)*

Em kính chào thầy/cô và các bạn. Nhóm em gồm Đoàn Minh Trí và Lê Tuấn Kiệt. Hôm nay nhóm em xin trình bày và hướng dẫn thực hành chủ đề **"Git và GitHub"** — hai công cụ gần như mọi lập trình viên đều dùng hằng ngày, nhưng sinh viên thường chỉ biết khi đã… mất code một lần.

Bắt đầu bằng cảnh rất quen khi làm bài tập nhóm: trong thư mục có `baocao.docx`, `baocao_final.docx`, `baocao_final_v2.docx`, rồi `baocao_final_v2_sua_lan_cuoi_THAT.docx`. Ba bạn cùng sửa một file, gửi qua Zalo, người này ghi đè mất phần của người kia, và cuối cùng không ai chắc bản nào mới nhất. Với code còn tệ hơn: sửa một chỗ, chương trình hết chạy, mà không nhớ đã sửa gì để quay lại.

Đó là bài toán **quản lý phiên bản**: ghi lại mọi thay đổi, biết ai sửa gì, khi nào, và quay lui được khi cần. Hôm nay chúng ta đi qua đúng 3 chặng: **hiểu bản chất lý thuyết → luyện an toàn trên web thực hành `davucinst.me/git-github` → làm thật trên máy Local và tài khoản GitHub của chính các bạn**.

### Lịch sử: BitKeeper mất quyền dùng → Linus tạo Git (2005) (1:15)
*(Slide dòng thời gian BitKeeper → Git.)*

Từ năm 2002, cộng đồng phát triển nhân Linux dùng **BitKeeper** — một hệ quản lý phiên bản phân tán thương mại của BitMover — theo giấy phép miễn phí có điều kiện. Tháng 4/2005, sau khi Andrew Tridgell dịch ngược giao thức của BitKeeper để tạo công cụ tương tác mã nguồn mở, BitMover chấm dứt quyền dùng miễn phí của cộng đồng Linux.

Các hệ mã nguồn mở lúc đó như CVS hay Subversion đều tập trung trên một máy chủ, quá chậm cho hàng nghìn lập trình viên đóng góp cho nhân Linux. Linus Torvalds quyết định tự viết công cụ mới với 4 tiêu chí: **tốc độ cực nhanh**, **phân tán hoàn toàn**, **an toàn dữ liệu bằng mã băm SHA-1**, và **mã nguồn mở hoàn toàn**. Chỉ khoảng 10 ngày sau, Git đã tự quản lý chính mã nguồn của nó; đến tháng 6/2005, Git phát hành nhân Linux 2.6.12.

### Git là gì, Snapshot & Kiến trúc lõi `.git/objects` (2:30)
*(Slide Git là gì → Slide Snapshot → Slide Kiến trúc lõi `.git/objects`.)*

- **Phân tán (DVCS):** Mỗi máy tính chứa trọn 100% lịch sử dự án trong thư mục ẩn `.git`. Mất mạng vẫn commit, tạo nhánh, xem lịch sử tức thì.
- **Lưu Snapshot, không lưu Diff:** Mỗi commit chụp ảnh trạng thái toàn bộ dự án; file không đổi chỉ trỏ lại bản cũ cho tiết kiệm.
- **4 đối tượng lõi bên trong `.git/objects`:**
  1. **Blob:** Nội dung thuần của 1 file (không lưu tên file).
  2. **Tree:** Tương đương thư mục, lưu danh sách tên file/thư mục con và trỏ tới các Blob hoặc Tree khác.
  3. **Commit:** Chứa con trỏ tới Tree gốc, mã commit cha (parent), tác giả, thời gian và commit message.
  4. **Tag:** Nhãn cố định gắn vào một commit phát hành (ví dụ `v1.0.0`).
- **SHA-1 & `HEAD`:** Mọi đối tượng được băm bằng SHA-1 (40 ký tự hex) — đổi 1 dấu cách là đổi toàn bộ mã băm, chống sửa lén lịch sử. Con trỏ `HEAD` cho biết bạn đang đứng ở nhánh nào; nếu `checkout` thẳng vào mã hash cũ thay vì tên nhánh, bạn sẽ vào trạng thái **Detached HEAD** (nếu commit ở đây cần tạo nhánh mới kẻo thất lạc).

### Bốn khu vực làm việc & Cấu hình 3 cấp độ (2:00)
*(Slide Ba vùng → Slide Cấu hình 3 cấp.)*

- **Working Directory (bàn làm việc)** → `git add` → **Staging Area (khay giấy tờ chọn lọc)** → `git commit` → **Local Repository `.git` (tủ hồ sơ trên máy)** → `git push` → **Remote Repository (kho tổng GitHub)**.
- **3 cấp cấu hình ưu tiên tăng dần:** `--system` (toàn máy) < `--global` (`~/.gitconfig`, user hiện tại) < `--local` (`.git/config`, riêng repo này).
- Lưu ý cấu hình `core.autocrlf` (`true` trên Windows, `input` trên macOS/Linux) để chống lỗi lệch ký tự xuống dòng CRLF/LF khi làm nhóm đa hệ điều hành, và tạo `alias` như `git lg` cho gọn tay.

### Lệnh cốt lõi, Branch, Merge, Rebase & Quay lui an toàn (3:30)
*(Slide Lệnh cốt lõi → Branch → Merge & Rebase → Bảng Undo/Rollback.)*

- **Bộ lệnh 90% thời gian:** `git init`, `git status` (gõ nhiều nhất), `git diff` / `git diff --staged`, `git add .` (hoặc `git add -p` chọn từng đoạn nhỏ), `git commit -m "..."` (`--amend` sửa commit gần nhất chưa push), `git log --oneline --graph`.
- **Branch:** Nhánh chỉ là con trỏ trỏ tới 1 commit nên tạo gần như tức thì. Quy tắc: `main` luôn ổn định; làm tính năng/sửa lỗi thì tách nhánh (`git switch -c feature/...`).
- **Merge vs. Rebase:**
  - `merge`: giữ đúng sự thật hai nhánh làm song song (Fast-forward hoặc 3-way merge commit). An toàn cho nhánh chung.
  - `rebase`: nhấc commit của mình đặt lên đầu nhánh đích cho lịch sử thẳng đẹp, nhưng **viết lại mã hash**. **Quy tắc vàng:** chỉ rebase nhánh cá nhân chưa chia sẻ; tuyệt đối không rebase nhánh chung đã push.
- **Bảng quay lui (Undo / Rollback):**
  - Chưa commit: `git restore <file>` (bỏ sửa ở Working) · `git restore --staged <file>` (rút khỏi Staging).
  - Đã commit ở Local (chưa push): `git reset --soft` (giữ ở Staging) · `--mixed` (giữ ở Working) · `--hard` (xóa sạch).
  - **Đã push lên GitHub:** Tuyệt đối chỉ dùng `git revert <hash>` (tạo commit mới đảo ngược an toàn).
  - **Phao cứu sinh `git reflog`:** Lỡ `reset --hard` mất commit, chạy `git reflog` tìm hash cũ và tạo nhánh cứu lại 100%.

### Remote, GitHub, PR, CI/CD, 3 Workflows & Bảo mật chuyên sâu (4:00)
*(Slide Remote → GitHub → PR → CI Actions → GitHub Flow → 3 Workflows & 3 Merge PR → Conventional Commits & SSH → Conflict.)*

- **Remote:** `git clone` (tải lần đầu), `git fetch` (tải về xem trước chưa gộp), `git pull` (`fetch` + `merge`), `git push -u origin <nhanh>`, `git push --force-with-lease` (an toàn hơn `--force`).
- **Git vs. GitHub:** Git là công cụ trên máy (offline); GitHub là nền tảng cộng tác trên mạng (Remote + PR + Review + Issues/Projects + Actions CI/CD + Pages + Releases + Codespaces).
- **3 kiểu Merge PR trên GitHub:** Create a merge commit · **Squash and merge** (nén nhiều commit lặt vặt thành 1 commit sạch trên `main`, rất được ưa chuộng) · Rebase and merge.
- **3 mô hình nhánh:** **GitHub Flow** (đơn giản nhất — khuyên dùng cho sinh viên & web app) · **Git Flow** (`main`/`develop`/`release`/`hotfix` — hợp phần mềm đóng gói) · **Trunk-Based Development** (nhánh cực ngắn + Feature Flags — chuẩn Big Tech).
- **Chuẩn chuyên nghiệp:**
  - **Conventional Commits:** `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`.
  - **Semantic Versioning (`MAJOR.MINOR.PATCH`):** ví dụ `v2.4.1`.
  - **Xác thực:** HTTPS (Git Credential Manager / PAT) cho người mới; **SSH Key `ed25519`** (`ssh-keygen -t ed25519`) cho chuyên nghiệp; **Verified Commits**, **Secret Scanning**, **Dependabot**, **Branch Protection**.
- **Conflict:** Xảy ra khi 2 người sửa cùng 1 dòng trên cùng 1 file. Git đánh dấu `<<<<<<<`, `=======`, `>>>>>>>` để hỏi ý kiến con người — đọc, chọn/kết hợp, xóa marker, `git add`, `git commit`.

## 3. Kịch bản Thực hành Lớp 1 — Web Demo `davucinst.me/git-github` (12–22 phút)

*(Slide Thực hành Lớp 1. Chiếu URL/QR của `davucinst.me/git-github` lên màn hình.)*

**Mục tiêu:** Cả lớp luyện an toàn trên ngân hàng **1.000 mục** (bài tập, luyện lệnh, trắc nghiệm), xóa nỗi sợ terminal trước khi gõ lệnh thật.

1. **Người dạy thao tác mẫu (5–8 phút):**
   - Mở `davucinst.me/git-github` trên màn chiếu.
   - Làm mẫu 3 câu tiêu biểu: vòng lặp `add → commit`, tạo/chuyển nhánh `git switch -c`, và câu phân biệt `fetch/pull` hoặc `reset/revert`.
   - Nhấn mạnh: làm sai trên web hệ thống báo ngay và không làm hỏng dự án của ai.
2. **Thử thách cả lớp (7–14 phút):**
   - **Level 1 (5 phút — bắt buộc):** Cả lớp tự làm 10 câu luyện lệnh cơ bản (`init`, `status`, `add`, `commit`, `push`).
   - **Level 2 (5–7 phút — nâng cao):** Làm bộ bài tập nhánh, `merge`, `stash` và nhận diện tình huống conflict.
   - **Tương tác:** Hỏi lớp *"Bạn nào đạt 10/10 nhanh nhất?"*, mời 1–2 bạn chia sẻ mẹo nhớ lệnh.
3. **Câu chuyển ý sang Lớp 2:**
   *"Các bạn đã quen tay trên sân tập. Bây giờ mời cả lớp mở Git Bash hoặc VS Code lên — chúng ta bước vào sân thi đấu thật trên máy Local và tài khoản GitHub của chính các bạn!"*

## 4. Kịch bản Thực hành Lớp 2 — 4 Bài Lab thật trên Local & GitHub (22–45 phút)

*Nguyên tắc dẫn lớp:* Bạn gõ 1 lệnh trên màn chiếu → giải thích 1 câu → đợi 30 giây cho cả lớp gõ theo → kiểm tra có ai giơ tay báo lỗi rồi mới đi tiếp.

### Lab 1: Thiết lập, Tạo Repo GitHub, Clone, `.gitignore` & Push đầu tiên (12–15 phút)
1. **Cấu hình lần đầu trên máy Local:**
   ```bash
   git --version
   git config --global user.name "Nguyen Van A"
   git config --global user.email "nguyenvana@gmail.com"
   ```
2. **Tạo Repo trên GitHub cá nhân:**
   - Vào `github.com` → `+` → **New repository** → tên `git-workshop-2026` → **Public** → **Tick "Add a README file"** → **Create repository**.
   - Bấm nút xanh **Code** → Copy link **HTTPS**.
3. **Clone về máy & mở VS Code:**
   ```bash
   cd Desktop
   git clone https://github.com/<username>/git-workshop-2026.git
   cd git-workshop-2026
   code .
   ```
4. **Thực hành `.gitignore` + Push đầu tiên:**
   - Tạo file `.gitignore` ghi 2 dòng: `.env` và `*.log`.
   - Tạo file `secret.env` (giả lập file chứa mật khẩu) và file `index.html` (ghi Họ tên, MSSV, lớp).
   - Chạy `git status` → chỉ cho cả lớp thấy `secret.env` đã biến mất hoàn toàn nhờ `.gitignore`.
   - Đẩy lên GitHub:
     ```bash
     git add .
     git commit -m "feat: khoi tao trang gioi thieu va gitignore"
     git push origin main
     ```
   - *(Lần đầu push trên Windows: chọn **Sign in with your browser** → **Authorize**).*
   - Cả lớp F5 trên GitHub thấy `index.html` đã lên mạng còn `secret.env` thì không!

### Lab 2: Làm việc với Branch & Pull Request cá nhân (8–10 phút)
```bash
git switch -c feature/them-ky-nang
```
- Mở `index.html`, thêm mục "Kỹ năng lập trình", lưu lại (`Ctrl + S`).
- Chạy `git diff` xem dòng xanh vừa thêm, rồi đẩy nhánh lên GitHub:
  ```bash
  git add .
  git commit -m "feat: bo sung muc ky nang"
  git push -u origin feature/them-ky-nang
  ```
- Lên GitHub bấm **Compare & pull request** → **Create pull request** → xem tab **Files changed** → bấm **Squash and merge** (hoặc Merge) → **Confirm** → **Delete branch**.
- Quay lại Local đồng bộ nhánh `main`:
  ```bash
  git switch main
  git pull origin main
  git log --oneline --graph
  ```

### Lab 3: Ghép cặp làm nhóm & Tự tay giải quyết Merge Conflict thật (15–18 phút — Bản 90–120 phút)
1. **Ghép cặp 2 bạn ngồi cạnh nhau (A và B):**
   - Bạn A vào repo `git-workshop-2026` → **Settings** → **Collaborators** → **Add people** → mời username của bạn B.
   - Bạn B bấm **Accept invitation**, sau đó `git clone` repo của A về một thư mục khác trên máy B.
2. **Cố tình tạo Conflict trên dòng 1 của `README.md`:**
   - **Bạn A:** `git switch -c feature/a` → sửa **dòng 1** `README.md` thành `# Du an cua A` → `add` → `commit` → `push` → mở PR và **Merge ngay vào `main`**.
   - **Bạn B (chưa pull code của A):** `git switch -c feature/b` → sửa **đúng dòng 1** `README.md` thành `# Du an cua B` → `add` → `commit` → `push`.
3. **Gỡ Conflict trong VS Code:**
   - Trên máy bạn B chạy:
     ```bash
     git switch main
     git pull origin main
     git switch feature/b
     git merge main
     ```
   - Terminal báo `CONFLICT (content): Merge conflict in README.md`.
   - Mở `README.md` trong VS Code, bấm **Accept Both Changes** (hoặc tự sửa thành `# Du an cua A va B` và xóa các dấu `<<<<<<<`, `=======`, `>>>>>>>`).
   - Lưu file và chốt:
     ```bash
     git add README.md
     git commit -m "fix: giai quyet conflict README"
     git push origin feature/b
     ```
   - Lên GitHub thấy PR của B chuyển xanh **Able to merge** → bấm Merge thành công!

### Lab 4: Fork & Pull Request vào Repo điểm danh chung của lớp (10–15 phút — Bản 90–120 phút)
1. Bạn chiếu link repo chung đã chuẩn bị sẵn (ví dụ `lop-cntt-git-workshop`).
2. Cả lớp bấm **Fork** ở góc phải trên để nhân bản về tài khoản GitHub cá nhân.
3. Mỗi bạn `git clone` bản Fork của mình → vào thư mục `danh-sach/` tạo file `<MSSV>_<HoTen>.md` ghi lời nhắn cho lớp.
4. `git add .` → `git commit -m "docs: diem danh <HoTen>"` → `git push origin main`.
5. Lên repo Fork trên GitHub bấm **Contribute** → **Open pull request** gửi về repo gốc của bạn.
6. Bạn chiếu tab **Pull requests** trên màn chiếu và bấm **Merge** trực tiếp từng PR — cả lớp thấy tên mình hiện lên kho chung!

### Bảng cứu hộ 6 lỗi phòng máy sinh viên hay gặp nhất

| Lỗi | Nguyên nhân | Cách xử lý trong 10 giây |
| :--- | :--- | :--- |
| `git: command not found` | Cài Git lúc VS Code đang mở | Đóng hẳn VS Code mở lại hoặc dùng **Git Bash** |
| `not a git repository` | Đứng ở thư mục ngoài (vd Desktop) | Gõ `cd <ten-repo>` để vào đúng thư mục dự án |
| `Author identity unknown` | Chưa chạy `git config` | Chạy lại `git config --global user.name` và `user.email` |
| `Permission denied (403)` | Chưa Accept lời mời hoặc lưu nhầm tài khoản cũ | Accept mời Collaborator; xóa credential cũ trong Windows Credential Manager |
| `rejected (non-fast-forward)` | GitHub có commit mới hơn máy local | Chạy `git pull origin main` trước khi `git push` |
| Kẹt màn hình **Vim** | Gõ `git commit` quên `-m` | Bấm `Esc` → gõ `:wq` → nhấn `Enter` |

## 5. Phần 5 nền tảng Git, Scion (Anthropic) & Phụ lục A–I (5–10 phút)

### 5 nền tảng Git (Giữ nguyên nội dung gốc)
- **GitHub (Microsoft):** Cộng đồng mã nguồn mở lớn nhất, Actions, Copilot, hồ sơ tuyển dụng — lựa chọn mặc định cho sinh viên.
- **GitLab:** DevOps trọn gói, bản **self-managed** tự host mạnh — hợp doanh nghiệp kiểm soát dữ liệu (dùng *Merge Request*).
- **Azure DevOps (Microsoft):** 5 module (Boards, Repos, Pipelines, Test Plans, Artifacts) — hợp hệ .NET/Azure.
- **Bitbucket (Atlassian):** Tích hợp chặt Jira/Confluence — hợp đội sống trong hệ Atlassian.
- **Gitea:** Mã nguồn mở MIT viết bằng Go, siêu nhẹ, tự host — hợp trường học, phòng lab, nội bộ chi phí thấp.
- **Điểm chung cốt lõi:** Cả 5 đều dùng chung **lõi Git** — học lệnh ở một nơi, dùng được ở mọi nơi.

### Scion của Anthropic (13/10/2026) — Kỷ nguyên AI Agent
- **Bối cảnh:** Khi hàng loạt AI agent cùng viết code, tạo nhánh và merge song song vượt xa tốc độ con người, khâu merge và checkout trên hạ tầng truyền thống trở thành nút thắt.
- **Số liệu (nói rõ: do Anthropic tự công bố, chưa kiểm chứng độc lập):** Hơn **30.000 lượt merge/ngày**, giảm khoảng **200× tài nguyên**, checkout nhanh khoảng **100×**; xây bởi **7 kỹ sư trong 5 tháng** có Claude hỗ trợ, đi kèm hệ **Antique**.
- **Hiểu trung thực:** Scion là hệ nội bộ (**không phát hành**), **không thay thế Git** cho sinh viên/lập trình viên. Bài học là về kiến trúc tương lai khi AI agent trở thành người đóng góp code chính.

### Phụ lục A–I (Bản đồ toàn bộ tính năng — mở nhanh bằng phím `G`)
- **Phụ lục A:** Git cốt lõi hằng ngày (`init`, `clone`, `add`, `commit`, `status`, `log`, `diff`, `show`, `branch`, `switch`, `merge`, `remote`, `fetch/pull/push`).
- **Phụ lục B:** Git nâng cao 1 — lịch sử & gỡ rối (`rebase`, `cherry-pick`, `tag`, `stash`, `reset`, `revert`, `restore`, `reflog`, `bisect`, `blame`, `worktree`, `submodule/subtree`).
- **Phụ lục C:** Git nâng cao 2 — cấu hình & bảo trì (`hooks`, `.gitignore`, `.gitattributes`, `Git LFS`, `sparse-checkout`, `partial clone`, `signed commit`, `config`, `alias`, `clean`, `gc`, `fsck`, `patch/am/apply`, `archive/bundle`).
- **Phụ lục D–G:** GitHub cộng tác (`PR`, `Review`, `CODEOWNERS`, `Issues`, `Projects`, `Discussions`, `Wiki`), tự động hóa (`Actions`, `Artifacts`, `Cache`, `Environments`, `Secrets`, `Packages`, `Releases`, `Pages`, `Codespaces`, `Copilot`), bảo mật & quản trị (`Branch protection`, `Rulesets`, `Dependabot`, `CodeQL`, `Secret scanning`, `Organizations`, `SSO/SAML`), hệ sinh thái (`Gist`, `REST/GraphQL API`, `Webhooks`, `Marketplace`, `Sponsors`, `CLI gh`).
- **Phụ lục H–I:** Lộ trình học 2 lớp (`davucinst.me/git-github` → repo thật) & 4 đề xuất nâng cấp web (nói rõ là đề xuất chưa làm).

## 6. Bộ 16 câu hỏi Q&A dự phòng của thầy/cô và sinh viên

1. **Git khác GitHub thế nào?** Git là công cụ quản lý phiên bản phân tán chạy offline trên máy (Linus Torvalds, 2005); GitHub là nền tảng web xây trên Git, đóng vai trò remote và bổ sung PR, review, CI/CD, quản lý dự án.
2. **Merge khác Rebase thế nào? Khi nào dùng cái nào?** Merge giữ nguyên lịch sử song song bằng merge commit, an toàn cho nhánh chung. Rebase làm lịch sử thẳng nhưng đổi mã hash commit — chỉ dùng cho nhánh cá nhân chưa chia sẻ.
3. **Gặp conflict thì xử lý ra sao?** Mở file có dấu `<<<<<<<`, `=======`, `>>>>>>>`, chọn hoặc kết hợp nội dung đúng, xóa sạch marker, test lại, rồi `git add` và `git commit`. Rối quá thì `git merge --abort`.
4. **`.gitignore` là gì và lưu ý quan trọng nhất?** Khai báo các file rác/build/bí mật Git bỏ qua (`node_modules/`, `.env`). Chỉ có tác dụng với file **chưa từng commit**; đã lỡ commit rồi phải chạy `git rm --cached <file>`.
5. **Commit message tốt trông như thế nào?** Ngắn gọn, thể mệnh lệnh, dùng chuẩn Conventional Commits (`feat: ...`, `fix: ...`), một commit làm một việc rõ ràng, tránh viết `update` hay `sua loi`.
6. **GitHub, GitLab, Azure DevOps, Bitbucket, Gitea — chọn cái nào?** Sinh viên/mã nguồn mở → GitHub; doanh nghiệp tự host DevOps trọn gói → GitLab; hệ .NET/Azure → Azure DevOps; đội dùng Jira → Bitbucket; trường học/nội bộ nhẹ miễn phí → Gitea.
7. **Scion có "giết" Git không?** Không. Scion là hệ nội bộ không phát hành của Anthropic cho bài toán AI agent ở quy mô cực đoan. Git vẫn là chuẩn toàn ngành cho lập trình viên.
8. **Lỡ push file `.env` chứa API key lên GitHub Public rồi xóa ở commit sau đã an toàn chưa?** Chưa! Key vẫn nằm trong lịch sử commit cũ và bot quét trong vài giây. Phải **(1) thu hồi/đổi key ngay lập tức**, rồi **(2) dọn lịch sử bằng `git filter-repo`**.
9. **Repo Private và Public khi nào dùng?** Đồ án đang làm để Private; hoàn thiện xong và đã kiểm tra sạch secret/dữ liệu cá nhân mới cân nhắc mở Public làm portfolio.
10. **CI là gì?** Continuous Integration — tự động cài thư viện, build và chạy test mỗi khi có push/PR (trên GitHub dùng GitHub Actions viết bằng YAML trong `.github/workflows/`).
11. **`git pull` khác gì `git fetch`?** `fetch` chỉ tải dữ liệu mới về `.git` để xem trước, không đụng code hiện tại. `pull` = `fetch` + `merge` (hoặc `rebase`).
12. **Phân biệt `restore`, `reset` và `revert`?** `restore` bỏ sửa chưa commit; `reset` lùi nhánh và viết lại lịch sử (chỉ dùng local); `revert` tạo commit mới đảo ngược commit cũ (an toàn tuyệt đối khi đã push).
13. **3 kiểu Merge PR trên GitHub khác nhau thế nào?** Merge commit giữ hết lịch sử nhánh con; Squash and merge gộp toàn bộ PR thành 1 commit gọn trên `main`; Rebase and merge nối thẳng từng commit con lên `main`.
14. **Detached HEAD là gì và xử lý sao?** Trạng thái bạn `checkout` trực tiếp vào mã commit cũ thay vì tên nhánh. Nếu muốn giữ các commit mới làm ở đó, chỉ cần chạy `git switch -c ten-nhanh-moi`.
15. **Dự án có file nặng (model AI, video, ảnh PSD) thì xử lý thế nào?** Dùng **Git LFS (Large File Storage)** để lưu file nặng ở server LFS riêng, trong repo Git chỉ giữ file con trỏ nhẹ.
16. **Làm sao không phải đăng nhập mỗi lần `git push`?** Cài Git Credential Manager (HTTPS) hoặc cấu hình **SSH Key `ed25519`** (`ssh-keygen -t ed25519`, dán file `.pub` vào GitHub Settings).

## 7. Checklist chuẩn bị trước giờ lên lớp (14/12/2026)

- [ ] Laptop sạc đầy, kiểm tra file `Git-GitHub-Slide-14-12-2026.html` chạy mượt trên Chrome/Edge, thử phím `G`, `T`, `N`, `F`.
- [ ] Xuất sẵn 1 bản PDF dự phòng từ chính file HTML (`Ctrl + P` → Landscape → Save as PDF) lưu trong USB/điện thoại.
- [ ] Tạo sẵn Repo chung của lớp `lop-cntt-git-workshop` (Public, có `README.md` + `danh-sach/0000_Mau.md`) cho Lab 4.
- [ ] Mở sẵn tab `davucinst.me/git-github` và chuẩn bị mã QR lớn dán lên góc bảng/slide.
- [ ] Tăng cỡ chữ Terminal / VS Code lên **18–20pt**, tắt toàn bộ thông báo Zalo/Facebook/Mail.
- [ ] Nhắn cả lớp trước 1 ngày: cài sẵn **Git**, **VS Code**, đăng ký tài khoản **GitHub** và nhớ mật khẩu.
