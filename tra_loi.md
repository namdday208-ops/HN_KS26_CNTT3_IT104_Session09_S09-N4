# Bài N4

## Ba thẻ số liệu

### 390 px

- Hai thẻ đầu: rộng 171 px, cao 109.2 px.
- Thẻ thứ ba: rộng 358 px, cao 86.8 px.

### 1280 px

- Ba thẻ: mỗi thẻ rộng 405.3 px, cao 86.8 px.

## Giải thích

Hai thẻ cùng hàng cao bằng nhau vì `.stats` giữ `align-items: stretch` ở giá trị mặc định. Flexbox kéo các thẻ cùng hàng đến cùng chiều cao lớn nhất của hàng, nên không cần đặt thuộc tính `height` cho `.stat-card`.
