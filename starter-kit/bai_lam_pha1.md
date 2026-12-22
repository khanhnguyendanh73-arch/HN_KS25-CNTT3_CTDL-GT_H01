# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:**Chu Đoàn Nguyên
- **Lớp:**CNTT3
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**Windows
- **Phiên bản Python (gõ `python --version`):**Python 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may |O(n) |Trường hợp xấu nhất khi lọc sẽ cần kiểm tra tất cả phần tử trong danh sách|
| loc_trung |O(n) |Trường hợp xấu nhất khi lọc sẽ cần kiểm tra tất cả phần tử trong danh sách |
| goi_het |O(n) | khi lấy từng phần tử từ trong danh sách |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] enqueue
- [ ] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [ ] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [ ] huy_bao_hanh
- [ ] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [ ] hoan_tac đẩy thao tác vào _lam_lai
- [ ] lam_lai
- [ ] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
return la_doi_xung(ma[1:-1])
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân
