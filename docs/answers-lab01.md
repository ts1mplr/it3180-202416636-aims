# Câu hỏi thảo luận – Lab 01

## 1. Cấu hình --global được lưu ở đâu? Khác gì so với --local? (Slide 19)
- **--global**: được lưu trong tệp cấu hình của tài khoản người dùng (trên Windows là `~/.gitconfig`, ví dụ `C:\Users\<user>\.gitconfig`; trên Linux/macOS là `~/.gitconfig` hoặc `~/.config/git/config`). Thiết lập này áp dụng mặc định cho mọi repository của người dùng trên máy.
- **--local**: được lưu riêng trong `.git/config` của repository hiện tại và chỉ có hiệu lực cho repo đó. Khi trùng khóa, độ ưu tiên là --local > --global > --system (rất hữu ích khi dùng email trường cho repo học tập và email cá nhân cho repo khác).

## 2. Vì sao dùng git mv thay vì xóa rồi tạo file mới? (Slide 26)
- git mv kết hợp thao tác đổi tên/di chuyển tệp và đưa thay đổi vào staging area, giúp Git nhận diện rõ đây là **rename** (đổi tên/di chuyển) chứ không phải xóa tệp cũ và thêm tệp mới.
- Nhờ đó giữ nguyên lịch sử thay đổi khi tra cứu bằng git log --follow -- aims/cart.py, diff trên Pull Request gọn và dễ review hơn.

## 3. elease/lab01 có phải baseline không? (Slide 26)
- **Có.** Nhánh elease/lab01 đánh dấu trạng thái ổn định đã thống nhất để nộp bài Lab 01, không commit trực tiếp lên nhánh này mà chỉ cập nhật thông qua quy trình thay đổi chính thức (PR/hotfix). Tuy nhiên, để đóng băng vĩnh viễn không bao giờ di chuyển, trong các bài sau (Lab 04) ta sẽ gắn thêm annotated tag (ví dụ 0.1.0) trỏ vào đúng commit của elease/lab01.

## 4. Vì sao không commit thẳng lên master dù làm một mình? (Slide 26)
- Duy trì kỷ luật Release Flow: master luôn đại diện cho trạng thái ổn định có thể phát hành bất kỳ lúc nào.
- Mọi thay đổi đi qua nhánh riêng + Pull Request giúp tạo lịch sử thay đổi rõ ràng, có điểm tự review (self-review) tab *Files changed*, dễ hoàn tác cả nhóm thay đổi bằng một lệnh revert merge commit, và làm quen đúng quy trình trước khi làm việc nhóm / bật branch protection.