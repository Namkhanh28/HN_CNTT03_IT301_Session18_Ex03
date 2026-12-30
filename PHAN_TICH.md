# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Quy ước dữ liệu

- Một suất là list `[mã, phim, giờ, phòng, ghế_trống]`.
- `make_shows()` trả 6 suất mẫu theo thứ tự lên lịch:
  - `S01`: Lật Mặt 8, 19:30, P3, 42 ghế
  - `S02`: Doraemon, 09:15, P1, 120 ghế
  - `S03`: Lật Mặt 8, 09:15, P2, 42 ghế
  - `S04`: Mai, 21:50, P1, 0 ghế
  - `S05`: Doraemon, 14:00, P2, 80 ghế
  - `S06`: Mai, 19:30, P1, 42 ghế
- Các giờ dạng `"HH:MM"` có hai chữ số nên so sánh chuỗi đúng thứ tự giờ trong ngày.
- Mã suất nhập vào không phân biệt hoa thường; tìm thấy thì dùng mã gốc trong thông báo.
- Các thông báo lỗi có dạng `Lỗi: <thông báo>` ở giao diện CLI. Hàm nghiệp vụ ném `ValueError` với đúng chuỗi thông báo, không `print()` hoặc `input()`.

## 2. Input / Output từng chức năng và các bẫy

### Chức năng 1: Xem lịch theo tiêu chí

**Input**

- Tiêu chí người dùng nhập: `"1"`, `"2"` hoặc `"3"`.
- Cho phép khoảng trắng hai đầu, ví dụ `" 1 "`; `check_criterion()` bỏ khoảng trắng rồi trả `"1"`.
- `sort_shows(shows, criterion)` nhận danh sách suất và chuỗi tiêu chí.

**Output thường**

- Trả một list mới gồm cùng các suất nhưng đã xếp:
  - `"1"`: giờ tăng, cùng giờ phòng tăng.
  - `"2"`: ghế trống giảm, cùng ghế giờ tăng rồi phòng tăng.
  - `"3"`: tên phim A-Z, cùng phim giờ tăng.
- Giao diện dùng `show_rows()` in từng dòng:
  `"stt. mã | giờ | Pphòng | phim | ghế ghế"`.
- Lịch gốc `shows` không bị thay đổi.

**Bẫy / Output đặc biệt**

- Tiêu chí `"0"`, `"4"`, `""`, `"giờ"` hoặc bất kỳ chuỗi khác ngoài 1/2/3:
  `ValueError("Tiêu chí phải là 1, 2 hoặc 3")`.
- Cùng giờ: `"1"` dùng phòng tăng, nên `S02`/`S03` 09:15 hiện P1 rồi P2; `S06`/`S01` 19:30 hiện P1 rồi P3.
- Cùng ghế: `"2"` dùng giờ tăng rồi phòng tăng, nên 42 ghế hiện `S03` 09:15 P2, `S06` 19:30 P1, `S01` 19:30 P3.
- Cùng phim: `"3"` dùng giờ tăng; `S02`/`S05` đều Doraemon nên 09:15 trước 14:00; `S03`/`S01` đều Lật Mặt 8 nên 09:15 trước 19:30.
- Cùng phim và cùng giờ nhưng khác phòng: đề không yêu cầu phòng làm tiêu chí phụ thứ hai, nên giữ thứ tự ổn định của `sorted` theo thứ tự hiện có.
- Chỉ xem lịch không sửa lịch gốc; sau khi xem theo tiêu chí nào, thứ tự lên lịch vẫn là `S01,S02,S03,S04,S05,S06`.

### Chức năng 2: Đặt vé

**Input**

- `code`: mã suất, có thể có khoảng trắng hai đầu và hoa/thường khác nhau.
- `seats_text`: số vé nhập dưới dạng chuỗi.
- `book(shows, code, seats_text)` tìm suất và trừ ghế trống.

**Output thường**

- Trả tuple `(mã_gốc, ghế_còn_lại)`.
- Giao diện in:
  `Đã đặt vé suất <mã_gốc>, còn <ghế_còn_lại> ghế`.
- Ví dụ `book(shows, " s02 ", "20")` trả `("S02", 100)`.

**Bẫy / Output đặc biệt**

- Không có suất: `book(shows, "S09", "1")` ném
  `ValueError("Không có suất S09")`.
- Suất 0 ghế: `book(shows, "S04", "1")` ném
  `ValueError("Suất S04 đã hết vé")`.
- Số vé không phải số nguyên, rỗng, âm, 0, hoặc lớn hơn ghế trống:
  ném `ValueError("Số vé phải từ 1 đến <ghế_trống>")`.
