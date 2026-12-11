# Ca 2 — Binary Search và Stack

Ca này dạy binary search (ba dạng: tìm giá trị, tìm biên, tìm trên đáp án) và stack (cơ bản và monotonic). Cách học giữ như ca 1: tự nghĩ 15 phút, gợi ý nấc 1, tới 30 phút thì gợi ý nấc 2.

## 0. Khởi động

Hai bài còn lại của ca 1, mỗi bài luyện một dạng bạn chưa đụng tới. Làm nếu có thời gian, không thì để buổi củng cố.

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | Sliding window "ngắn nhất" |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix sum kết hợp hash map |

Thói quen cần tập từ ca này: trước khi bấm Run, đọc lại code một lượt và chạy tay với một input 3–4 phần tử, ghi giá trị từng biến ra giấy. Phỏng vấn thường không có trình chạy thử, và binary search là nơi lỗi lệch một chỉ số xuất hiện nhiều nhất.

## 1. Binary search cơ bản

Binary search loại một nửa không gian tìm kiếm ở mỗi bước, nên chạy trong O(log n). Điều kiện cần không phải là "mảng đã sắp xếp", mà là: nhìn phần tử ở giữa, bạn biết chắc đáp án nằm ở nửa nào. Mảng sắp xếp chỉ là trường hợp phổ biến nhất.

Khuôn mẫu tìm đúng một giá trị, dùng khoảng đóng `[lo, hi]`:

```python
def binary_search(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:                # khoảng [lo, hi] còn phần tử
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[mid] < target:
            lo = mid + 1           # loại mid và nửa trái
        else:
            hi = mid - 1           # loại mid và nửa phải
    return -1
```

Bất biến cần giữ: nếu target có trong mảng thì nó luôn nằm trong `[lo, hi]`. Mọi dòng code đều suy ra từ bất biến này.

Ba chỗ hay sai, và cách tự kiểm tra:

- **Điều kiện vòng lặp.** Với khoảng đóng, `lo == hi` vẫn còn một phần tử chưa xét, nên phải là `lo <= hi`.
- **Cập nhật biên.** Đã xét `mid` rồi thì phải loại nó: `mid + 1` và `mid - 1`. Viết `lo = mid` sẽ lặp vô hạn khi khoảng còn hai phần tử.
- **Kiểm tra bằng mảng 1 và 2 phần tử.** Nếu code đúng với `[5]` và `[5, 7]` cho mọi target, nó gần như chắc chắn đúng.

Với Python, `(lo + hi) // 2` không bị tràn số. Ở Java hoặc C++ người ta viết `lo + (hi - lo) // 2` để tránh tràn; nêu được điều này khi phỏng vấn là điểm cộng.

## 2. Tìm biên trái và biên phải

Phần lớn bài phỏng vấn không hỏi "target ở đâu" mà hỏi "vị trí đầu tiên thoả một điều kiện". Khuôn mẫu dưới đây là khuôn mẫu đáng thuộc nhất của ca này, vì nó giải được cả mục 3.

Hình dung mảng được chia thành hai vùng theo một điều kiện: bên trái toàn False, bên phải toàn True. Ta tìm chỉ số True đầu tiên.

```python
def first_true(lo, hi, cond):
    # tìm chỉ số nhỏ nhất trong [lo, hi) mà cond đúng; trả về hi nếu không có
    while lo < hi:
        mid = (lo + hi) // 2
        if cond(mid):
            hi = mid               # mid có thể là đáp án, giữ lại
        else:
            lo = mid + 1           # mid chắc chắn không phải, loại
    return lo
```

Khuôn mẫu này dùng khoảng nửa mở `[lo, hi)`, nên khác mục 1 ở ba chỗ: khởi tạo `hi = len(nums)`, điều kiện `lo < hi`, và `hi = mid` thay vì `mid - 1`. Đừng trộn hai kiểu trong cùng một hàm.

Hai ứng dụng trực tiếp trên mảng tăng dần:

