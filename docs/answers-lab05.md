# Câu hỏi thảo luận – Lab 05

## 1. Vì sao ở Phần A chưa gắn tag `v1.1.0`? (Slide 60)
- Vì nhánh `release/lab05` lúc đó chưa được phát hành chính thức và vẫn có khả năng nhận bản sửa lỗi (hotfix) trước khi chốt nộp bài.
- **Tag đã chia sẻ không bao giờ được xóa hay di chuyển.** Nếu đã gắn tag `v1.1.0` sớm, khi phát hiện lỗi `search_by_title` và đưa bản sửa vào `release/lab05`, ta buộc phải phát hành thêm tag `v1.1.1`.

## 2. Ưu, nhược điểm của `upstream first` so với `release first` khi xử lý hotfix (Slide 64)
- **Release first (mô hình học phần):** tạo nhánh `hotfix/*` từ nhánh `release/*` đang bị lỗi, phát hành `v1.0.1`, rồi `cherry-pick -x` sang `master` và `release/lab05`.
  - *Ưu điểm:* vá cực nhanh đúng phiên bản khách hàng đang chạy, không kéo theo code chưa ổn định trên `master`, PR vào `release/*` gọn sạch (chỉ đúng 4 tệp).
  - *Nhược điểm:* nếu quên lan truyền sang `master`/`release/lab05`, lỗi có thể tái xuất hiện ở bản phát hành mới (*regression*).
- **Upstream first (Microsoft Release Flow):** sửa lỗi trên `master` trước, sau đó `cherry-pick` xuống các nhánh `release/*` bị ảnh hưởng.
  - *Ưu điểm:* đảm bảo lỗi không bao giờ bị quên sửa trên dòng phát triển chính.
  - *Nhược điểm:* đôi khi mất thời gian hơn khi cấu trúc mã trên `master` đã khác nhiều so với bản `release/*` cũ, dễ gây xung đột khi backport.

## 3. Nếu quên lan truyền bản sửa sang `release/lab05`, lệnh nào ở Phần F sẽ phát hiện? (Slide 64)
- **`git log --all --oneline --grep "cherry picked from commit <FIX_SHA>"`**: sẽ chỉ thấy 1 commit thay vì 2 (thiếu commit trên `release/lab05`).
- **`git cherry -v origin/release/lab05 origin/release/lab04`**: sẽ hiển thị dấu `+` trước commit `<FIX_SHA>` (thay vì `-`), báo hiệu `release/lab05` chưa có bản sửa tương đương.
- **Vòng lặp kiểm tra hành vi trên 3 nhánh (`v1.0.1`, `v1.1.0`, `master`)**: sẽ in `0` tại `v1.1.0` thay vì `1`.

## 4. Kết quả kiểm toán đa phiên bản thực tế (Phần F)
- Issue lỗi: `#21` (`CLOSED` sau khi merge PR lan truyền về `master`).
- Commit sửa lỗi gốc (`<FIX_SHA>`): `37cfa470f70aa72bbcb08946c758aeada0c15b93`
- `git diff --stat v1.0.0 v1.0.1`: đúng 4 tệp (`CHANGELOG.md`, `aims/__init__.py`, `aims/search.py`, `tests/test_search.py`).
- `git log --all --oneline --grep "cherry picked from commit 37cfa470f70aa72bbcb08946c758aeada0c15b93"`:
  - `940db2b fix: make search_by_title case-insensitive` (`release/lab05`)
  - `861aeff fix: make search_by_title case-insensitive` (`master`)
- `git tag --contains 37cfa470f70aa72bbcb08946c758aeada0c15b93` → `v1.0.1`
- `git cherry -v origin/master origin/release/lab04`:
  - `- 37cfa470f70aa72bbcb08946c758aeada0c15b93 fix: make search_by_title case-insensitive`
  - `+ e130db1780cdc25a395db0bd149ed12411455e32 chore: bump version to 1.0.1`
- Kiểm tra hành vi `search_by_title([DigitalVideoDisc('The Lion King')], 'lion')`:
  - `v1.0.1 -> 1`
  - `v1.1.0 -> 1`
  - `master -> 1`
