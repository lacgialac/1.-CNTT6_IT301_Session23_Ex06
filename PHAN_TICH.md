# Phân tích lỗi: công cụ thu nhỏ bộ dữ liệu sai

## 1. Chạy tay mã hiện tại

| k | data trước khi bỏ | smaller | fails(smaller) | data sau đó |
|---|---|---|---|---|
| 0 | [120, 85, 120, 60, 85, 300] | [85, 120, 60, 85, 300] | True | [85, 120, 60, 85, 300] |
| 1 | [85, 120, 60, 85, 300] | [85, 60, 85, 300] | True | [85, 60, 85, 300] |
| 2 | [85, 60, 85, 300] | [85, 60, 300] | False | [85, 60, 85, 300] |
| 3 | [85, 60, 85, 300] | [85, 60, 85] | True | [85, 60, 85] |
| 4 | [85, 60, 85] | [85, 60, 85] | True | [85, 60, 85] |
| 5 | [85, 60, 85] | [85, 60, 85] | True | [85, 60, 85] |

## 2. Phần tử bị bỏ sót

Sau khi bỏ thành công ở k = 0, phần tử 85 (ban đầu ở vị trí 1) lùi về vị trí 0. Vòng lặp đi tiếp sang k = 1 nên phần tử ở vị trí 0 mới này không bao giờ được thử bỏ. Tương tự, sau k = 1, số 60 lùi về vị trí 1 và cũng không được thử nữa, nên nó còn lại trong kết quả.

Lỗi này trái với bước B2: giữ bản ngắn hơn rồi phải quay lại B1 từ vị trí đầu.

## 3. Vì sao không báo lỗi chỉ số

`range(len(data))` được tính một lần lúc bắt đầu, nên k vẫn chạy đến 5 dù data đã ngắn đi. Python cho phép cắt lát vượt quá độ dài: `data[:4]` là cả list, `data[5:]` là list rỗng. Vì vậy với k = 4 và k = 5, `smaller` là bản sao đủ ba phần tử của data, không bỏ phần tử nào. `fails` trả True và data được gán bằng chính nội dung cũ.

## 4. Chạy tay giải thuật đúng

| Lượt | Bỏ phần tử nào | Bộ còn lại |
|---|---|---|
| 1 | 120 (vị trí 0) | [85, 120, 60, 85, 300] |
| 2 | 120 (vị trí 1) | [85, 60, 85, 300] |
| 3 | 60 (vị trí 1) | [85, 85, 300] |
| 4 | 300 (vị trí 2) | [85, 85] |
| 5 | Không bỏ được phần tử nào | [85, 85] |

Có 4 lần bỏ thành công, nên quay lại đầu 4 lần (tổng cộng 5 lượt).

## 5. Bộ nhỏ nhất nói gì về lỗi của revenue_fast

[85, 85] cho thấy hai hóa đơn cùng giá trị là đủ gây sai. `set(amounts)` gộp các giá trị trùng, nên `revenue_fast` trả 85 trong khi tổng đúng là 170.

Với [0, 40, 0], hai số 0 cũng bị gộp làm một, nhưng mất một số 0 không làm đổi tổng: cả hai hàm đều trả 40.

## 6. Không sửa list của người gọi

Người gọi còn dùng bộ gốc, ví dụ để in trong báo cáo hoặc chạy lại. Nếu `shrink` xóa trực tiếp, vế "bộ gốc" và số phần tử đã bỏ sẽ sai.

Phép cắt lát và nối `data[:k] + data[k + 1:]` luôn tạo list mới. Câu `data = smaller` chỉ gán lại tên cục bộ, không đụng tới list của người gọi.

## 7. Số lần gọi fails

Trường hợp xấu nhất, mỗi lượt chỉ bỏ được phần tử cuối cùng được thử. Số lần gọi là n + (n − 1) + ... + 1 = n(n + 1)/2, tức O(n²). `shrink_report` gọi thêm 1 lần để kiểm tra bộ gốc.

## 8. Bộ dữ liệu thử

| Dữ liệu và điều kiện | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [70, 70], hai hàm khác nhau (đã nhỏ nhất) | [70, 70] | [70, 70] |
| [10, 20, 30], hai hàm khác nhau (không lộ lỗi) | [10, 20, 30] | [10, 20, 30] |
| [], hai hàm khác nhau (list rỗng) | [] | [] |
| [9, 1, 1, 9], tổng từ 10 trở lên | [1, 9] | [1, 9] |
| [1, 7, 2, 7, 3], có số 7 | [7] | [7] |
