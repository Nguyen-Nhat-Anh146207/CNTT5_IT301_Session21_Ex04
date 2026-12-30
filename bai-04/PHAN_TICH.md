# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với tuần mẫu `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:

- **Mảng `build_prefix` hiện tại** (`prefix = []`):
  `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `7`, chỉ số `0..6`).
- **Mảng cộng dồn đúng** (`prefix = [0]`):
  `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `8`, chỉ số `0..7`).

**Điểm khác nhau:** Mảng hiện tại bị **thiếu phần tử `0` ở đầu (`prefix[0] = 0`)**, nên toàn bộ các phần tử bị dịch sang trái 1 vị trí (`prefix[k]` của mã hiện tại là tổng `k + 1` đêm đầu thay vì `k` đêm đầu).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng hiện tại `[800, 1600, 2550, 3750, 4950, 5750, 6500]`:

- `prefix[5] = 5750` (tổng 6 đêm đầu: đêm `0, 1, 2, 3, 4, 5`).
- `prefix[2] = 2550` (tổng 3 đêm đầu: đêm `0, 1, 2`).

Phép trừ `prefix[5] - prefix[2] = 5750 - 2550 = 3200` thực chất cộng **đêm 3, đêm 4 và đêm 5** (`1200 + 1200 + 800 = 3200`), bị lệch sang phải 1 đêm so với 3 đêm đúng là đêm `2, 3, 4` (`950 + 1200 + 1200 = 3350`).

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- **Vì sao `(0, 7)` gây `IndexError`:** Mảng hiện tại chỉ có `7` phần tử (chỉ số hợp lệ `0..6`), nên khi truy cập `prefix[7]` trong `prefix[7] - prefix[0]` sẽ vượt quá giới hạn danh sách và ném `IndexError: list index out of range`.
- **Vì sao `(0, 1)` vẫn ra đúng `800`:** Mã hiện tại tính `prefix[1] - prefix[0] = 1600 - 800 = 800`, thực chất là lấy giá của **đêm 1** (`nightly[1] = 800`) chứ không phải đêm 0. Vì đêm 0 và đêm 1 tình cờ cùng giá `800` nên kết quả tiền may mắn khớp (dù số đêm vẫn sai là `2 đêm`).
- **Nếu đêm 1 có giá `950`:** Khi đó `prefix[0] = 800`, `prefix[1] = 1750`, phép trừ `1750 - 800 = 950`, nên dòng đó sẽ in:
  `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`

## 4. Lỗi số đêm

- **Dòng gây lỗi:** `nights = checkout - checkin + 1` trong hàm `report`. Vì đêm của ngày trả phòng không tính (khách chỉ ở các đêm `checkin, checkin + 1, ..., checkout - 1`), số đêm đúng phải là `nights = checkout - checkin`.
- **Khách nhận `2`, trả `5` ở những đêm nào:** Khách ở **3 đêm** là **đêm 2, đêm 3 và đêm 4**.

## 5. Chạy tay sau khi sửa

Sau khi sửa `prefix = [0]`, mảng đúng là `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`:

- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800`
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500`

## 6. 10.000 lượt báo giá trên 365 đêm

- **Cộng lại từ đầu mỗi lượt:** Trong trường hợp xấu nhất (kỳ lưu trú cả `365` đêm), mỗi lượt cần khoảng `365` phép cộng (hoặc `364` phép cộng nhị phân), nên `10.000` lượt tốn khoảng **`3.650.000` phép cộng**.
- **Dùng mảng cộng dồn:** Chỉ cần dựng `build_prefix` **1 lần** (`365` phép cộng), sau đó mỗi lượt báo giá chỉ tốn **1 phép trừ** (`10.000` phép trừ cho `10.000` lượt), tổng cộng khoảng **`10.365` phép tính** — nhanh hơn hàng trăm lần.

## 7. Độ phức tạp

Với $n$ là số đêm (`len(nightly)`):

- **`build_prefix(nightly)`**: thời gian **`O(n)`**.
- **`stay_total(prefix, checkin, checkout)`**: thời gian **`O(1)`**.
- **Bộ nhớ phụ của mảng cộng dồn `prefix`**: **`O(n)`** (lưu $n + 1$ phần tử).

## 8. Bộ dữ liệu thử

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| `(0, 1)` (một đêm đầu tuần) | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| `(3, 4)` (một đêm cuối tuần) | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| `(0, 7)` (cả tuần) | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| `(6, 7)` (đêm cuối cùng) | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| `(2, 4)` (hai đêm khác giá: `950 + 1200`) | `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` | `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` |