- Với `S01` có 42 ghế, nhập `"0"`, `"43"`, `"-1"`, `"2.5"` hoặc `""` đều báo
  `"Số vé phải từ 1 đến 42"`.
- Đặt đúng 42 vé ở `S06` trả `("S06", 0)`; suất đó không còn vé.
- Khi đặt vé thành công, `shows` bị cập nhật đúng suất tìm thấy vì đây là thao tác nghiệp vụ có thay đổi dữ liệu. Không tạo list mới.
- Khi nhập sai, không thay đổi ghế trống; hàm kiểm tra xong mới trừ ghế.

### Chức năng 3: Xem suất còn vé

**Input**

- Không có input từ người dùng ngoài lựa chọn chức năng `"3"` ở menu.
- `still_open(shows)` nhận danh sách suất hiện tại.

**Output thường**

- Trả list mới gồm các suất có `ghế_trống > 0`, xếp theo tiêu chí 1:
  giờ tăng, cùng giờ phòng tăng.
- Giao diện in các suất còn vé bằng `show_rows()`.

**Bẫy / Output đặc biệt**

- Suất `S04` có 0 ghế không xuất hiện.
- Sau khi `S05` đặt 80 vé và còn 0 ghế, `still_open(shows)` không còn `S05`.
- Sau khi `S06` đặt 42 vé và còn 0 ghế, `still_open(shows)` không còn `S06`.
- Với dữ liệu mẫu sau các lượt đặt ở kiểm thử, suất còn vé là
  `S02,S03,S05,S01` theo giờ: 09:15 P1, 09:15 P2, 14:00 P2, 19:30 P3.
- `still_open()` trả list mới; không sửa `shows`.
- Nếu không còn suất nào, trả list rỗng; giao diện không có dòng suất để in.

### Chức năng 4: Thoát

**Input**

- Người dùng nhập `"4"`.

**Output**

- In `Tạm biệt!` rồi kết thúc vòng lặp/menu.

**Bẫy**

- Menu chính nhập `"0"`, `"5"`, `""`, `"abc"` hoặc bất kỳ giá trị không phải số 1-4:
  in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` rồi hiện lại menu.
- Menu phụ nhập tiêu chí sai:
  in `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` rồi quay lại menu chính, không dừng chương trình.
- Dữ liệu đặt vé sai:
  in đúng thông báo lỗi rồi quay lại menu chính, không dừng chương trình.
- Nhập menu bằng khoảng trắng hoặc số có dấu? Menu nên đọc chuỗi rồi kiểm tra chính xác `"1"`..`"4"`; `" 1 "` có thể được chuẩn hóa bằng `strip()` nếu thiết kế menu làm vậy.

## 3. Luồng chương trình

### Mã giả: menu chính

```text
shows ← make_shows()
lặp vô hạn:
    show_menu()
    choice ← đọc một dòng
    nếu choice == "1":
        in menu phụ 1/2/3
        criterion ← đọc một dòng
        thử:
            rows ← sort_shows(shows, criterion)
            show_rows(rows)
        bắt ValueError as error:
            print("Lỗi: " + str(error))
    nếu choice == "2":
        code ← đọc mã suất
        seats_text ← đọc số vé
        thử:
            code, seats ← book(shows, code, seats_text)
            print("Đã đặt vé suất " + code + ", còn " + seats + " ghế")
        bắt ValueError as error:
            print("Lỗi: " + str(error))
    nếu choice == "3":
        show_rows(still_open(shows))
    nếu choice == "4":
        print("Tạm biệt!")
        thoát vòng lặp
    nếu choice khác:
        print("Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.")
```

### Mã giả: `check_criterion(text)`

```text
normalized ← text.strip()
nếu normalized thuộc {"1", "2", "3"}:
    trả normalized
nếu không:
    ném ValueError("Tiêu chí phải là 1, 2 hoặc 3")
```

### Mã giả: `sort_shows(shows, criterion)`

```text
criterion ← check_criterion(criterion)
nếu criterion == "1":
    key ← (show[2], show[3])       # giờ, phòng
nếu criterion == "2":
    key ← (-show[4], show[2], show[3]) # -ghế, giờ, phòng
nếu criterion == "3":
    key ← (show[1], show[2])       # phim, giờ
trả sorted(shows, key=key)
```

`sorted()` duyệt từng suất, tính key, xếp và trả list mới. Không dùng `reverse`, không dùng `list.sort()`, không sửa `shows`.

### Mã giả: `find_show(shows, code)`

```text
normalized_code ← code.strip().upper()
với show trong shows:
    nếu show[0].strip().upper() == normalized_code:
        trả show
