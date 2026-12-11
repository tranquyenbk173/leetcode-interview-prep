# Ca 1 — Array, Hash Map, Two Pointers, Sliding Window

Ca này dạy bốn công cụ xuất hiện nhiều nhất trong phỏng vấn: array với prefix sum, hash map, two pointers và sliding window. Đọc lí thuyết khoảng 30 phút, sau đó làm 4 bài ở cuối.

## Cách dùng tài liệu

1. Đọc phần lí thuyết và tự gõ lại từng khuôn mẫu code một lần, không copy.
2. Với mỗi bài luyện: tự nghĩ 15 phút. Nêu brute force trước, rồi mới tối ưu.
3. Sau 15 phút chưa có hướng: xem gợi ý nấc 1 ở cuối tài liệu, nghĩ tiếp.
4. Sau 30 phút chưa xong: xem gợi ý nấc 2 hoặc lời giải trên LeetCode.
5. Nếu đã xem lời giải: đóng lại, tự code từ đầu cho tới khi qua hết test.
6. Đánh dấu bài nào phải xem gợi ý. Làm lại các bài đó sau 2–3 ngày.

Khi kẹt, hãy viết ý tưởng và chỗ kẹt ra bằng lời trước khi xem gợi ý. Code trong tài liệu dùng Python.

## 1. Array, độ phức tạp và prefix sum

Việc đầu tiên khi đọc đề là nhìn ràng buộc của n, vì nó cho biết độ phức tạp mà người ra đề mong đợi.

| Ràng buộc n | Độ phức tạp chấp nhận được | Kĩ thuật thường gặp |
| --- | --- | --- |
| n ≤ 20 | O(2^n) | Backtracking, bitmask |
| n ≤ 1.000 | O(n²) | Hai vòng lặp, DP 2D |
| n ≤ 100.000 | O(n log n) hoặc O(n) | Sort, heap, hash map, two pointers, sliding window |
| n ≥ 1.000.000 | O(n) hoặc O(log n) | Một lượt duyệt, binary search |

Chi phí thao tác trên list của Python cần thuộc lòng:

- Truy cập `a[i]`, `append`, `pop()` ở cuối: O(1).
- `insert(0, x)`, `pop(0)`, `x in a`, cắt lát `a[i:j]`: O(n). Cần lấy ở đầu thì dùng `collections.deque`.
- `sort()`: O(n log n).

**Prefix sum** trả lời câu hỏi "tổng đoạn từ l đến r" trong O(1) sau O(n) chuẩn bị. Đặt `prefix[i]` là tổng của i phần tử đầu tiên.

```python
prefix = [0] * (len(nums) + 1)
for i, x in enumerate(nums):
    prefix[i + 1] = prefix[i] + x

# tổng nums[l..r], tính cả hai đầu
total = prefix[r + 1] - prefix[l]
```

Dùng mảng dài n + 1 với `prefix[0] = 0` để không phải xử lí riêng trường hợp l = 0. Lỗi lệch một chỉ số ở đây là lỗi phổ biến nhất của dạng này.

## 2. Hash map và hash set

Hash map đổi bộ nhớ lấy tốc độ: tra cứu, thêm và xoá đều O(1) trung bình, nên nó thường biến lời giải O(n²) thành O(n). Câu hỏi gợi ra nó: "mình có đang tìm lại một thứ đã thấy trước đó không?"

Bốn cách dùng cần nhớ:

- **Nhớ cái đã thấy.** Duyệt một lượt, tại mỗi phần tử hỏi map về thứ mình cần, rồi mới ghi phần tử hiện tại vào.
- **Đếm tần suất.** `Counter(s)` cho số lần xuất hiện của từng phần tử.
- **Gom nhóm theo khoá chuẩn hoá.** Các phần tử "tương đương" được đưa về cùng một khoá, dùng `defaultdict(list)`.
- **Set để kiểm tra có mặt.** `x in s` là O(1) với set, O(n) với list.

Khuôn mẫu "nhớ cái đã thấy", ví dụ kiểm tra có hai phần tử bằng nhau cách nhau không quá k vị trí:

```python
def has_near_duplicate(nums, k):
    last = {}                      # giá trị -> chỉ số gần nhất
    for i, x in enumerate(nums):
        if x in last and i - last[x] <= k:
            return True
        last[x] = i                # ghi sau khi đã hỏi
    return False
```

Khuôn mẫu đếm và gom nhóm:

```python
from collections import Counter, defaultdict

count = Counter(nums)              # count[x] = số lần x xuất hiện

groups = defaultdict(list)
for item in items:
    groups[key_of(item)].append(item)
```

Ba điểm hay sai:

