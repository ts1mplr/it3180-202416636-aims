# Changelog

Tất cả thay đổi đáng chú ý của dự án AIMS-mini được ghi lại tại đây.
Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) và tuân thủ [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-12-23

### Added
- `Cart.sort_by_title()` và `Cart.sort_by_cost()` để sắp xếp giỏ hàng theo tiêu đề hoặc giá.
- `search_by_category()` trong `aims/search.py` tìm kiếm DVD theo thể loại.

## [1.0.1] - 2026-12-23

### Fixed
- `search_by_title()` không còn phân biệt hoa thường (#21).

## [1.0.0] - 2026-12-23

### Added
- `Cart.print_cart()` hiển thị chi tiết giỏ hàng và xử lý trường hợp giỏ hàng trống (#4).
- `search_by_title()` trong `aims/search.py` tìm kiếm DVD theo tiêu đề (#5).
- `Cart.total_cost_with_discount(percent)` tính tổng tiền sau giảm giá và kiểm tra hợp lệ `0 <= percent <= 100` (#10, #11).
- Thông báo tiếng Việt khi thêm đĩa vào giỏ hàng (#12).
- Bộ kiểm thử đơn vị `tests/test_cart.py` (4 tests).
- Mẫu Pull Request `.github/pull_request_template.md` (#3) và tài liệu `docs/use-case.md` (#6).

### Fixed
- Giỏ hàng không còn chấp nhận đĩa DVD thứ 21 vượt giới hạn `MAX_NUMBERS_ORDERED = 20` (#8, #9).
- Hoàn tác thay đổi hiển thị tên đĩa gây xung đột (`feature/show-added-title`) bằng `git revert -m 1` (#14).
