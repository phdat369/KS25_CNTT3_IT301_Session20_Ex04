
# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng                                  | Dữ liệu nhập (kiểu)                                                          | Kết quả in ra khi hợp lệ                                                                                                                                          | Thông báo trong các bẫy                                                                                                                                                                                                                                                                                    |
| -------------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Xem các bưu cục**              | Không có dữ liệu nhập. Sử dụng danh sách các bưu cục có sẵn (list). | In số thứ tự, tên bưu cục và số lượng bưu phẩm của từng bưu cục.                                                                                      | Nếu không có bưu cục thì danh sách hiển thị rỗng.                                                                                                                                                                                                                                                    |
| **2. Nhận bưu phẩm**                | Số bưu cục (int), mã bưu phẩm (str), giờ nhận (str).                     | Thêm bộ dữ liệu `(giờ nhận, mã)` vào bưu cục tương ứng và thông báo đã nhận thành công.                                                        | Kiểm tra lần lượt: Bưu cục phải từ 1 đến k; Mã bưu phẩm phải có dạng VP và 4 chữ số; Mã bưu phẩm đã có; Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục.                                                        |
| **3. Xem bảng kê chung**             | Không có dữ liệu nhập. Sử dụng danh sách tất cả bưu cục.             | Trộn lần lượt các danh sách đã sắp xếp thành bảng kê chung theo giờ nhận. In danh sách bưu phẩm, tổng số bưu phẩm và tổng số phép so sánh. | Nếu không có bưu phẩm thì in bảng kê rỗng, tổng 0 bưu phẩm và 0 phép so sánh. Nếu chỉ có một bưu cục thì trả về list mới, không phải list ban đầu.                                                                                                                                |
| **4. Xem bưu phẩm trong khung giờ** | Giờ bắt đầu (str), giờ kết thúc (str).                                    | In các bưu phẩm có giờ nhận nằm trong khoảng từ giờ bắt đầu đến giờ kết thúc, tính cả hai đầu.                                                  | Giờ không đúng định dạng hoặc ngoài khoảng cho phép: `Giờ phải có dạng HH:MM từ 06:00 đến 21:00`. Nếu giờ bắt đầu muộn hơn giờ kết thúc: `Giờ bắt đầu không được muộn hơn giờ kết thúc`. Nếu không tìm thấy: `Không có bưu phẩm trong khung giờ này`. |
| **5. Thoát**                          | Không có dữ liệu nhập.                                                      | In thông báo kết thúc chương trình và thoát vòng lặp menu.                                                                                                 | Không có.                                                                                                                                                                                                                                                                                                    |

### Các trường hợp kiểm tra dữ liệu của chức năng 2

Thứ tự kiểm tra lỗi bắt buộc:

1. Số bưu cục phải nằm trong khoảng từ 1 đến k. Nếu sai, in:
   `Bưu cục phải từ 1 đến <k>`
2. Mã bưu phẩm phải có tiền tố VP và theo sau là đúng 4 chữ số. Không phân biệt chữ hoa, chữ thường. Nếu sai, in:
   `Mã bưu phẩm phải có dạng VP và 4 chữ số`
3. Mã bưu phẩm không được trùng với mã đã tồn tại ở bất kỳ bưu cục nào. Nếu trùng, in:
   `Mã bưu phẩm đã có: <mã>`
4. Giờ nhận phải đúng định dạng HH:MM và nằm trong khoảng 06:00 đến 21:00. Nếu sai, in:
   `Giờ phải có dạng HH:MM từ 06:00 đến 21:00`
5. Giờ nhận mới không được nhỏ hơn giờ nhận cuối cùng của bưu cục được chọn. Nếu sai, in:
   `Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)`

Lưu ý:

- Chuẩn hóa mã bằng `upper()` để thống nhất chữ hoa, chữ thường.
- Kiểm tra mã trùng trên toàn bộ các bưu cục.
- Chỉ thêm bưu phẩm khi tất cả điều kiện đều hợp lệ.
- Nếu giờ mới bằng giờ cuối cùng thì vẫn được phép thêm vì đề chỉ cấm giờ sớm hơn.

## 2. Luồng chương trình

### Bước 1: Khởi tạo dữ liệu