```python
n = len(nums)

# biên trái: chỉ số đầu tiên có nums[i] >= target
left = first_true(0, n, lambda i: nums[i] >= target)

# biên phải: chỉ số đầu tiên có nums[i] > target
right = first_true(0, n, lambda i: nums[i] > target)

# số lần target xuất hiện = right - left
# target có trong mảng khi left < n và nums[left] == target
```

Python có sẵn hai hàm này trong module `bisect`: `bisect_left(nums, target)` là biên trái, `bisect_right(nums, target)` là biên phải. Trong phỏng vấn nên tự viết được trước, rồi hỏi người phỏng vấn có được dùng `bisect` không.

## 3. Binary search trên đáp án

Khi đề hỏi "giá trị nhỏ nhất sao cho làm được việc X", ta không tìm trong mảng mà tìm trên khoảng giá trị của đáp án. Điều kiện áp dụng là tính đơn điệu: nếu giá trị v làm được thì mọi giá trị lớn hơn v cũng làm được. Khi đó dãy "làm được hay không" có dạng False, False, True, True, và đây chính là bài tìm True đầu tiên ở mục 2.

Cách làm luôn gồm ba bước:

1. Xác định khoảng của đáp án: giá trị nhỏ nhất và lớn nhất có thể.
2. Viết hàm `feasible(v)` trả lời "với giá trị v thì có làm được không", thường là một lượt duyệt O(n).
3. Binary search tìm v nhỏ nhất có `feasible(v)` đúng.

Ví dụ: có dãy kiện hàng phải chở theo đúng thứ tự trong tối đa `days` ngày, tìm tải trọng tàu nhỏ nhất.

```python
def min_capacity(weights, days):
    def feasible(cap):
        used, load = 1, 0
        for w in weights:
            if load + w > cap:     # kiện này không vừa, sang ngày mới
                used += 1
                load = 0
            load += w
        return used <= days

    lo, hi = max(weights), sum(weights)   # hi chắc chắn làm được
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

Độ phức tạp là O(n log R), với R là độ rộng khoảng đáp án. Chọn `lo` là `max(weights)` vì tàu phải chở được kiện nặng nhất; chọn sai khoảng là lỗi phổ biến nhất của dạng này.

Dấu hiệu nhận ra dạng này: đề có cụm "minimum ... such that" hoặc "maximize the minimum", và việc kiểm tra một đáp án cho trước dễ hơn nhiều so với tìm thẳng đáp án.

## 4. Stack cơ bản

Stack là cấu trúc vào sau ra trước. Dùng nó khi thứ vừa gặp gần nhất là thứ cần xử lí trước: cặp lồng nhau, thao tác hoàn tác, hay phần tử "chờ" một phần tử đến sau để được giải quyết.

Trong Python, stack là một list:

```python
stack = []
stack.append(x)      # push, O(1)
top = stack[-1]      # xem đỉnh, không lấy ra
x = stack.pop()      # pop, O(1)
if not stack: ...    # kiểm tra rỗng
```

`stack[-1]` và `stack.pop()` trên list rỗng sẽ báo `IndexError`. Luôn kiểm tra `if stack` trước, và trong điều kiện ghép thì đặt nó lên đầu: `while stack and stack[-1] == x`.

Khuôn mẫu "so với đỉnh rồi quyết định push hay pop", ví dụ xoá mọi cặp kí tự liền kề giống nhau cho tới khi không còn:

```python
def remove_adjacent_pairs(s):
    stack = []
    for ch in s:
        if stack and stack[-1] == ch:
            stack.pop()            # ch triệt tiêu với đỉnh
        else:
            stack.append(ch)
    return "".join(stack)
