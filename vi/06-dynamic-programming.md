# Ca 6 — Dynamic Programming và xưởng greedy

Ca này dạy dynamic programming, công cụ dùng khi greedy sai. Mục 8 là một xưởng riêng về greedy: cách lập luận, chứng minh và tìm phản ví dụ, kèm bài tập không cần code.

## 0. Khởi động

Buổi này khởi động bằng danh sách làm lại, không nhìn code cũ. Ưu tiên những bài bạn đã phải xem gợi ý hoặc lời giải, vì đó đúng là những bài bạn chưa thật sự biết.

| Bài | Vì sao đáng làm lại | Thời gian đích |
| --- | --- | --- |
| [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Bài dễ trộn lẫn hai khuôn mẫu binary search nhất | 15 phút |
| [15. 3Sum](https://leetcode.com/problems/3sum/) | Phần tránh bộ ba trùng rất dễ quên sau vài ngày | 15 phút |
| [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Hai cái bẫy: không có quả tươi nào, và đếm thừa một phút | 20 phút |
| [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Khuôn mẫu tìm biên ở dạng gọn nhất | 10 phút |
| [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Cùng ý với bài 33, kiểm tra xem bạn có thật hiểu nó | 10 phút |

Nếu hết thời gian thì bỏ hai bài cuối, đừng bỏ bài 33 và 994.

Một bài đạt khi: viết xong trong thời gian đích, không mở code cũ hay gợi ý, và qua ngay lần Submit đầu.

## 1. Vì sao cần DP

Nhớ ví dụ ở mục 4 ca 5: đổi số tiền 6 với các mệnh giá 1, 3, 4. Quy tắc tham lam "lấy đồng lớn nhất còn vừa" cho 4 + 1 + 1, tức 3 đồng, trong khi 3 + 3 chỉ cần 2 đồng.

Greedy hỏng vì nó **chỉ thử một đường đi**. Lựa chọn đầu tiên trông tốt nhất (đồng 4) lại chặn mất lời giải tốt nhất toàn cục.

Hướng ngược lại là thử **mọi** lựa chọn đầu tiên. Với số tiền 6, có ba khả năng cho đồng đầu tiên, và mỗi khả năng đưa về một bài toán nhỏ hơn cùng dạng:

```
f(6) = 1 + min( f(5),    # dùng đồng 1
                f(3),    # dùng đồng 3
                f(2) )   # dùng đồng 4
```

Làm đúng như vậy cho `f(5)`, `f(3)`, `f(2)` và cứ thế xuống tới `f(0) = 0`.

Đây mới chỉ là vét cạn bằng đệ quy, và nó rất chậm: cây đệ quy phình theo cấp số nhân. Nhưng hãy đếm xem `f(2)` bị gọi bao nhiêu lần: một lần từ `f(6)`, một lần từ `f(5)`, một lần từ `f(3)`, và mỗi lần đều tính lại từ đầu dù kết quả luôn giống nhau.

**Đó chính là chỗ DP ra tay.** Dynamic programming = vét cạn có cấu trúc + ghi lại kết quả đã tính để không tính lại. Nhờ thế độ phức tạp từ cấp số nhân xuống đa thức.

Hai điều kiện để áp dụng được, có tên riêng và nên nói đúng tên khi phỏng vấn:

- **Cấu trúc con tối ưu:** lời giải tối ưu của bài lớn được ghép từ lời giải tối ưu của các bài con. Ở đây: cách đổi 6 tốt nhất chứa cách đổi 3 tốt nhất.
- **Bài con lặp lại:** cùng một bài con xuất hiện nhiều lần. Nếu không lặp lại thì ghi nhớ cũng vô ích, và bài đó chỉ là chia để trị bình thường.

Một cách nhớ gọn: greedy chọn một lần rồi đi tiếp, DP thử hết rồi nhớ lại.

## 2. Hai thành phần của một lời giải DP

Mọi bài DP, dù khó tới đâu, đều quy về việc trả lời hai câu. Khi phỏng vấn, nói ra hai câu này trước khi viết dòng code nào.

### Câu 1: trạng thái là gì

Định nghĩa `dp[...]` bằng một câu tiếng Việt hoàn chỉnh, không phải bằng công thức.

Ví dụ tốt: "`dp[a]` là số đồng ít nhất để đổi đúng số tiền `a`".

Ví dụ tồi: "`dp[i]` là kết quả tại `i`". Câu này không nói gì cả, và nó là lí do người ta viết sai công thức ở bước sau.

Một phép thử nhanh: nếu bạn không nói được `dp[i]` nghĩa là gì khi chỉ nhìn riêng nó, tách khỏi code, thì trạng thái chưa đúng.

Có hai kiểu định nghĩa hay gặp, và chọn nhầm là lỗi phổ biến:

- **"Xét i phần tử đầu tiên"**: `dp[i]` tính trên đoạn từ 0 tới i-1. Dùng khi đáp án là `dp[n]`.
- **"Kết thúc đúng tại i"**: `dp[i]` bắt buộc dùng phần tử i. Dùng khi đáp án là `max(dp)` chứ không phải `dp[n-1]`, ví dụ bài dãy con tăng dài nhất.

### Câu 2: công thức truy hồi và trường hợp cơ sở

Từ trạng thái `dp[i]`, hỏi: **lựa chọn cuối cùng có thể là gì?** Liệt kê hết các khả năng, mỗi khả năng dẫn về một trạng thái nhỏ hơn đã biết.

Với bài đổi tiền: đồng cuối cùng là một trong các mệnh giá `c`, nên

```latex
dp[a] = 1 + \min_{c \le a} dp[a - c]
```

Trường hợp cơ sở: `dp[0] = 0`, không cần đồng nào để đổi số tiền 0.

Hai chỗ bắt buộc phải kiểm tra trước khi code:

- **Thứ tự tính.** Khi tính `dp[a]`, mọi `dp[a - c]` phải đã có sẵn. Ở đây `a - c < a` nên duyệt `a` tăng dần là đúng.
- **Trạng thái không đạt được.** Một số tiền có thể không đổi được, ví dụ đổi 3 với mỗi mệnh giá 2. Phải có một giá trị đánh dấu riêng, thường là vô cực, và đừng để nó lẫn với một đáp án thật.

### Độ phức tạp

Công thức chung: **số trạng thái × chi phí tính mỗi trạng thái**.

Bài đổi tiền có `amount` trạng thái, mỗi trạng thái duyệt qua `len(coins)` mệnh giá, nên O(amount × số mệnh giá). Nói được câu này là đủ, không cần nghĩ thêm.

## 3. Hai cách cài đặt

Cùng một công thức truy hồi viết được theo hai kiểu. Biết cả hai thì khi phỏng vấn bạn chọn cái nào dễ diễn đạt hơn cho bài đó.

### Top-down: đệ quy có ghi nhớ

Viết hàm đệ quy đúng như công thức, rồi thêm một decorator để Python tự ghi nhớ kết quả.

```python
from functools import lru_cache

def coin_change(coins, amount):
    @lru_cache(maxsize=None)
    def f(a):
        if a == 0:
            return 0
        best = float("inf")
        for c in coins:
            if c <= a:
                best = min(best, f(a - c) + 1)
        return best
    res = f(amount)
    return -1 if res == float("inf") else res
```

Ưu điểm: code gần như chép thẳng công thức, không phải nghĩ thứ tự tính, và chỉ tính những trạng thái thực sự cần.

Nhược điểm: vẫn là đệ quy, nên dính giới hạn độ sâu 1000 như đã bàn ở ca 4. Tham số truyền vào phải bất biến để làm khoá cache, nên không truyền `list` mà phải dùng `tuple`, hoặc để list ở ngoài như trên.

### Bottom-up: điền bảng bằng vòng lặp

Tính từ trường hợp cơ sở đi lên, mỗi trạng thái đúng một lần.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount          # dp[a] = số đồng ít nhất để đổi a
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return -1 if dp[amount] == INF else dp[amount]
```

Đã chạy thử: `coins = [1,3,4], amount = 6` cho 2, đúng như lập luận ở mục 1; `[1,2,5]` với 11 cho 3; `[2]` với 3 cho -1; `amount = 0` cho 0.

Ưu điểm: không đệ quy nên không sợ tràn stack, và thường nhanh hơn vì không tốn chi phí gọi hàm. Còn cho phép tối ưu bộ nhớ, xem mục 4.

Nhược điểm: phải tự xác định thứ tự duyệt, và tính cả những trạng thái không cần tới.

### Cách làm khi phỏng vấn

Nếu bí, viết top-down trước vì nó gần với cách nghĩ nhất: nói công thức, chép thành hàm đệ quy, thêm `lru_cache`. Sau đó nói thêm một câu rằng bạn đổi được sang bottom-up để tránh đệ quy. Người phỏng vấn quan tâm công thức hơn kiểu cài.

## 4. DP 1D

Đây là dạng chiếm phần lớn bài DP mức medium: trạng thái chỉ cần một chỉ số.

### Ví dụ 1: leo cầu thang

Mỗi lần leo được 1 hoặc 2 bậc. Có bao nhiêu cách leo hết n bậc?

Trạng thái: `dp[i]` là số cách leo tới bậc `i`.

Lựa chọn cuối cùng: bước cuối là 1 bậc (từ `i-1`) hoặc 2 bậc (từ `i-2`). Hai nhóm này không trùng nhau và phủ hết, nên cộng lại:

```latex
dp[i] = dp[i-1] + dp[i-2]
```

Cơ sở: `dp[1] = 1`, `dp[2] = 2`.

```python
def climb(n):
    if n <= 2:
        return n
    prev2, prev1 = 1, 2
    for _ in range(3, n + 1):
        prev2, prev1 = prev1, prev1 + prev2
    return prev1
```

Đã chạy thử, n = 1..7 cho 1, 2, 3, 5, 8, 13, 21.

**Đây cũng là mẫu tối ưu bộ nhớ đáng nhớ:** công thức chỉ nhìn lùi hai bước, nên không cần giữ cả mảng `dp`, chỉ cần hai biến. Bộ nhớ từ O(n) xuống O(1). Khi phỏng vấn, viết mảng trước cho dễ kiểm tra, rồi nêu câu này như một cải tiến.

### Ví dụ 2: House Robber

Mỗi nhà có một số tiền, không được trộm hai nhà liền kề. Tổng lớn nhất là bao nhiêu?

Lựa chọn cuối cùng: nhà `i` **lấy** hoặc **không lấy**.

- Lấy: cộng `nums[i]` vào kết quả tốt nhất tính tới `i-2`.
- Không lấy: giữ nguyên kết quả tốt nhất tính tới `i-1`.

Hai lựa chọn đó viết thành công thức truy hồi:

```latex
dp[i] = \max(dp[i-1],\ dp[i-2] + nums[i])
```

Cơ sở: `dp[0] = nums[0]` và `dp[1] = max(nums[0], nums[1])`.

```python
def rob_table(nums):
    if len(nums) == 1:
        return nums[0]
    dp = [0] * len(nums)
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])
    for i in range(2, len(nums)):
        dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    return dp[-1]
```

Công thức chỉ nhìn lùi hai bước, nên nén được xuống hai biến đúng như bài leo cầu thang. Ở bản dưới, `take` chính là `dp[i-2] + nums[i]` và `skip` chính là `dp[i-1]`:

```python
def rob(nums):
    take, skip = 0, 0          # take: lấy nhà vừa xét; skip: không lấy
    for x in nums:
        take, skip = skip + x, max(skip, take)
    return max(take, skip)
```

Đã chạy thử: `[1,2,3,1]` cho 4, `[2,7,9,3,1]` cho 12, `[5]` cho 5, `[2,1,1,2]` cho 4.

Chú ý dòng gán đôi: vế phải được tính **xong** bằng giá trị cũ rồi mới gán, nên `skip + x` dùng `skip` của vòng trước. Nếu tách thành hai dòng riêng thì phải lưu biến tạm, không thì sai.

### Khuôn mẫu chung

```python
dp = [giá trị cơ sở] * (n + 1)
for i in range(...):              # theo thứ tự sao cho trạng thái nhỏ hơn đã có
    for mỗi lựa chọn cuối cùng:
        dp[i] = tốt hơn(dp[i], dp[trạng thái nhỏ hơn] + chi phí)
return dp[n]
```

Ba câu hỏi để tự kiểm tra trước khi chạy: `dp[i]` nghĩa là gì, cơ sở đúng chưa, và vòng lặp có đảm bảo trạng thái nhỏ hơn đã được tính không.

## 5. DP kiểu ba lô

Dạng này có thêm một chiều: ngoài "đã xét tới món nào" còn phải nhớ "đã dùng bao nhiêu sức chứa". Nó chính là bài mà greedy theo tỉ lệ đã thất bại ở ca 5.

### Ba lô 0/1

Mỗi món chỉ lấy trọn hoặc bỏ. Tối đa hoá tổng giá trị trong giới hạn sức chứa.

Trạng thái đầy đủ là hai chiều: `dp[i][w]` là giá trị lớn nhất khi chỉ được chọn trong `i` món đầu và sức chứa còn `w`. Lựa chọn cuối cùng: lấy món `i` hay không.

Nhưng vì `dp[i]` chỉ phụ thuộc `dp[i-1]`, có thể dùng một mảng một chiều và ghi đè:

```python
def knapsack(weights, values, cap):
    dp = [0] * (cap + 1)              # dp[w] = giá trị lớn nhất với sức chứa w
    for i in range(len(weights)):
        for w in range(cap, weights[i] - 1, -1):      # duyệt NGƯỢC
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[cap]
```

Chạy thử với chính phản ví dụ của greedy ở ca 5 (sức chứa 10; ba món nặng 6, 5, 5 với giá trị 7, 5, 5): DP cho 10, còn greedy theo tỉ lệ chỉ cho 7.

**Vì sao phải duyệt `w` ngược.** Khi tính `dp[w]`, ta muốn `dp[w - weights[i]]` là giá trị của vòng trước, tức chưa dùng món `i`. Duyệt ngược thì các ô nhỏ hơn chưa bị ghi đè trong vòng này.

Viết ra dạng hai chiều thì rõ ngay:

```latex
dp[i][w] = \max(dp[i-1][w],\ dp[i-1][w - w_i] + v_i)
```

Cả hai số hạng bên phải đều đọc **hàng i-1**, không số hạng nào đọc hàng i. Nên quy tắc "trạng thái nhỏ hơn phải có sẵn" ở mục 2 được **vòng lặp ngoài** bảo đảm: trước khi xét món `i`, cả hàng i-1 đã nằm sẵn trong mảng. Vòng `w` bên trong không tính trạng thái nhỏ hơn, nó chỉ ghi hàng i lên chỗ của hàng i-1 — và duyệt ngược là để giữ giá trị hàng i-1 khỏi bị ghi đè trước khi kịp đọc.

Duyệt xuôi không phải lỗi cú pháp, nó lặng lẽ giải một bài khác: ba lô **không giới hạn số lần lấy**. Thử một món nặng 5 giá trị 4 với sức chứa 10: bản đúng cho 4, bản duyệt xuôi cho 8 vì nó lấy món đó hai lần. Đây là lỗi kinh điển nhất của dạng ba lô.

Mẹo nhớ: **0/1 thì duyệt ngược, không giới hạn thì duyệt xuôi.** Bài đổi tiền ở mục 3 cho phép dùng một mệnh giá nhiều lần, nên nó duyệt xuôi.

### Biến thể hỏi đúng hay sai: chia mảng làm hai phần bằng nhau

Đề bài ([LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum/)): cho một mảng số nguyên dương, hỏi có chia được mảng thành hai tập con có tổng bằng nhau hay không. Mỗi phần tử phải thuộc đúng một trong hai tập. Ví dụ `[1,5,11,5]` chia được thành `[11]` và `[1,5,5]`, còn `[1,2,3,5]` thì không.

Khi đề chỉ hỏi "có đạt được không" thay vì "lớn nhất bao nhiêu", bảng chỉ cần kiểu `bool`.

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2:
        return False                  # tổng lẻ thì không chia đôi được
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True                      # tổng 0 luôn đạt được: không chọn gì
    for x in nums:
        for w in range(target, x - 1, -1):
            dp[w] = dp[w] or dp[w - x]
    return dp[target]
```

Đã chạy thử: `[1,5,11,5]` cho True, `[1,2,3,5]` cho False, `[2,2]` cho True.

Nhận ra được rằng "chia mảng làm hai phần bằng nhau" chính là "chọn một tập con có tổng bằng nửa tổng" là phần khó của bài. Phần còn lại là khuôn mẫu.

Độ phức tạp cả hai bài: O(n × cap) thời gian, O(cap) bộ nhớ. Lưu ý đây là **giả đa thức**: nó phụ thuộc giá trị của `cap` chứ không phải số chữ số của nó, nên `cap` cỡ 10⁹ là không chạy nổi. Nói được điều này khi phỏng vấn là một điểm cộng.

Nói cụ thể hơn: độ phức tạp được đo theo kích thước đầu vào, tức số kí tự cần để viết đầu vào ra. Với mảng n số thì kích thước đó chính là n, nên O(n²) là đa thức thật. Nhưng `cap = 1000000000` chỉ tốn 10 chữ số để viết, trong khi thuật toán chạy n × 10⁹ bước. Thêm một chữ số vào `cap` làm đầu vào dài thêm đúng một kí tự mà thời gian chạy tăng 10 lần — hàm mũ theo số chữ số, nên mới có chữ "giả". Hệ quả khi phỏng vấn: đọc ràng buộc của `cap` hoặc của tổng, không chỉ đọc n.

## 6. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Đếm số cách làm một việc | DP, cộng các nhánh |
| Lớn nhất hoặc nhỏ nhất, mà greedy có phản ví dụ | DP, lấy max hoặc min các nhánh |
| Có đạt được không, có chia được không | DP với bảng `bool` |
| Chọn một tập con thoả ràng buộc tổng | DP kiểu ba lô |
| Không được chọn hai phần tử liền kề | DP 1D kiểu House Robber |
| Dãy con (subsequence), không cần liên tiếp | DP, trạng thái "kết thúc tại i" |
| Hai chuỗi, so khớp hay biến đổi chuỗi này thành chuỗi kia | DP 2D, nội dung ca 7 |
| Lưới, đếm đường đi hoặc tổng nhỏ nhất | DP 2D trên lưới |

### Phân biệt greedy và DP

Đây là câu hỏi bạn sẽ tự đặt trong mọi bài tối ưu, nên có sẵn một quy trình:

1. Thử nghĩ một quy tắc greedy và phát biểu nó thành một câu.
2. Dành 2 phút tìm phản ví dụ theo các khuôn ở mục 8.
3. Tìm được phản ví dụ thì chuyển sang DP. Không tìm được thì thử phác một lập luận đổi chỗ; nếu lập luận trôi chảy thì dùng greedy.

Một dấu hiệu phụ nhưng khá đáng tin: nếu đề **cấm** một thứ gì đó (không được chọn hai phần tử liền kề, mỗi món chỉ lấy một lần, phải trọn món), khả năng cao là DP. Ràng buộc kiểu đó chính là thứ làm lựa chọn trước mắt ảnh hưởng tới tương lai, tức phá vỡ điều kiện greedy cần.

Ngược lại, nếu đề cho phép chia nhỏ tùy ý (ba lô phân số) hoặc chỉ hỏi đếm số lượng đối tượng rời nhau, greedy thường đúng.

## 7. Bài luyện tập

Bốn bài chính, theo đúng thứ tự lí thuyết ở trên. Gợi ý nằm ở mục 10.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | DP 1D, khuôn mẫu cơ bản | O(n) thời gian, O(1) bộ nhớ |
| 2 | [198. House Robber](https://leetcode.com/problems/house-robber/) | Medium | DP 1D, lấy hay không lấy | O(n) thời gian, O(1) bộ nhớ |
| 3 | [322. Coin Change](https://leetcode.com/problems/coin-change/) | Medium | DP kiểu ba lô không giới hạn | O(amount × số mệnh giá) |
| 4 | [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | Medium | Ba lô 0/1, bảng `bool` | O(n × tổng) |

Bài 1 và 2 nên xong trong 10 phút mỗi bài vì lí thuyết đã viết sẵn code. Bài 3 và 4 mới là phần luyện thật.

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [746. Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) | Easy | Biến thể bài 70, chú ý điểm xuất phát |
| [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Trạng thái "kết thúc tại i" |
| [139. Word Break](https://leetcode.com/problems/word-break/) | Medium | DP trên chuỗi, bảng `bool` |
| [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | Trạng thái "kết thúc tại i", O(n²) trước |
| [152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | Medium | Phải giữ hai trạng thái cùng lúc |
| [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | DP 2D, bắc cầu sang ca 7 |

Với mỗi bài, trước khi code hãy viết ra **hai dòng**: `dp[...]` nghĩa là gì, và công thức truy hồi. Viết hai dòng đó ra trước khi code. Định nghĩa sai là nguyên nhân của gần như mọi lỗi DP.

## 8. Xưởng greedy

Phần này không cần code. Mục tiêu là nói được trong 2 phút rằng một quy tắc greedy đúng hay sai, vì đó chính là việc bạn phải làm ở đầu mỗi bài phỏng vấn.

### Quy trình bốn bước

1. **Phát biểu quy tắc thành một câu** có dạng "luôn chọn ... trước". Không nói gọn được nghĩa là chưa có thuật toán.
2. **Tìm phản ví dụ trong 2 phút**, theo bốn khuôn bên dưới.
3. **Không tìm được thì thử chứng minh** bằng một trong hai mẫu bên dưới. Nếu viết trôi chảy, giữ greedy.
4. **Chứng minh kẹt ở đâu thì chính chỗ đó là gợi ý cho phản ví dụ.** Hai bước 2 và 3 nói chuyện với nhau, đừng làm riêng.

### Bốn khuôn tìm phản ví dụ

Gần như mọi phản ví dụ trong phỏng vấn rơi vào bốn khuôn này, và đều dưới 5 phần tử.

| Khuôn | Ý tưởng | Ví dụ đã gặp |
| --- | --- | --- |
| Món hời chặn đường | Một phần tử lớn/hấp dẫn chặn mất hai phần tử nhỏ cộng lại tốt hơn | Đổi tiền 1,3,4 với số 6; ba lô 0/1 |
| Giá trị bằng nhau | Cho nhiều phần tử trùng giá trị để phá các quy tắc "lớn nhất" hay "nhỏ nhất" | Min Stack với hai số 0 bằng nhau |
| Biên | n = 1, hai phần tử, số 0, số âm, mọi phần tử bằng nhau | `[2,5,0,0]` ở Jump Game |
| Phân bố khác, tổng như nhau | Giữ nguyên tổng nhưng đổi cách chia | Chia việc cho hai máy, câu B bên dưới |

Mẹo: bắt đầu từ lời giải tối ưu mà bạn muốn greedy bỏ lỡ, rồi dựng số liệu quanh nó. Dễ hơn nhiều so với thử mò từng mảng.

### Mẫu viết chứng minh đổi chỗ, bốn câu

Điền vào bốn chỗ trống là xong. Bạn nói bốn câu này khi phỏng vấn là đủ.

1. Gọi `g` là lựa chọn tham lam đầu tiên, tức \_\_\_.
2. Lấy `O` là một lời giải tối ưu bất kì không chứa `g`, và `o` là thứ `O` chọn ở vị trí đó.
3. Thay `o` bằng `g` vẫn hợp lệ, vì \_\_\_ (đây là chỗ dùng tính chất riêng của `g`).
4. Lời giải mới không tệ hơn, vì \_\_\_. Vậy tồn tại một lời giải tối ưu bắt đầu bằng `g`; lặp lại cho các bước sau.

Nếu bạn không điền nổi câu 3, khả năng cao là quy tắc sai, và phản ví dụ nằm ngay ở tình huống khiến việc thay thế không hợp lệ.

### Mẫu greedy luôn dẫn trước, ba câu

Dùng khi đề hỏi số lượng ("nhiều nhất bao nhiêu", "ít nhất bao nhiêu").

1. Xếp cả hai lời giải theo thứ tự: `g1, g2, ...` của greedy và `o1, o2, ...` của lời giải tối ưu.
2. Chứng minh bằng quy nạp rằng sau mỗi bước i, greedy ở vị trí "không tệ hơn" o\_i theo một đại lượng cụ thể (thường là điểm kết thúc, vị trí, hoặc tổng đã dùng).
3. Suy ra greedy không bao giờ cạn lựa chọn trước, nên số lượng của nó không thể kém hơn.

### Bài tập

Với mỗi quy tắc: ĐÚNG hay SAI? Sai thì đưa phản ví dụ, đúng thì nói câu số 3 của mẫu đổi chỗ. Trong 6 câu có 3 đúng, 3 sai.

**A.** Có n công việc, mỗi việc mất `t_i` phút, chạy lần lượt trên một máy. Muốn tổng thời gian chờ của tất cả các việc nhỏ nhất: **luôn chạy việc ngắn nhất trước**.

**B.** Cũng n công việc đó nhưng có **hai máy** chạy song song, muốn thời điểm cả hai máy cùng xong là sớm nhất: **xét việc theo thứ tự dài dần về ngắn, mỗi việc giao cho máy đang rảnh sớm hơn**.

**C.** Chọn đúng k phần tử của mảng, không được chọn hai phần tử liền kề, sao cho tổng lớn nhất: **luôn lấy phần tử lớn nhất còn hợp lệ**.

**D.** Có n người với chiều cao khác nhau, ghép thành n/2 cặp sao cho tổng chênh lệch chiều cao trong các cặp là nhỏ nhất: **sắp xếp rồi ghép hai người đứng cạnh nhau**.

**E.** Mỗi cuộc họp có khoảng thời gian và một **giá trị**. Chọn các cuộc không chồng lấn sao cho tổng giá trị lớn nhất: **chọn theo giá trị giảm dần, bỏ qua cuộc nào đụng cuộc đã chọn**.

**F.** Bài trạm xăng (LeetCode 134), biết chắc có lời giải: **xuất phát từ trạm có `gas[i] - cost[i]` lớn nhất**.

Tự trả lời từng câu trước, rồi mới đối chiếu với đáp án ngay bên dưới.

### Đáp án

- **A. ĐÚNG.** Việc ngắn nhất trước làm giảm tổng thời gian chờ: đổi chỗ hai việc liền kề mà việc dài đứng trước, tổng thời gian chờ giảm đi đúng phần chênh lệch.
- **B. SAI.** Năm việc với thời lượng 3, 3, 2, 2, 2 trên hai máy: quy tắc này cho 7, còn cách chia 3+3 và 2+2+2 cho 6.
- **C. SAI.** Mảng `[5, 6, 5]` với k = 2: lấy 6 trước thì không còn ô nào không kề, trong khi 5 + 5 = 10.
- **D. ĐÚNG.** Nếu hai cặp có bốn người mà ghép chéo nhau, đổi lại thành ghép liền kề không bao giờ làm tổng chênh lệch tăng.
- **E. SAI.** Ba cuộc họp `[0,10]` giá trị 10, `[0,5]` giá trị 6, `[5,10]` giá trị 6: quy tắc này cho 10, còn hai cuộc ngắn cho 12. Bài này phải giải bằng DP.
- **F. SAI.** `gas = [2,0,1]`, `cost = [0,3,0]`: trạm có chênh lệch lớn nhất là trạm 0 nhưng xuất phát từ đó sẽ hết xăng; đáp án đúng là trạm 2.

## 9. Tự kiểm tra cuối ca

- [ ] Hai điều kiện để dùng được DP là gì, và tên của chúng?
- [ ] Một định nghĩa trạng thái tốt khác định nghĩa tồi ở điểm nào?
- [ ] Khi nào dùng trạng thái "xét i phần tử đầu", khi nào dùng "kết thúc đúng tại i"?
- [ ] Độ phức tạp của một bài DP tính bằng công thức nào?
- [ ] Trong ba lô 0/1, vì sao phải duyệt sức chứa ngược? Duyệt xuôi thì thành bài gì?
- [ ] "Giả đa thức" nghĩa là gì, và vì sao nó đáng lo?
- [ ] Viết lại từ trí nhớ: `rob`, `coin_change` bản bottom-up, và `knapsack`.
- [ ] Nói lại bốn câu của mẫu chứng minh đổi chỗ, không nhìn tài liệu.

## 10. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**70. Climbing Stairs**

- Nấc 1: bước cuối cùng để lên bậc n là 1 bậc hay 2 bậc? Hai trường hợp đó có trùng nhau không?
- Nấc 2: chính là hàm `climb` ở mục 4. Cẩn thận trường hợp n = 1 và n = 2.

**198. House Robber**

- Nấc 1: với nhà cuối cùng bạn có đúng hai lựa chọn. Mỗi lựa chọn đưa về bài con nào?
- Nấc 2: hàm `rob` ở mục 4. Nếu dùng mảng thì `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`, chú ý hai ô đầu.

**322. Coin Change**

- Nấc 1: giống hệt ví dụ chạy xuyên suốt mục 1 tới 3.
- Nấc 2: bản bottom-up ở mục 3. Ba chỗ dễ sai: `dp[0] = 0`, dùng vô cực cho trạng thái không đạt được, và trả về -1 chứ không trả về vô cực.

**416. Partition Equal Subset Sum**

- Nấc 1: hai phần bằng nhau nghĩa là mỗi phần bằng bao nhiêu? Vậy thực chất phải tìm gì?
- Nấc 2: hàm `can_partition` ở mục 5. Kiểm tra tổng lẻ trước để thoát sớm, và nhớ duyệt ngược vì mỗi số chỉ dùng một lần.

**Bài thêm, chỉ nấc 1**

- 746: khác bài 70 ở chỗ được xuất phát từ bậc 0 hoặc bậc 1, và đích là vượt qua bậc cuối.
- 53: dùng trạng thái "đoạn con tốt nhất kết thúc đúng tại i"; đáp án là max của mọi trạng thái chứ không phải trạng thái cuối.
- 139: `dp[i]` là "cắt được i kí tự đầu tiên thành các từ hợp lệ hay không"; lựa chọn cuối cùng là từ cuối cùng.
- 300: `dp[i]` là "dãy tăng dài nhất kết thúc tại i"; thử mọi `j < i`.
- 152: phần tử âm làm đảo dấu, nên phải giữ đồng thời cả tích lớn nhất và tích nhỏ nhất kết thúc tại i.
- 1143: `dp[i][j]` trên hai tiền tố; so kí tự cuối của hai chuỗi, bằng nhau thì ăn điểm rồi lùi cả hai, khác nhau thì thử lùi từng bên.