- Gọi `make_offices()` để tạo danh sách các bưu cục ban đầu.
- Mỗi bưu cục chứa tên và danh sách bưu phẩm.
- Mỗi bưu phẩm có dạng `(giờ nhận, mã bưu phẩm)`.
- Các danh sách bưu phẩm của từng bưu cục đã được sắp xếp theo giờ nhận.

### Bước 2: Hiển thị menu

Hiển thị 5 chức năng:

1. Xem các bưu cục.
2. Nhận bưu phẩm.
3. Xem bảng kê chung.
4. Xem bưu phẩm trong khung giờ.
5. Thoát.

Đọc lựa chọn của người dùng và xử lý bằng cấu trúc điều kiện.

### Bước 3: Xử lý từng chức năng

**Chức năng 1 – Xem các bưu cục**

- Duyệt qua danh sách bưu cục.
- Lấy tên và số lượng bưu phẩm của từng bưu cục.
- In kết quả.

**Chức năng 2 – Nhận bưu phẩm**

- Nhập số thứ tự bưu cục.
- Kiểm tra số thứ tự bưu cục trước.
- Nhập mã bưu phẩm và chuẩn hóa thành chữ hoa.
- Kiểm tra định dạng mã.
- Kiểm tra mã có bị trùng ở bất kỳ bưu cục nào không.
- Nhập giờ nhận.
- Kiểm tra định dạng và giới hạn giờ.
- Kiểm tra giờ nhận mới có nhỏ hơn giờ nhận cuối của bưu cục không.
- Nếu hợp lệ, thêm bưu phẩm vào cuối danh sách của bưu cục.
- Nếu không hợp lệ, in lỗi tương ứng và không thay đổi dữ liệu.

**Chức năng 3 – Xem bảng kê chung**

- Gọi hàm `merge_all()` để trộn các danh sách bưu phẩm.
- Hàm này lần lượt gọi `merge_two()` để trộn hai danh sách đã sắp xếp.
- Cộng dồn số phép so sánh trong từng lần trộn.
- In bảng kê chung theo giờ nhận.
- In tổng số bưu phẩm và tổng số phép so sánh.

**Chức năng 4 – Xem bưu phẩm trong khung giờ**

- Nhập giờ bắt đầu và giờ kết thúc.
- Kiểm tra định dạng và giới hạn của hai giờ.
- Kiểm tra giờ bắt đầu không được muộn hơn giờ kết thúc.
- Duyệt bảng kê chung và lấy các bưu phẩm có giờ nhận nằm trong khoảng đã nhập.
- Nếu không tìm thấy bưu phẩm thì in thông báo không có bưu phẩm trong khung giờ này.

**Chức năng 5 – Thoát**

- In thông báo kết thúc.
- Kết thúc vòng lặp menu.

### Mã giả tổng quát

```text
BẮT ĐẦU

    offices = make_offices()

    LẶP:
        HIỂN THỊ MENU
        NHẬP lựa chọn

        NẾU lựa chọn = 1:
            Xem danh sách bưu cục

        NẾU lựa chọn = 2:
            Nhập số bưu cục
            Kiểm tra số bưu cục

            Nhập mã bưu phẩm
            Chuẩn hóa mã
            Kiểm tra định dạng mã
            Kiểm tra mã trùng

            Nhập giờ nhận
            Kiểm tra định dạng giờ
            Kiểm tra thứ tự giờ

            Nếu hợp lệ:
                Thêm bưu phẩm vào bưu cục

        NẾU lựa chọn = 3:
            (manifest, comparisons) = merge_all(offices)
            In bảng kê chung
            In tổng số bưu phẩm và phép so sánh

        NẾU lựa chọn = 4:
            Nhập giờ bắt đầu và kết thúc
            Kiểm tra dữ liệu giờ
            Kiểm tra khoảng giờ

            Lọc và in bưu phẩm trong khoảng

        NẾU lựa chọn = 5:
            THOÁT VÒNG LẶP

        NGƯỢC LẠI:
            Thông báo lựa chọn không hợp lệ

    KẾT THÚC LẶP

KẾT THÚC
```

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### 3.1. Giải thuật merge_two

Mục đích: Trộn hai danh sách đã được sắp xếp theo giờ nhận thành một danh sách mới cũng được sắp xếp theo giờ nhận.

Đầu vào:

- `left`: danh sách thứ nhất đã sắp xếp.
- `right`: danh
