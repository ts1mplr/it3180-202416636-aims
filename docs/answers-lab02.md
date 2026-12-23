# Câu hỏi thảo luận – Lab 02

## 1. Vì sao phải đồng bộ `master` trước khi gửi Pull Request? (Slide 35)
- Giúp phát hiện sớm xung đột (merge conflict) và kiểm tra tính tương thích khi tích hợp với những thay đổi mới nhất trên `master` (như ví dụ `feature/search-by-title` đồng bộ `origin/master` chứa `print_cart`).
- Đảm bảo "thứ được duyệt = thứ được tích hợp", giảm tải cho reviewer và hạn chế làm hỏng `master` sau khi merge.

## 2. Khi nào không được dùng `rebase`? (Slide 35)
- **Không rebase các commit đã được đẩy lên nhánh dùng chung** (như `master`, `release/*`, hoặc nhánh tính năng mà người khác đang cùng phát triển), vì `rebase` viết lại lịch sử (tạo các SHA commit mới), gây lệch lịch sử nghiêm trọng cho đồng đội.

## 3. `feature/*` khác `topic/*` ra sao? (Slide 35)
- **`feature/*`**: dành cho các tính năng mới của sản phẩm (thay đổi mã nguồn nghiệp vụ, ví dụ `feature/cart-print`, `feature/search-by-title`).
- **`topic/*`**: dành cho các chủ đề công việc bổ trợ không phải tính năng sản phẩm, như tài liệu, mẫu PR, cấu hình CI/CD hoặc chuẩn bị phát hành (ví dụ `topic/pr-template`, `topic/use-case-diagram`, `topic/prepare-release-1.0.0`).

## 4. So sánh 3 kiểu merge đã thực hành (Slide 34)
- **Merge commit** (`feature/cart-print`): giữ nguyên lịch sử từng commit chi tiết và tạo một merge commit; đồ thị có nhánh; revert cả tính năng bằng 1 lệnh `git revert -m 1 <sha>`.
- **Squash and merge** (`feature/search-by-title`): gộp toàn bộ commit thành 1 commit duy nhất trên `master`; lịch sử tuyến tính, gọn; revert cả tính năng bằng 1 lệnh.
- **Rebase and merge** (`topic/use-case-diagram`): giữ các commit riêng lẻ nhưng gắn nối tiếp với SHA mới lên đầu `master`; lịch sử tuyến tính; khi revert cả tính năng cần revert nhiều commit.
