# Câu hỏi thảo luận – Lab 03

## 1. Merge base là gì? (Slide 43)
- **Merge base** là commit tổ tiên chung gần nhất (best common ancestor) của hai nhánh được hợp nhất (có thể xem bằng lệnh `git merge-base <branchA> <branchB>`).
- Git thực hiện *three-way merge* bằng cách so sánh cả hai nhánh với merge base đó: nếu cả hai nhánh cùng sửa một đoạn khác với merge base theo hai cách khác nhau, Git sẽ báo xung đột (merge conflict) để con người quyết định.

## 2. Vì sao trên `master` / `release/*` phải dùng `git revert` thay vì `git reset`? (Slide 43)
- **`git reset`** dời con trỏ nhánh về commit cũ và **viết lại lịch sử**. Nếu dùng trên nhánh dùng chung (`master`, `release/*`), lịch sử trên máy người dùng sẽ lệch với lịch sử của đồng đội (và GitHub branch protection cũng chặn force-push), gây mất commit hoặc xung đột lớn.
- **`git revert`** (hoặc `git revert -m 1 <merge-sha>` với merge commit) **không viết lại lịch sử**, mà tạo thêm một commit mới đảo ngược thay đổi của commit cũ. Cách này an toàn tuyệt đối cho nhánh dùng chung, giữ đầy đủ dấu vết kiểm toán (audit trail) và vẫn đi qua Pull Request / review như bình thường.
