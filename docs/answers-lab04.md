# Câu hỏi thảo luận – Lab 04

## 1. Vì sao chuẩn bị phát hành trên `master` trước, không sửa trực tiếp trên `release/*`? (Slide 47)
- Để các thay đổi chuẩn bị phát hành (`__version__`, `CHANGELOG.md`, phiên bản hiển thị trong `main.py`) luôn có mặt trên dòng phát triển chính (`master`) và đi qua PR + review.
- Khi đó nhánh `release/lab04` chỉ là ảnh chụp (snapshot) đóng băng tại đúng commit đã kiểm thử trên `master`, đảm bảo nguyên tắc: **nhánh `release/*` không bao giờ merge ngược vào `master`**.

## 2. Vì sao `release/*` không merge vào `master`? So sánh với GitFlow (Slide 52)
- Trong **Release Flow** của học phần, nhánh `release/*` chỉ đóng vai trò dòng bảo trì cho bản phát hành đã nộp; nếu phát sinh hotfix, chỉ commit sửa lỗi được chọn lọc lan truyền (`cherry-pick -x`) về `master` (tránh kéo theo số phiên bản cũ `1.0.1` xung đột với `1.1.0` trên `master`).
- Trong **GitFlow**, nhánh `release/*` được merge ngược về cả `main` và `develop` khi kết thúc chu kỳ phát hành; điều đó làm lịch sử phức tạp hơn và dễ gây xung đột khi duy trì nhiều phiên bản song song.

## 3. Vì sao nâng lên `1.0.0` mà không phải `0.4.0`? (Slide 52)
- Theo **Semantic Versioning**, các phiên bản `0.y.z` (`v0.1.0`, `v0.2.0`, `v0.3.0`) là giai đoạn phát triển ban đầu chưa ổn định.
- Khi hoàn thiện đầy đủ chức năng lõi (`add/remove/print/search/discount`), có bộ kiểm thử tự động (`unittest`), tài liệu Use Case và `CHANGELOG.md`, dự án đạt mốc phát hành ổn định đầu tiên có thể bàn giao → đánh dấu **`v1.0.0`**.

## 4. Kết quả kiểm toán cấu hình `v1.0.0` (Phần F & G)
- `git tag -n`: có đủ 4 annotated tag (`v0.1.0`, `v0.2.0`, `v0.3.0`, `v1.0.0`).
- `git show v1.0.0:aims/__init__.py` → `__version__ = "1.0.0"`.
- `git log --oneline master..release/lab04` → rỗng (release không chứa commit nào chưa có trên master).
- `git log --oneline release/lab04..master` → chỉ chứa tính năng mới `feature/sort-cart` phát triển sau khi đóng băng `v1.0.0`.
- `git ls-tree -r --name-only v1.0.0` → không có tệp rác (`__pycache__/`, `.zip`, ...).
- Kiểm thử trong `git worktree` tại tag `v1.0.0` → 4 tests OK; đã đóng gói `aims-1.0.0.zip` bằng `git archive`.
