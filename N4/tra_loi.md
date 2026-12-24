# Trả lời

## Đo kích thước thẻ số liệu

### Màn hình rộng 390 px

- Thẻ 1: rộng 171 px, cao 109.2 px.
- Thẻ 2: rộng 171 px, cao 109.2 px.
- Thẻ 3: rộng 358 px, cao 86.8 px.

### Màn hình rộng 1280 px

- Thẻ 1: rộng 405.3 px, cao 86.8 px.
- Thẻ 2: rộng 405.3 px, cao 86.8 px.
- Thẻ 3: rộng 405.3 px, cao 86.8 px.

## Giải thích

Các thẻ cùng hàng cao bằng nhau vì `.stats` giữ giá trị mặc định `align-items: stretch`. Trong một hàng Flexbox, các phần tử được kéo giãn theo trục dọc của hàng tới chiều cao lớn nhất của hàng, nên không cần đặt `height` cho từng thẻ.