```

Với `"abbaca"` kết quả là `"ca"`: xoá `bb` làm hai chữ `a` đứng cạnh nhau và bị xoá tiếp. Stack xử lí chuỗi phản ứng này trong một lượt duyệt, O(n).

Hai điều cần nhớ khi kết thúc vòng lặp:

- Stack còn lại gì thường là một phần của đáp án. Với bài kiểm tra hợp lệ, stack phải rỗng.
- Nhiều bài cần lưu chỉ số thay vì giá trị, vì từ chỉ số lấy được giá trị còn ngược lại thì không.

## 5. Monotonic stack

Monotonic stack trả lời câu hỏi "với mỗi phần tử, phần tử lớn hơn (hoặc nhỏ hơn) gần nhất về một phía là gì" trong O(n) thay vì O(n²). Ý tưởng: stack giữ các phần tử đang chờ câu trả lời, và luôn được giữ theo thứ tự đơn điệu.

Ví dụ tìm phần tử lớn hơn kế tiếp bên phải của mỗi vị trí, không có thì là -1:

```python
def next_greater(nums):
    res = [-1] * len(nums)
    stack = []                         # chỉ số các phần tử đang chờ
    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            j = stack.pop()
            res[j] = x                 # x là câu trả lời cho vị trí j
        stack.append(i)
    return res
