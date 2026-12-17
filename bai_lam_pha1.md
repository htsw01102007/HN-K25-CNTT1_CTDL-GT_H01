# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nghiêm Đình Bình
- **Lớp:** CNTT1
- **Link repository:** https://github.com/htsw01102007/HN-K25-CNTT1_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):** Windows/macOS
- **Phiên bản Python (gõ `python --version`):** Python 3.15.2

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat | O(N^2) | ds_don_giat[i] có độ phức tạp O(N) bên trong vòng lặp for i in range(len(ds_don_giat)) -> O(N) x O(N) = O(N^2) |
| loc_trung | O(N^2) | ket_qua.append() có độ phức tạp O(1) bên trong if don_giat["ma_don_giat"] not in ket_qua có độ phức tạp xấu nhất là O(N) được đặt tiếp bên trong for don_giat in ds_don_giat có độ phức tạp O(N) -> O(N) x O(N) x O(1) = O(N^2) |
| goi_het | O(2) | ds_cho.pop(0) xóa phần tử đầu và dịch toàn bộ phần tử sang trái có độ phức tạp O(N) nằm trong while len(ds_cho) > 0 để xóa hết tất cả phần tử có độ phức tạp O(N) -> O(N) x O(N) = O(N^2) |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