- Khoá phải bất biến: dùng `tuple` hoặc `str`, không dùng được `list`.
- Thứ tự "hỏi rồi mới ghi" quyết định có ghép một phần tử với chính nó hay không.
- Prefix sum kết hợp hash map giải được bài "đếm đoạn con có tổng bằng k" kể cả khi có số âm: tổng đoạn bằng k nghĩa là `prefix[j] - prefix[i] = k`, nên tại mỗi j ta hỏi map đã gặp `prefix[j] - k` bao nhiêu lần.

## 3. Two pointers

Two pointers thay hai vòng lặp lồng nhau bằng hai chỉ số chỉ đi một chiều, nên tổng số bước là O(n) và bộ nhớ phụ là O(1). Có hai kiểu.

**Kiểu ngược chiều** dùng trên mảng đã sắp xếp: một con trỏ ở đầu, một ở cuối, tiến vào giữa. Ví dụ tìm hai số có tổng bằng target trong mảng tăng dần:

```python
def pair_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return l, r
        if s < target:
            l += 1                 # cần tổng lớn hơn
        else:
            r -= 1                 # cần tổng nhỏ hơn
    return None
```

Vì sao được phép bỏ qua: nếu `nums[l] + nums[r] < target` thì `nums[l]` ghép với mọi phần tử còn lại cũng nhỏ hơn target, vì `nums[r]` đã là số lớn nhất. Do đó loại `nums[l]` không làm mất đáp án nào. Trong phỏng vấn, nói được lập luận này quan trọng ngang với viết đúng code.

**Kiểu cùng chiều** (chậm và nhanh) dùng để sửa mảng tại chỗ: con trỏ nhanh đọc, con trỏ chậm chỉ vào vị trí ghi tiếp theo. Ví dụ bỏ phần tử trùng trong mảng đã sắp xếp:

```python
def dedupe_sorted(nums):
    write = 0
    for read in range(len(nums)):
        if read == 0 or nums[read] != nums[read - 1]:
            nums[write] = nums[read]
            write += 1
    return write                   # độ dài phần giữ lại
```

Bất biến cần giữ trong đầu: mọi thứ trước `write` là kết quả đúng cho phần đã đọc.

Hai lưu ý:

- Nếu mảng chưa sắp xếp và đề không cần giữ chỉ số gốc, sort trước rồi dùng two pointers là lựa chọn hợp lệ, chi phí O(n log n).
- Bài tìm bộ ba hoặc bộ bốn thường là cố định một phần tử bằng vòng lặp ngoài, rồi chạy two pointers trên phần còn lại.

## 4. Sliding window

Sliding window là two pointers cùng chiều áp dụng cho đoạn con liên tiếp: thay vì tính lại từng đoạn, ta cập nhật trạng thái khi thêm một phần tử bên phải và bỏ một phần tử bên trái. Mỗi con trỏ đi tối đa n bước nên tổng là O(n), dù có vòng `while` lồng bên trong.

**Cửa sổ cố định** độ dài k, ví dụ tổng lớn nhất của k phần tử liên tiếp:

```python
def max_window_sum(nums, k):
    window = sum(nums[:k])
    best = window
    for r in range(k, len(nums)):
        window += nums[r] - nums[r - k]   # thêm phải, bỏ trái
        best = max(best, window)
    return best
```

**Cửa sổ co giãn, tìm đoạn dài nhất thoả điều kiện.** Mở rộng bên phải; khi cửa sổ vi phạm thì thu bên trái cho tới khi hợp lệ lại. Ví dụ đoạn dài nhất có tối đa k kí tự khác nhau:

```python
from collections import defaultdict


def longest_at_most_k_distinct(s, k):
    count = defaultdict(int)
    l = best = 0
    for r, ch in enumerate(s):
        count[ch] += 1                    # 1. thêm phần tử phải
        while len(count) > k:             # 2. thu khi vi phạm
            count[s[l]] -= 1
            if count[s[l]] == 0:
                del count[s[l]]
            l += 1
        best = max(best, r - l + 1)       # 3. cửa sổ đang hợp lệ
    return best
```

**Cửa sổ co giãn, tìm đoạn ngắn nhất thoả điều kiện.** Đảo lại: khi cửa sổ đã thoả, ghi nhận kết quả rồi thu bên trái để thử làm nó ngắn hơn.

```python
for r in range(n):
    add(nums[r])
    while window_is_valid():
        best = min(best, r - l + 1)
        remove(nums[l])
        l += 1
```

Điều kiện để sliding window đúng là tính đơn điệu: mở rộng cửa sổ chỉ đẩy điều kiện theo một hướng, thu hẹp đẩy theo hướng ngược lại. Với tổng, điều này chỉ đúng khi mọi số không âm. Có số âm thì sliding window sai, phải chuyển sang prefix sum kết hợp hash map.

## 5. Nhận dạng dạng bài

