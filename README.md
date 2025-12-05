# CSS Comprehensive Learning Guide

## 📋 Mục lục

1. [Giới thiệu chung](#giới-thiệu-chung)
2. [Cách thêm CSS vào HTML](#1-cách-thêm-css-vào-html)
3. [Màu sắc trong CSS](#2-màu-sắc-trong-css)
4. [Bộ chọn Selectors](#3-bộ-chọn-selectors-trong-css)
5. [Đơn vị đo](#4-đơn-vị-đo-trong-css)
6. [Typography](#5-typography-kiểu-chữ)
7. [Box Model](#6-box-model-trong-css)
8. [Hình ảnh & Nền](#7-hình-ảnh-và-nền-trong-css)
9. [Gradient](#8-gradient-trong-css)
10. [Display](#9-thuộc-tính-hiển-thị-phần-tử-display)
11. [Overflow](#10-xử-lý-nội-dung-tràn-overflow)
12. [Text Overflow](#11-xử-lý-văn-bản-tràn)
13. [Position](#12-thuộc-tính-position-định-vị-phần-tử)
14. [Shadow](#13-hiệu-ứng-bóng-shadow)
15. [Opacity & Visibility](#14-opacity-và-visibility)
16. [Z-index & Stacking](#15-z-index-và-stacking-context)
17. [Responsive Design](#16-media-queries--responsive-design)
18. [Flexbox](#17-flexbox--bố-cục-linh-hoạt-một-chiều)
19. [CSS Variables](#18-css-variable-biến-css)
20. [Transform](#19-transform--biến-đổi-hình-dạng-và-vị-trí)
21. [Transition & Animation](#20-transition-và-animation)
22. [Cascading & Specificity](#21-xung-đột-css-và-nguyên-tắc-cascading)
23. [Grid](#22-grid--bố-cục-hai-chiều)
24. [Columns](#23-columns--hệ-thống-cột-tự-động)

---

## 🎯 Giới thiệu chung

**CSS (Cascading Style Sheets)** là công cụ quan trọng giúp biến giao diện HTML đơn giản thành trang web chuyên nghiệp, thu hút và tạo ấn tượng với người dùng.

### Mục tiêu học tập

- Hiểu bài bản kiến thức cơ bản và nâng cao về CSS
- Nắm vững nguyên lý từ cách viết CSS, màu sắc, typography, box model
- Áp dụng các kỹ thuật nâng cao: layout (Flexbox, Grid), animation, xử lý xung đột CSS
- Xây dựng giao diện web chuyên nghiệp

---

## 1. Cách thêm CSS vào HTML

| Phương pháp      | Mô tả                                            | Ưu điểm                                       | Nhược điểm                                      |
| ---------------- | ------------------------------------------------ | --------------------------------------------- | ----------------------------------------------- |
| **Inline CSS**   | Viết CSS trực tiếp trong thẻ HTML với `style`    | Dễ thử nghiệm, nhanh                          | Khó quản lý, không tái sử dụng, mã HTML lộn xộn |
| **Internal CSS** | Viết CSS trong thẻ `<style>` trong phần `<head>` | Dễ quản lý hơn Inline, tái sử dụng trong file | File HTML dài, không tối ưu khi nhiều trang     |
| **External CSS** | Viết CSS trong file `.css` riêng rồi liên kết    | Quản lý dễ dàng, tái sử dụng cho nhiều trang  | Phụ thuộc file bên ngoài                        |

**💡 Lưu ý:**

- **Thứ tự ưu tiên áp dụng CSS:** Inline > Internal > External
- **Best Practice:** External CSS là cách chuyên nghiệp được khuyến khích sử dụng

---

## 2. Màu sắc trong CSS

### Các định dạng màu phổ biến

| Định dạng    | Đặc điểm                                   | Ưu điểm                    | Nhược điểm                |
| ------------ | ------------------------------------------ | -------------------------- | ------------------------- |
| **Tên màu**  | Sử dụng tên tiếng Anh (red, white, black)  | Dễ hiểu, dễ dùng           | Giới hạn ~140 màu         |
| **Mã HEX**   | Mã bắt đầu bằng `#` + 6 ký tự (0-FF)       | Hơn 16 triệu màu, phổ biến | Khó hình dung trực quan   |
| **RGB/RGBA** | Số (0-255) cho R,G,B; RGBA bổ sung alpha   | Dễ thêm độ trong suốt      | Khó hình dung trực quan   |
| **HSL/HSLA** | Dựa trên Hue, Saturation, Lightness, Alpha | Trực quan, dễ điều chỉnh   | Ít phổ biến, cần làm quen |

**💡 Lời khuyên:**

- Ưu tiên dùng **HSL** khi thiết kế giao diện vì dễ thao tác và tạo hệ thống màu chuyên nghiệp

### Hệ thống màu (Color System)

Gồm 5 nhóm màu chính:

| Nhóm               | Mục đích                      | Tỷ lệ    | Ghi chú                     |
| ------------------ | ----------------------------- | -------- | --------------------------- |
| **Màu trung tính** | Chữ và nền                    | 60-70%   | Giúp giao diện sạch, dễ đọc |
| **Màu chủ đạo**    | Thương hiệu, điểm nhấn        | 20-30%   | Dùng xuyên suốt giao diện   |
| **Màu phụ trợ**    | Bổ trợ màu chủ đạo            | <10%     | Secondary & Tertiary        |
| **Màu điểm nhấn**  | Tạo sự sáng tạo               | Tùy chọn | Accent Colors               |
| **Màu tiện ích**   | Báo lỗi, cảnh báo, thành công | Tùy chọn | Dùng trong dashboard        |

---

## 3. Bộ chọn (Selectors) trong CSS

| Bộ chọn        | Mô tả                                     | Ứng dụng                              |
| -------------- | ----------------------------------------- | ------------------------------------- |
| **Tag**        | `p`, `h1` - tất cả phần tử cùng loại      | Định dạng chung toàn bộ thẻ           |
| **Class**      | `.classname` - phần tử có class cụ thể    | Tái sử dụng, linh hoạt                |
| **ID**         | `#idname` - phần tử duy nhất              | Định dạng riêng biệt (tránh lạm dụng) |
| **Descendant** | Cách nhau bằng dấu cách                   | Chọn phần tử dựa trên cấu trúc        |
| **AND**        | `.button.primary` - đồng thời nhiều class | Kết hợp class tạo kiểu đặc biệt       |
| **OR**         | Cách nhau bằng dấu phẩy                   | Gộp selector viết gọn                 |

**🔧 Bộ chọn nâng cao:**

- Toàn cục: `*`
- Con trực tiếp: `>`
- Anh chị em: `~`, `+`
- Lớp giả (pseudo-classes): `:hover`, `:focus`, `:active`, `:first-child`, `:nth-child()`
- Thẻ giả (pseudo-elements): `::before`, `::after`

---

## 4. Đơn vị đo trong CSS

| Đơn vị     | Loại      | Ý nghĩa & Ứng dụng                          |
| ---------- | --------- | ------------------------------------------- |
| **px**     | Tuyệt đối | Độ rộng điểm ảnh, phổ biến trong web        |
| **rem**    | Tương đối | Dựa trên font-size phần tử gốc (HTML)       |
| **em**     | Tương đối | Dựa trên font-size phần tử cha              |
| **ch**     | Tương đối | Chiều rộng ký tự số 0, giới hạn độ dài đoạn |
| **%**      | Tương đối | Tính dựa trên phần tử cha                   |
| **vw, vh** | Tương đối | % chiều rộng/cao cửa sổ trình duyệt         |

**💡 Best Practices:**

- Dùng **rem** để kiểm soát kích thước chữ toàn trang
- Dùng **em** để điều chỉnh tỉ lệ con-cha
- Dùng **ch** để giới hạn số ký tự mỗi dòng

---

## 5. Typography (Kiểu chữ)

### Các thuộc tính chính

| Thuộc tính       | Mô tả                                                 |
| ---------------- | ----------------------------------------------------- |
| `font-size`      | Kích thước chữ - nên dùng hệ thống Type Scale         |
| `color`          | Màu chữ - đảm bảo độ tương phản cao                   |
| `font-family`    | Kiểu chữ - sans-serif (hiện đại), serif (trang trọng) |
| `font-weight`    | Độ đậm (100-900) - thường: normal (400), bold (700)   |
| `line-height`    | Khoảng cách dòng - cải thiện khả năng đọc             |
| `letter-spacing` | Khoảng cách chữ - nhỏ cho tiêu đề, lớn cho body       |
| `text-transform` | Chữ hoa/thường - uppercase, lowercase, capitalize     |
| `text-align`     | Căn chỉnh - left, right, center, justify              |

### Type Scale (Tỉ lệ kiểu chữ)

| Tỉ lệ | Ứng dụng       |
| ----- | -------------- |
| 1.125 | Blog           |
| 1.2   | UI/UX hiện đại |
| 1.25  | Landing page   |
| 1.33  | Branding       |
| 1.414 | Tài liệu       |
| 1.618 | Nghệ thuật     |

**💡 Khuyến nghị:**

- Dùng tối đa 2 loại font cho web/app
- Ưu tiên Google Font miễn phí, hỗ trợ tiếng Việt

---

## 6. Box Model trong CSS

### Các phần tử của Box Model

```
┌─────────────────────────┐
│      Margin             │
│  ┌───────────────────┐  │
│  │   Border          │  │
│  │  ┌───────────┐    │  │
│  │  │ Padding   │    │  │
│  │  │ ┌────────┐│    │  │
│  │  │ │ Content││    │  │
│  │  │ └────────┘│    │  │
│  │  └───────────┘    │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

| Thành phần  | Thuộc tính                               | Mô tả                             |
| ----------- | ---------------------------------------- | --------------------------------- |
| **Content** | width, height                            | Nội dung bên trong                |
| **Padding** | padding-\*                               | Khoảng cách giữa nội dung và viền |
| **Border**  | border-width, border-style, border-color | Viền bao quanh                    |
| **Margin**  | margin-\*                                | Khoảng cách với phần tử khác      |

### `box-sizing`

| Giá trị                  | Mô tả                                                  |
| ------------------------ | ------------------------------------------------------ |
| `content-box` (mặc định) | Chiều rộng/cao = nội dung (padding + border cộng thêm) |
| `border-box`             | Chiều rộng/cao = nội dung + padding + border           |

**💡 Best Practice:** Dùng `border-box` để dễ quản lý kích thước tổng thể

---

## 7. Hình ảnh và Nền trong CSS

### Thuộc tính Ảnh

| Thuộc tính        | Mô tả                                            |
| ----------------- | ------------------------------------------------ |
| `width`, `height` | Kích thước ảnh (đặt `height: auto` để giữ tỉ lệ) |
| `object-fit`      | Cách ảnh hiển thị: cover, contain, fill          |
| `object-position` | Vị trí ảnh: % hoặc từ khóa (left, center, right) |

### Thuộc tính Nền

| Thuộc tính              | Mô tả                                               |
| ----------------------- | --------------------------------------------------- |
| `background-color`      | Màu nền                                             |
| `background-image`      | Đặt ảnh nền                                         |
| `background-repeat`     | Lặp lại: no-repeat, repeat-x, repeat-y, repeat      |
| `background-size`       | Kích thước: auto, cover, contain, kích thước cụ thể |
| `background-position`   | Vị trí ảnh nền                                      |
| `background-attachment` | Cuộn: scroll, fixed                                 |

---

## 8. Gradient trong CSS

### Khái niệm

Kỹ thuật tạo **màu chuyển tiếp mượt mà** giữa hai hoặc nhiều màu.

### Các loại Gradient

- `linear-gradient`: Chuyển màu theo hướng thẳng
- `radial-gradient`: Chuyển màu từ tâm ra ngoài
- `conic-gradient`: Chuyển màu quanh điểm

**💡 Lưu ý quan trọng:**

| Tình huống            | Giải pháp                                                        |
| --------------------- | ---------------------------------------------------------------- |
| Màu gradient đẹp      | Các màu có sắc độ gần nhau (25°-35° trên bánh xe)                |
| Sắc độ cách xa (>90°) | Thêm màu trung gian để tránh "bể màu"                            |
| Gradient cho chữ      | Kết hợp `background-clip: text` + `text-fill-color: transparent` |

---

## 9. Thuộc tính Hiển thị (Display)

| Giá trị        | Mô tả                                            |
| -------------- | ------------------------------------------------ |
| `block`        | Chiếm toàn bộ chiều rộng, xuống dòng mới         |
| `inline`       | Chiếm đúng kích thước nội dung, không xuống dòng |
| `inline-block` | Giống inline nhưng có thể set kích thước         |
| `none`         | Ẩn phần tử hoàn toàn                             |
| `flex`         | Bố cục linh hoạt một chiều (xem phần Flexbox)    |
| `grid`         | Bố cục hai chiều (xem phần Grid)                 |

---

## 10. Xử lý Nội dung Tràn (Overflow)

| Giá trị              | Mô tả                              |
| -------------------- | ---------------------------------- |
| `visible` (mặc định) | Hiển thị toàn bộ, không cắt        |
| `hidden`             | Ẩn phần tràn, không thanh cuộn     |
| `scroll`             | Hiển thị thanh cuộn (luôn có)      |
| `auto`               | Thanh cuộn khi cần thiết           |
| `clip`               | Cắt bỏ hoàn toàn, không thanh cuộn |

**📌 Điều chỉnh riêng theo chiều:**

- `overflow-x`: ngang
- `overflow-y`: dọc

---

## 11. Xử lý Văn bản Tràn

### Giới hạn số dòng với dấu ba chấm

```css
display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 2; /* số dòng */
overflow: hidden;
```

### Ngắt từ tự nhiên

- `overflow-wrap: break-word`: Ngắt từ dài
- `word-break: break-all`: Ngắt ký tự
- `text-overflow: ellipsis` + `white-space: nowrap` + `overflow: hidden`: Cho inline

---

## 12. Thuộc tính Position (Định vị)

| Giá trị             | Mô tả                                       | Ảnh hưởng                            |
| ------------------- | ------------------------------------------- | ------------------------------------ |
| `static` (mặc định) | Vị trí tự nhiên                             | Không thể di chuyển                  |
| `relative`          | Di chuyển từ vị trí gốc                     | Vẫn chiếm không gian ban đầu         |
| `absolute`          | Tuyệt đối so với cha (position khác static) | Thoát luồng                          |
| `fixed`             | Cố định trên màn hình                       | Thoát luồng, không thay đổi khi cuộn |
| `sticky`            | Kết hợp relative + fixed                    | Dính tại vị trí khi cuộn đến         |

**💡 Lưu ý:**

- `absolute` + `fixed` thoát khỏi luồng, phần tử khác sẽ chiếm chỗ
- `sticky` cần thuộc tính top/bottom/left/right và phần tử cha phải có khả năng cuộn

---

## 13. Hiệu ứng Bóng (Shadow)

### Ba loại Shadow

| Loại                  | Mô tả                             | Ứng dụng                   |
| --------------------- | --------------------------------- | -------------------------- |
| `box-shadow`          | Bóng hộp, có thể inset hoặc ngoài | Tạo chiều sâu, nổi/lõm     |
| `filter: drop-shadow` | Bóng cho ảnh/vector trong suốt    | Ảnh nền transparent        |
| `text-shadow`         | Bóng cho chữ                      | Nổi bật hoặc hiệu ứng neon |

### Cấu trúc `box-shadow`

```
box-shadow: offset-x offset-y blur-radius spread-radius color;
```

**💡 Hiệu ứng Numorphism:**
Kết hợp bóng sáng + bóng tối để tạo cảm giác 3D, nổi/lõm

---

## 14. Opacity và Visibility

| Thuộc tính   | Giá trị              | Mô tả                                    |
| ------------ | -------------------- | ---------------------------------------- |
| `opacity`    | 0 - 1                | Độ trong suốt (0 = hoàn toàn trong suốt) |
| `visibility` | `visible` / `hidden` | Ẩn nhưng giữ/không giữ khoảng trống      |

---

## 15. Z-index và Stacking Context

### Khái niệm

`z-index` điều khiển thứ tự xếp chồng theo chiều sâu, **chỉ hoạt động trong stacking context**.

### Tạo Stacking Context khi:

- `position` khác `static`
- `opacity` < 1
- `transform`, `filter`, `perspective` được sử dụng

### Quy tắc quan trọng

| Quy tắc                    | Mô tả                                                                         |
| -------------------------- | ----------------------------------------------------------------------------- |
| **Không stacking context** | `z-index` không hoạt động                                                     |
| **position: static**       | Luôn nằm dưới các `position` khác                                             |
| **Giới hạn z-index con**   | Phần tử con bị giới hạn trong stacking context cha                            |
| **`!important`**           | Cần cảnh báo: thuộc tính stacking context có thể gây hiệu ứng không mong muốn |

---

## 16. Media Queries & Responsive Design

### Khái niệm

Media Queries áp dụng CSS dựa trên **đặc điểm thiết bị** và **kích thước màn hình**.

### Cú pháp cơ bản

```css
@media (max-width: 600px) {
  /* CSS cho màn hình nhỏ */
}
```

### Breakpoints phổ biến

| Kích thước | Thiết bị       |
| ---------- | -------------- |
| 375px      | Điện thoại nhỏ |
| 600px      | Điện thoại     |
| 768px      | Tablet         |
| 1024px     | Laptop nhỏ     |
| 1440px     | Laptop         |
| 1536px     | Màn hình lớn   |

**💡 Best Practice:**

- Thêm meta viewport trong HTML để thiết bị nhận diện đúng kích thước
- Dùng Mobile-first approach: CSS base cho mobile, rồi thêm CSS cho màn hình lớn

---

## 17. Flexbox – Bố cục Linh hoạt Một Chiều

### Khái niệm chính

- **Container:** Phần tử cha (`display: flex`)
- **Flex items:** Phần tử con
- **Main axis:** Trục chính (hàng/cột)
- **Cross axis:** Trục phụ

### Các thuộc tính quan trọng

| Thuộc tính                               | Giá trị                               | Mô tả                    |
| ---------------------------------------- | ------------------------------------- | ------------------------ |
| `flex-direction`                         | row, column                           | Hướng sắp xếp            |
| `gap`                                    | px, %, em                             | Khoảng cách giữa phần tử |
| `justify-content`                        | start, end, center, space-\*          | Căn chỉnh main axis      |
| `align-items`                            | stretch, start, end, center, baseline | Căn chỉnh cross axis     |
| `flex-wrap`                              | no-wrap, wrap, wrap-reverse           | Xuống dòng               |
| `order`                                  | số                                    | Thứ tự hiển thị          |
| `flex-grow`, `flex-shrink`, `flex-basis` | số                                    | Co giãn & kích thước     |

**💡 Khi nào dùng Flexbox:**

- Layout một chiều (hàng hoặc cột)
- Dễ dàng điều chỉnh khi màn hình thay đổi
- Căn chỉnh và sắp xếp phần tử con

---

## 18. CSS Variable (Biến CSS)

### Lợi ích

Lưu trữ giá trị dùng lại nhiều nơi, dễ bảo trì, thay đổi theme nhanh chóng.

### Cú pháp

```css
:root {
  --primary-color: #3498db;
  --spacing: 16px;
  --border-radius: 8px;
}

/* Sử dụng */
.button {
  background-color: var(--primary-color);
  padding: var(--spacing);
  border-radius: var(--border-radius);
}
```

**💡 Best Practice:**

- Khai báo trong `:root` để toàn cục
- Dùng naming convention rõ ràng: `--color-primary`, `--spacing-sm`
- Khuyến khích dùng trong dự án lớn

---

## 19. Transform – Biến đổi Hình dạng

| Thuộc tính                               | Mô tả                          |
| ---------------------------------------- | ------------------------------ |
| `rotate`                                 | Xoay 2D                        |
| `rotateX`, `rotateY`, `rotateZ`          | Xoay 3D                        |
| `translate`                              | Dịch chuyển X, Y               |
| `translateX`, `translateY`, `translateZ` | Dịch chuyển riêng từng trục 3D |
| `scale`                                  | Phóng to/thu nhỏ X, Y          |
| `scaleX`, `scaleY`, `scaleZ`             | Phóng to riêng từng trục 3D    |
| `skew`                                   | Nghiêng X, Y                   |

**💡 Lưu ý:**

- Có thể kết hợp nhiều hiệu ứng trong cùng dòng
- `perspective` tạo hiệu ứng chiều sâu cho 3D

---

## 20. Transition và Animation

### Transition (Chuyển tiếp)

Hiệu ứng **mượt mà** khi thuộc tính CSS thay đổi.

| Thuộc tính                   | Mô tả                                         |
| ---------------------------- | --------------------------------------------- |
| `transition-property`        | Thuộc tính thay đổi                           |
| `transition-duration`        | Thời gian chuyển tiếp                         |
| `transition-timing-function` | ease, ease-in, ease-out, linear, cubic-bezier |
| `transition-delay`           | Trễ trước khi chuyển tiếp                     |

### Animation (Hoạt ảnh)

Tạo hoạt ảnh phức tạp với nhiều trạng thái.

```css
@keyframes slideIn {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(0);
  }
}

.element {
  animation: slideIn 0.5s ease-in-out;
}
```

| Thuộc tính                  | Mô tả                              |
| --------------------------- | ---------------------------------- |
| `animation-name`            | Tên @keyframes                     |
| `animation-duration`        | Thời gian hoạt ảnh                 |
| `animation-timing-function` | Tốc độ                             |
| `animation-delay`           | Trễ                                |
| `animation-iteration-count` | Số lần lặp                         |
| `animation-direction`       | Hướng (normal, reverse, alternate) |
| `animation-fill-mode`       | Trạng thái sau hoạt ảnh            |
| `animation-play-state`      | running, paused                    |

---

## 21. Xung đột CSS và Cascading

### Thứ tự Ưu tiên (từ thấp đến cao)

1. **Thứ tự xuất hiện** - Quy tắc viết sau ghi đè trước
2. **Tính đặc hiệu (Specificity)** - ID > Class > Tag > Toàn cục
3. **Nguồn khai báo** - Inline > Internal > External
4. **`!important`** - Luôn ưu tiên nhất

### Tính Specificity

| Selector          | Điểm |
| ----------------- | ---- |
| Toàn cục `*`      | 0    |
| Phần tử `p`       | 1    |
| Class `.button`   | 10   |
| ID `#header`      | 100  |
| Inline `style=""` | 1000 |

**💡 Best Practice:**

- Tránh dùng `!important` trừ khi thật sự cần thiết
- Giữ specificity thấp để dễ quản lý

---

## 22. Grid – Bố cục Hai Chiều

### Khái niệm

Hệ thống bố cục **hai chiều** (hàng + cột) cho layout phức tạp như dashboard, bảng, sản phẩm.

### Các nhóm thuộc tính

| Nhóm                    | Thuộc tính                                                         | Mô tả                  |
| ----------------------- | ------------------------------------------------------------------ | ---------------------- |
| **Tạo khung lưới**      | `display: grid`, `grid-template-rows`, `grid-template-columns`     | Định nghĩa cấu trúc    |
| **Định vị phần tử**     | `grid-row-start/end`, `grid-column-start/end`, `grid-area`         | Đặt phần tử vào vị trí |
| **Quản lý phần tử mới** | `grid-auto-rows`, `grid-auto-columns`, `grid-auto-flow`            | Tự động tạo hàng/cột   |
| **Căn chỉnh**           | `justify-items`, `align-items`, `justify-content`, `align-content` | Căn chỉnh phần tử      |

### Hàm hỗ trợ

| Hàm                     | Ứng dụng               |
| ----------------------- | ---------------------- |
| `repeat(n, value)`      | Lặp lại giá trị        |
| `minmax(min, max)`      | Đặt min và max         |
| `fit-content(value)`    | Giới hạn kích thước    |
| `auto-fill`, `auto-fit` | Tự động điều chỉnh cột |

### Flexbox vs Grid

| Tiêu chí     | Flexbox                          | Grid                    |
| ------------ | -------------------------------- | ----------------------- |
| **Chiều**    | Một chiều (hàng hoặc cột)        | Hai chiều (hàng + cột)  |
| **Ứng dụng** | Thanh điều hướng, nút, danh sách | Dashboard, bố cục trang |
| **Phức tạp** | Bố cục đơn giản                  | Bố cục phức tạp         |

**💡 Khi nào dùng Grid:**

- Phần tử có kích thước bằng nhau
- Layout cố định hoặc cần thêm phần tử mới
- Cần kiểm soát chặt chẽ hàng và cột

---

## 23. Columns – Hệ thống Cột Tự động

### Khái niệm

Chia layout thành **nhiều cột đều nhau** tự động (phù hợp Gallery ảnh).

### Các thuộc tính

| Thuộc tính     | Mô tả                               |
| -------------- | ----------------------------------- |
| `columns`      | Gộp `column-width` + `column-count` |
| `column-width` | Chiều rộng tối thiểu mỗi cột        |
| `column-count` | Số lượng cột cố định                |
| `column-gap`   | Khoảng cách giữa cột                |
| `column-rule`  | Đường kẻ giữa cột                   |

**💡 Thích hợp cho:**

- Gallery ảnh với kích thước khác nhau
- Layout kiểu Pinterest
- Bố cục tổng chí

---

## ✅ Kết luận

### Tóm tắt quan trọng

Video cung cấp **kiến thức toàn diện và có hệ thống về CSS**, từ cơ bản đến nâng cao:

✨ **Chủ đề trọng tâm:**

- Cách thêm CSS, màu sắc, typography, box model
- Layout: Flexbox, Grid, Columns
- Animation & Transform
- CSS Variables
- Xử lý xung đột

### Lộ trình học tập

1. **Nền tảng:** Cách thêm CSS, màu sắc, typography, box model
2. **Layout:** Display, Flexbox, Grid
3. **Hiệu ứng:** Shadow, Opacity, Transform, Transition, Animation
4. **Nâng cao:** CSS Variables, Responsive Design, Xung đột CSS
5. **Thực hành:** Xây dựng website chuyên nghiệp

### Khuyến nghị

🎯 **CSS là công cụ mạnh mẽ** để xây dựng giao diện web đẹp, hiện đại nếu được sử dụng đúng cách.

🚀 **Thực hành theo từng phần** để thành thạo và áp dụng xây dựng website chuyên nghiệp.

---

**Generated:** CSS Comprehensive Learning Guide  
**Status:** ✅ Tóm tắt hoàn chỉnh & có cấu trúc rõ ràng
