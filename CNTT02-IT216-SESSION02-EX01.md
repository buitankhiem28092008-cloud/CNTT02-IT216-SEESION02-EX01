# Thiết kế hệ thống chữ cho màn hình hóa đơn chuyến đi
## Bước 1: Report (Gán tầng và line-height)
### Line-height đã chọn

| Tầng | Cỡ | Khoảng cho phép | Hệ số chọn | Phép tính | Line-height |
| :--- | :---: | :---: | :---: | :---: | :---: |
| H1 | 32px | 1,2 – 1,35 | 1,25 | 32 × 1,25 = 40 | 40px |
| H2 | 24px | 1,2 – 1,35 | 1,25 | 24 × 1,25 = 30 | 30px |
| H3 | 20px | 1,2 – 1,35 | 1,3 | 20 × 1,3 = 26 | 26px |
| Body | 16px | 1,4 – 1,6 | 1,5 | 16 × 1,5 = 24 | 24px |
| Caption | 12px | 1,4 – 1,6 | 1,5 | 12 × 1,5 = 18 | 18px |

### 8 dòng gán tầng

1. Tổng thanh toán `68.400đ` → H1 32/40, Bold
2. Lộ trình `"85 Hàng Nón đến Sân bay Nội Bài"` → H2 24/30, SemiBold, tối đa 2 dòng, cắt bằng `"..."`
3. Biển số `30K-108.01` → H3 20/26, Monospace Medium
4. Mã chuyến `GR-20108K` → H3 20/26, Monospace Medium
5. Tên tài xế `Lê Quang Minh` → Body 16/24, Medium
6. Dòng cước `"Cước 12 km: 57.000đ"` → Body 16/24, Regular, 1 dòng
7. Dòng phụ phí `"Phụ phí giờ cao điểm x1.2: +11.400đ"` → Body 16/24, Regular, 1 dòng
8. Ghi chú `"Hóa đơn điện tử đã gửi về email của bạn"` → Caption 12/18, Regular, tối đa 2 dòng

### Kiểm tra phép tính tiền

* `57.000 × 1,2 = 68.400`
* `57.000 + 11.400 = 68.400`
* Hai cách đều khớp.
## Bước 2: Design (Dựng khung 375 × 812)

### Font và màu (Ghi chú cạnh khối)

* **Họ 1 (tiêu đề H1–H3):** `Be Vietnam Pro` — Dấu tiếng Việt đẹp, không bị cắt dấu.
* **Họ 2 (Body, Caption):** `Inter`.
* **Monospace (mã định danh):** `JetBrains Mono`.
* **Quy tắc font:** Không dùng `Serif` hay `Display`.
* **Màu sắc:**
  * Chữ chính: `#0F172A`
  * Chữ phụ: `#475569`
  * Tổng tiền: `#0B6E4F`
* **Xử lý khi thiếu font trên FigJam:** Dùng kiểu gần nhất có sẵn và ghi rõ tên font thật (ví dụ: `Be Vietnam Pro`, `Inter`, `JetBrains Mono`) ngay cạnh khối.

### Lưới (Grid)

* Khung: `375px × 812px`
* Lề trái/phải: `16px` (chiều rộng vùng nội dung: `375 - 2 × 16 = 343px`)
* Số cột: `4` cột, rãnh giữa cột (`gutter`): `16px`
* Độ rộng mỗi cột: `(343 − 3 × 16) / 4 = 295 / 4 = 73,75px`
* Cách dựng: Vẽ `4` dải chữ nhật mờ phủ theo từng cột và ghi rõ số đo `px` (`lề 16px`, `cột 73,75px`, `rãnh 16px`).

### Bố cục từ trên xuống

1. **Tổng thanh toán:** Nhãn `"Tổng thanh toán"` (`Caption` `12/18`, `#475569`), bên dưới là `68.400đ` (`H1` `32/40`, `Bold`, `#0B6E4F`). Đây là phần nổi nhất.
2. **Lộ trình:** `H2` `24/30`, tối đa `2` dòng, dài hơn cắt bằng `"..."` (`"85 Hàng Nón đến Sân bay Nội Bài"`).
3. **Dòng cước và dòng phụ phí:** Tên khoản mục căn trái, số tiền căn phải trên cùng một hàng ngang, mỗi khoản `1` dòng (`"Cước 12 km: 57.000đ"` và `"Phụ phí giờ cao điểm x1.2: +11.400đ"`, `Body` `16/24`).
4. **Tên tài xế:** `Body` `16/24` (`"Lê Quang Minh"`).
5. **Biển số và mã chuyến:** `H3` `20/26`, `JetBrains Mono` (`30K-108.01` và `GR-20108K`).
6. **Ghi chú:** Đặt ở cuối, `Caption` `12/18`, tối đa `2` dòng (`"Hóa đơn điện tử đã gửi về email của bạn"`).

### Mẹo gióng tiền

* Đặt các số tiền trong một cột sát lề phải để gióng thẳng hàng ngang theo từng khoản mục.
* Nếu dùng chữ số đều bề rộng (`tabular-nums` / font Monospace), các chữ số sẽ thẳng hàng dọc đẹp mắt.

### Kiểm tra dấu tiếng Việt ở cỡ 12px

* Gõ thử chuỗi kiểm tra có các dấu `"ê, ô, ạ, ố, ế"` (ví dụ: `mến, phố, rạng, cố, ếch`) ở cỡ `12px`.
* Phóng to khung nhìn và kiểm tra xem dấu phụ, dấu thanh có rõ ràng, không bị dính hoặc cắt mất nét.
## Bước 3: Mã định danh

Dùng **JetBrains Mono** vì số `0` có gạch chéo và số `1` có chân, nên khó nhầm với `O` và `I`.

Đếm ký tự dễ nhầm trong `GR-20108K` (`G`, `R`, `-`, `2`, `0`, `1`, `0`, `8`, `K`):
* Số `0`: `2` ký tự (vị trí `5` và `7`)
* Số `1`: `1` ký tự (vị trí `6`)
* Chữ `O`: `0` ký tự
* Chữ `I`: `0` ký tự

Tổng: `3` ký tự dễ nhầm (hai số `0` và một số `1`). Trong mã này, các ký tự đó đều là số, không phải chữ `O` hay `I`.

---

## Bước 4: Thử với ứng dụng của bạn

Ví dụ với đơn Grab Food (thay bằng nội dung thật của bạn, không chép logo).

| Nội dung thật | Tầng | Cỡ / line-height |
| :--- | :---: | :---: |
| Tổng cộng `125.000đ` | H1 | `32 / 40` |
| Tên quán (vd: Bún chả Hương Liên) | H2 | `24 / 30` |
| Mã đơn (vd: GF-48201) | H3, Mono | `20 / 26` |
| Món: `2 × Bún chả, 1 × Nem` | Body | `16 / 24` |
| Giờ giao: `12:30, ngày 28/11` | Caption | `12 / 18` |

Cả `5` dòng đều nằm trong khoảng cho phép (`H1–H3` hệ số `1,2–1,35`; `Body` và `Caption` hệ số `1,4–1,6`).

### Mình đã áp dụng ở đâu

1. Mình áp dụng cho màn hình đơn hàng, đưa tổng tiền lên `H1` để nhìn thấy ngay, còn món ăn và giờ giao xuống `Body` và `Caption`.
2. Mình dùng `Monospace` cho mã đơn để đọc đúng từng ký tự khi đối chiếu, và căn phải số tiền để so sánh các khoản dễ hơn.