Khi đọc đề, tìm các dấu hiệu dưới đây trước khi nghĩ tới code.

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Tìm cặp hoặc phần bù, mảng chưa sắp xếp, cần chỉ số gốc | Hash map "nhớ cái đã thấy" |
| Đếm, tìm trùng lặp, anagram, gom nhóm | Counter hoặc hash map theo khoá chuẩn hoá |
| Mảng đã sắp xếp, tìm cặp hoặc bộ ba theo tổng | Two pointers ngược chiều |
| Sửa mảng tại chỗ, bộ nhớ phụ O(1) | Two pointers cùng chiều |
| Palindrome, so hai đầu | Two pointers ngược chiều |
| Đoạn con hoặc xâu con liên tiếp, dài nhất hoặc ngắn nhất thoả điều kiện | Sliding window co giãn |
| Đoạn con liên tiếp độ dài đúng bằng k | Sliding window cố định |
| Tổng đoạn con, có số âm, hoặc đếm số đoạn | Prefix sum kết hợp hash map |
| Nhiều truy vấn tổng trên cùng một mảng | Prefix sum |

Lưu ý phân biệt: "subarray" và "substring" là liên tiếp, còn "subsequence" thì không. Sliding window chỉ áp dụng cho loại liên tiếp.

## 6. Bài luyện tập

Làm 4 bài chính theo thứ tự, mỗi bài tối đa 30 phút tự giải. Gợi ý nằm ở mục 8 cuối tài liệu để bạn không vô tình đọc thấy.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hash map | O(n) |
| 2 | [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Hash map gom nhóm | O(n · L log L) hoặc O(n · L) |
| 3 | [15. 3Sum](https://leetcode.com/problems/3sum/) | Medium | Sort và two pointers | O(n²) |
| 4 | [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Sliding window co giãn | O(n) |

Bài thêm, dùng khi còn thời gian hoặc cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two pointers ngược chiều, lập luận vì sao được bỏ qua |
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | Sliding window "ngắn nhất" |
| [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Hash set |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix sum kết hợp hash map |

Với mỗi bài, trước khi code hãy viết ra ba dòng: brute force và độ phức tạp của nó, ý tưởng tối ưu, và các trường hợp biên (mảng rỗng, một phần tử, toàn phần tử giống nhau, số âm).

## 7. Tự kiểm tra cuối ca

Bạn nắm chắc ca này khi trả lời được các câu sau mà không nhìn lại tài liệu.

- [ ] Vì sao two pointers ngược chiều cần mảng đã sắp xếp, và vì sao bỏ qua một phần tử không làm mất đáp án?
- [ ] Vì sao sliding window có vòng `while` lồng trong `for` mà vẫn là O(n)?
- [ ] Khi nào sliding window sai với bài tổng đoạn con, và thay bằng gì?
- [ ] Trong khuôn mẫu "nhớ cái đã thấy", đổi thứ tự thành "ghi rồi mới hỏi" thì sai ở đâu?
- [ ] Viết lại từ trí nhớ ba khuôn mẫu: prefix sum, two pointers ngược chiều, sliding window "dài nhất".

## 8. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**1. Two Sum**

- Nấc 1: với mỗi số x, số cần ghép với nó là bao nhiêu? Làm sao biết ngay số đó đã xuất hiện hay chưa?
- Nấc 2: giữ map từ giá trị sang chỉ số. Tại mỗi x, hỏi map về `target - x` trước, rồi mới ghi x vào.

**49. Group Anagrams**

- Nấc 1: hai từ là anagram của nhau thì có chung một thứ gì đó tính được từ mỗi từ. Thứ đó làm khoá được không?
- Nấc 2: khoá là xâu đã sắp xếp kí tự, hoặc tuple 26 số đếm. Gom bằng `defaultdict(list)`.

**15. 3Sum**

- Nấc 1: sort mảng. Nếu cố định một phần tử thì phần còn lại là bài gì bạn đã biết?
- Nấc 2: vòng ngoài chọn i, two pointers trên đoạn bên phải i với tổng cần là `-nums[i]`. Phần khó là tránh bộ ba trùng: bỏ qua i nếu `nums[i] == nums[i-1]`, và sau khi tìm được một bộ thì đẩy con trỏ trái qua hết các giá trị lặp.

**3. Longest Substring Without Repeating Characters**

- Nấc 1: đây là cửa sổ co giãn kiểu "dài nhất". Điều kiện vi phạm là gì, và cần lưu trạng thái gì để phát hiện nó?
- Nấc 2: giữ set các kí tự trong cửa sổ. Khi `s[r]` đã có trong set, bỏ dần `s[l]` và tăng l cho tới khi hết trùng, rồi mới thêm `s[r]`.

**Bài thêm, chỉ nấc 1**

- 11: di chuyển cạnh nào thì còn cơ hội tăng diện tích, cạnh ngắn hay cạnh dài?
- 209: mọi số đều dương, nên tổng cửa sổ đơn điệu theo độ dài.
- 128: chỉ bắt đầu đếm từ x khi `x - 1` không có trong set.
- 560: có số âm, xem lại điểm cuối của mục 2.