ném ValueError("Không có suất " + code.strip().upper())
```

### Mã giả: `book(shows, code, seats_text)`

```text
show ← find_show(shows, code)
giá trị ghế hiện có ← show[4]
nếu ghế hiện có == 0:
    ném ValueError("Suất " + show[0] + " đã hết vé")
thử:
    seats ← int(seats_text)
bắt lỗi chuyển đổi:
    ném ValueError("Số vé phải từ 1 đến " + ghế hiện có)
nếu seats_text không biểu diễn đúng số nguyên:
    ném ValueError("Số vé phải từ 1 đến " + ghế hiện có)
nếu seats < 1 hoặc seats > ghế hiện có:
    ném ValueError("Số vé phải từ 1 đến " + ghế hiện có)
show[4] ← ghế hiện có - seats
trả (show[0], show[4])
```

Trong code thực tế, cần tránh `int("2.0")` vì `"2.0"` không phải số nguyên hợp lệ. Có thể dùng `int(seats_text)` rồi kiểm tra dạng đã nhập hoặc dùng `seats_text.strip()` và kiểm tra bằng `isdigit()`/thử chuyển đổi; điều kiện đúng là số nguyên dạng chuỗi, không có dấu thập phân.

### Mã giả: `still_open(shows)`

```text
open_shows ← [show for show in shows nếu show[4] > 0]
trả sort_shows(open_shows, "1")
```

## 4. Khóa tuple và cách Python so sánh tuple

Python so sánh tuple theo thứ tự từ trái sang phải:

1. So sánh phần tử thứ 0 của hai tuple.
2. Nếu hai phần tử này khác nhau, phần tử nhỏ hơn quyết định tuple nhỏ hơn.
3. Nếu bằng nhau, chuyển sang phần tử thứ 1.
4. Lặp lại cho đến khi gặp phần tử khác nhau.
5. Nếu tất cả phần tử bằng nhau thì hai tuple bằng nhau.

Các phần tử cùng vị trí phải có kiểu so sánh được với nhau. Ở đây dùng:

- chuỗi `"HH:MM"` cho giờ;
- số nguyên cho phòng và ghế;
- chuỗi cho tên phim.

Chuỗi được so sánh theo thứ tự Unicode từ trái sang phải; `"09:15" < "14:00" < "19:30" < "21:50"` đúng vì giờ đã zero-padded. Tên phim `"Doraemon"` < `"Lật Mặt 8"` < `"Mai"` theo Unicode, nên A-Z theo yêu cầu ở đây được hiểu theo thứ tự Python/Unicode của chuỗi.

### Khóa từng tiêu chí

| Tiêu chí | Khóa tuple | Ý nghĩa |
| --- | --- | --- |
| `"1"` | `(show[2], show[3])` | giờ tăng, cùng giờ phòng tăng |
| `"2"` | `(-show[4], show[2], show[3])` | ghế giảm bằng `-ghế`, cùng ghế giờ tăng, cùng giờ phòng tăng |
| `"3"` | `(show[1], show[2])` | tên phim tăng, cùng phim giờ tăng |

Tiêu chí 2 dùng `-ghế` để phần ghế giảm dần nhưng vẫn dùng `sorted()` mặc định tăng dần. Ví dụ 120 ghế có khóa `-120`, 80 có `-80`, 42 có `-42`; `-120 < -80 < -42`, nên 120 ghế đứng trước 80 ghế rồi 42 ghế.

### Chạy tay tiêu chí 2 trên 6 suất mẫu

Khóa của mỗi suất:

| Suất | Ghế | Giờ | Phòng | Khóa `(-ghế, giờ, phòng)` |
| --- | ---: | --- | ---: | --- |
| S01 | 42 | 19:30 | 3 | `(-42, "19:30", 3)` |
| S02 | 120 | 09:15 | 1 | `(-120, "09:15", 1)` |
| S03 | 42 | 09:15 | 2 | `(-42, "09:15", 2)` |
| S04 | 0 | 21:50 | 1 | `(0, "21:50", 1)` |
| S05 | 80 | 14:00 | 2 | `(-80, "14:00", 2)` |
| S06 | 42 | 19:30 | 1 | `(-42, "19:30", 1)` |

So sánh tuple:

- `-120 < -80`, nên S02 đứng trước S05.
- `-80 < -42`, nên S05 đứng trước nhóm 42 ghế.
- Trong nhóm 42, phần tử ghế đều `-42`, so sánh giờ:
  `"09:15" < "19:30"`, nên S03 đứng trước S06/S01.
- S06 và S01 cùng giờ `"19:30"`, so sánh phòng:
  `1 < 3`, nên S06 đứng trước S01.
- Nhóm 42 có khóa `-42` < khóa `0` của S04, nên nhóm 42 đứng trước S04.

Thứ tự kết quả tiêu chí 2:

```text
S02 -> S05 -> S03 -> S06 -> S01 -> S04
```

Tương ứng:

```text
120 ghế -> 80 ghế -> 42 ghế 09:15 P2 -> 42 ghế 19:30 P1
-> 42 ghế 19:30 P3 -> 0 ghế
```

## 5. Vì sao `(ghế_trống, giờ, phòng)` + `reverse=True` sai

Nếu dùng khóa `(ghế_trống, giờ, phòng)` và `reverse=True`, `reverse=True` đảo toàn bộ thứ tự tuple, không chỉ phần ghế:

- Ghế 120/80/42/0 được đảo đúng ý theo giảm dần.
- Nhưng trong nhóm cùng 42 ghế, giờ `"19:30"` > `"09:15"` nên `reverse=True` làm giờ muộn đứng trước giờ sớm.
- Khi giờ cũng bằng nhau, phòng `3 > 1` nên `reverse=True` làm P3 đứng trước P1.

Kết quả sai cụ thể của toàn bộ 6 suất:

```text
S02 -> S05 -> S01 -> S06 -> S03 -> S04
```

Trong nhóm 42 ghế, kết quả sai cụ thể là:

```text
S01 19:30 P3 -> S06 19:30 P1 -> S03 09:15 P2
```

Trong khi kết quả đúng theo đề là:

```text
S03 09:15 P2 -> S06 19:30 P1 -> S01 19:30 P3
```

Lý do: `reverse=True` đảo cả giờ và phòng. Muốn ghế giảm nhưng giờ/phòng tăng, phải giữ `reverse=False` mặc định và dùng khóa `(-ghế, giờ, phòng)`, hoặc chia riêng các phần xếp, không đảo toàn bộ tuple.

## 6. Big-O của `sort_shows`

Gọi `n` là số suất trong `shows`.

- `check_criterion()` bỏ khoảng trắng và kiểm tra một trong 3 chuỗi: O(1).
- Chọn nhánh tiêu chí: O(1).
- `sorted()` duyệt `n` phần tử và tính một khóa tuple O(1) cho mỗi phần tử: O(n).
- Timsort xếp `n` phần tử: O(n log n) trong trường hợp xấu nhất; trường hợp tốt nhất có thể O(n) nếu dữ liệu đã gần/xếp sẵn.
- Tổng `sort_shows` là `O(n log n)` trong trường hợp xấu nhất, và `O(n)` trong trường hợp tốt nhất khi dữ liệu gần sắp xếp.
- Bộ nhớ phụ: `sorted()` tạo list kết quả mới và lưu các khóa/key trong quá trình sắp; O(n). Không tính bộ nhớ của input `shows`.

Với 20.000 suất, một lần `sorted` với key tuple đủ nhanh trong giới hạn 2 giây. Không dùng `reverse`, không dùng `list.sort()` và không dùng nhiều lượt sắp riêng cho từng phần tiêu chí.

## 7. Vì sao `sorted` trả list mới còn `list.sort()` trả `None`

- `sorted()` là built-in function. Nó nhận bất kỳ iterable, tạo một list mới, đưa phần tử vào list đó, sắp list mới rồi `return` list mới. Vì vậy input list không bị sửa và kết quả có thể gán:

```python
new_rows = sorted(shows, key=key)
```

- `list.sort()` là method của list. Nó thay đổi trực tiếp list hiện có (in-place), không tạo list kết quả mới. Python thiết kế các mutator method như `list.sort()` trả `None` để thể hiện “đã thay đổi đối tượng, không trả một list mới”. Nếu viết:

```python
result = shows.sort(key=key)
```

thì `result` là `None`; lịch được sửa trực tiếp trong `shows`, nhưng không có list trả về để gán.

- `sorted()` luôn trả list mới ngay cả khi input đã là list. `list.sort()` trả `None` ngay cả khi xếp thành công.
- Bài này yêu cầu không sửa lịch gốc, nên dùng `sorted()` và gán list mới. `list.sort()` không phù hợp vì nó sửa `shows`; đồng thời `list.sort()` trả `None` nên không thể dùng như `rows = shows.sort(...)`.