```

Chạy tay với `[2, 1, 5, 3]`:

| i | x | Việc xảy ra | Stack sau bước này (chỉ số) | res |
| --- | --- | --- | --- | --- |
| 0 | 2 | push | \[0\] | \[-1, -1, -1, -1\] |
| 1 | 1 | 1 không lớn hơn 2, push | \[0, 1\] | \[-1, -1, -1, -1\] |
| 2 | 5 | 5 lớn hơn 1 và 2, pop cả hai rồi push | \[2\] | \[5, 5, -1, -1\] |
| 3 | 3 | 3 không lớn hơn 5, push | \[2, 3\] | \[5, 5, -1, -1\] |

Giá trị trong stack luôn giảm dần từ đáy lên đỉnh. Lí do: phần tử nào nhỏ hơn x đều đã bị pop trước khi x được push. Phần tử còn lại trong stack khi hết vòng lặp là những phần tử không có câu trả lời.

Vì sao O(n) dù có `while` lồng trong `for`: mỗi chỉ số được push đúng một lần và pop tối đa một lần. Đây là cùng lập luận với sliding window ở ca 1.

Bốn biến thể chỉ khác nhau ở dấu so sánh và hướng duyệt:

| Cần tìm | Dấu trong `while` | Stack giữ thứ tự |
| --- | --- | --- |
| Lớn hơn kế tiếp bên phải | `nums[top] < x` | Giảm dần |
| Nhỏ hơn kế tiếp bên phải | `nums[top] > x` | Tăng dần |
| Lớn hơn gần nhất bên trái | Duyệt từ phải sang trái, `nums[top] < x` | Giảm dần |
| Nhỏ hơn gần nhất bên trái | Duyệt từ phải sang trái, `nums[top] > x` | Tăng dần |

Nếu đề hỏi khoảng cách thay vì giá trị, ghi `i - j` thay cho `x`. Đó là lí do stack lưu chỉ số.

## 6. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Mảng đã sắp xếp, yêu cầu O(log n) | Binary search |
| Vị trí đầu tiên hoặc cuối cùng của một giá trị, vị trí chèn | Tìm biên (mục 2) |
| Mảng sắp xếp bị xoay, mảng "núi", tìm đỉnh | Binary search với điều kiện loại nửa riêng |
| "Nhỏ nhất sao cho...", "lớn nhất sao cho...", kiểm tra dễ hơn tìm | Binary search trên đáp án (mục 3) |
| Ngoặc, thẻ lồng nhau, cặp mở và đóng | Stack |
| Tính biểu thức, hoàn tác, đường dẫn thư mục | Stack |
| "Phần tử lớn hơn hoặc nhỏ hơn kế tiếp", "bao nhiêu ngày cho tới khi" | Monotonic stack |
| Diện tích hình chữ nhật lớn nhất trong biểu đồ cột, hứng nước mưa | Monotonic stack |

Một gợi ý từ ràng buộc: nếu n tới 10⁹ hoặc đề đòi O(log n), gần như chắc chắn là binary search.

## 7. Bài luyện tập

Làm 4 bài chính theo thứ tự. Gợi ý nằm ở mục 9.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Easy | Tìm biên trái | O(log n) |
| 2 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary search trên mảng xoay | O(log n) |
| 3 | [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack cơ bản | O(n) |
| 4 | [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack | O(n) |

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Medium | Biên trái và biên phải |
| [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | Mảng xoay |
| [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Medium | Binary search trên đáp án |
| [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Stack tính biểu thức |
| [155. Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Thiết kế cấu trúc dữ liệu |

Với bài 33, hãy chạy tay trên giấy với `[4, 5, 6, 7, 0, 1, 2]` và hai target khác nhau trước khi code. Đây là bài khó nhất của ca này và rất hay được hỏi.

## 8. Tự kiểm tra cuối ca

- [ ] Khuôn mẫu khoảng đóng `[lo, hi]` và khoảng nửa mở `[lo, hi)` khác nhau ở ba chỗ nào?
- [ ] Vì sao viết `lo = mid` có thể gây lặp vô hạn, còn `hi = mid` trong khuôn mẫu tìm biên thì không?
- [ ] Điều kiện gì cho phép binary search trên đáp án?
- [ ] Vì sao monotonic stack là O(n) dù có hai vòng lặp lồng nhau?
- [ ] Vì sao monotonic stack thường lưu chỉ số chứ không lưu giá trị?
- [ ] Viết lại từ trí nhớ: `first_true` và `next_greater`.

## 9. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**35. Search Insert Position**

- Nấc 1: "vị trí chèn" có thể phát biểu lại thành "chỉ số đầu tiên thoả điều kiện gì"?
- Nấc 2: đó là chỉ số đầu tiên có `nums[i] >= target`. Dùng khuôn mẫu mục 2 với `hi = len(nums)`, để trường hợp target lớn hơn mọi phần tử trả về đúng n.

**33. Search in Rotated Sorted Array**

- Nấc 1: cắt mảng xoay tại `mid`, luôn có ít nhất một trong hai nửa là đoạn tăng dần bình thường. Làm sao biết nửa nào, và với nửa đó bạn kiểm tra được gì?
- Nấc 2: nếu `nums[lo] <= nums[mid]` thì nửa trái tăng dần; target nằm trong đó khi `nums[lo] <= target < nums[mid]`, khi đó `hi = mid - 1`, ngược lại `lo = mid + 1`. Nếu không thì nửa phải tăng dần; target nằm trong đó khi `nums[mid] < target <= nums[hi]`, khi đó `lo = mid + 1`, ngược lại `hi = mid - 1`.

**20. Valid Parentheses**

- Nấc 1: một ngoặc đóng phải khớp với ngoặc mở nào trong số các ngoặc mở đã gặp?
- Nấc 2: gặp ngoặc mở thì push. Gặp ngoặc đóng: nếu stack rỗng hoặc đỉnh không phải ngoặc mở tương ứng thì sai, ngược lại pop. Dùng dict từ ngoặc đóng sang ngoặc mở. Cuối cùng stack phải rỗng.

**739. Daily Temperatures**

- Nấc 1: "bao nhiêu ngày tới khi ấm hơn" là khoảng cách tới thứ gì ở mục 5?
- Nấc 2: dùng khuôn mẫu `next_greater`, khởi tạo `res` toàn 0, và khi pop j thì ghi `res[j] = i - j`.

**Bài thêm, chỉ nấc 1**

- 34: hai lần tìm biên, một lần với `>=` và một lần với `>`.
- 153: so `nums[mid]` với `nums[hi]` để biết phần tử nhỏ nhất nằm bên nào.
- 875: đáp án nằm trong khoảng từ 1 tới `max(piles)`; viết hàm kiểm tra một tốc độ cho trước có kịp giờ không.
- 150: gặp số thì push, gặp toán tử thì pop hai số; chú ý thứ tự hai toán hạng và phép chia làm tròn về 0.
- 155: mỗi phần tử trong stack có thể mang kèm thông tin gì để biết min tại thời điểm đó?
