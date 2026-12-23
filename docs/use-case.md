# Sơ đồ Use Case – AIMS-mini

## Các tác nhân (Actors)
- **Khách hàng (Customer)**: xem, tìm kiếm và quản lý giỏ hàng DVD.

## Danh sách Use Case
1. **Thêm DVD vào giỏ hàng** (`Cart.add_dvd`) – tối đa 20 đĩa.
2. **Xóa DVD khỏi giỏ hàng** (`Cart.remove_dvd`).
3. **Xem chi tiết giỏ hàng & tổng tiền** (`Cart.print_cart`, `Cart.total_cost`).
4. **Tìm kiếm DVD theo tiêu đề** (`search_by_title`).

## Sơ đồ Mermaid
```mermaid
flowchart LR
    Customer(["Khách hàng"])
    UC1(["Thêm DVD vào giỏ"])
    UC2(["Xóa DVD khỏi giỏ"])
    UC3(["Xem giỏ hàng & tổng tiền"])
    UC4(["Tìm kiếm DVD theo tiêu đề"])

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
```
