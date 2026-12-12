# Ca 7 — DP 2D, Backtracking và buổi mock

Ca cuối của chặng bảy ca. Nó mở rộng DP sang hai chiều, thêm backtracking, và kết thúc bằng một buổi phỏng vấn giả tính giờ ở mục 6.

## 0. Khởi động

Hai bài greedy mới, mỗi bài 15 phút. Viết một câu quy tắc tham lam ra giấy trước khi code:

| Bài | Độ khó | Kĩ thuật |
| --- | --- | --- |
| [134. Gas Station](https://leetcode.com/problems/gas-station/) | Medium | Greedy, chính là câu F ở mục 8 ca 6 |
| [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium | Greedy theo tầm với, tiếp nối bài 55 |

Bài 134 là bản đầy đủ của câu F: trạm có `gas[i] - cost[i]` lớn nhất không phải đáp án, nên quy tắc đúng phải dựa vào tổng dồn trên cả vòng chứ không dựa vào một trạm. Bài 45 là bài 55 nhưng hỏi số bước nhỏ nhất thay vì hỏi có tới đích được hay không: vẫn một vòng for, nhưng phải giữ hai biên của tầm với hiện tại thay vì một.

Danh sách làm lại, mỗi bài 10–15 phút, không nhìn code cũ: [33](https://leetcode.com/problems/search-in-rotated-sorted-array/), [15](https://leetcode.com/problems/3sum/), [994](https://leetcode.com/problems/rotting-oranges/), [35](https://leetcode.com/problems/search-insert-position/), [153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/).

Từ ca này trở đi, danh sách làm lại quan trọng hơn bài mới. Một bài chỉ coi là biết khi bạn viết lại được nó sau vài ngày mà không cần gợi ý.

## 1. DP 2D trên lưới

Trạng thái cần hai chỉ số vì vị trí trên lưới có hai toạ độ. Ngoài ra cách nghĩ không khác gì DP 1D: vẫn là hai câu hỏi ở mục 2 của ca 6.

### Đếm đường đi

Từ góc trên trái tới góc dưới phải, mỗi bước chỉ đi xuống hoặc sang phải, một số ô bị chặn. Có bao nhiêu đường?

Trạng thái: `dp[r][c]` là số đường đi từ góc tới ô `(r, c)`.

Lựa chọn cuối cùng: bước cuối tới `(r, c)` đến từ trên hoặc từ trái, hai nhóm rời nhau nên cộng lại:

```latex
dp[r][c] = dp[r-1][c] + dp[r][c-1]
```

Vì mỗi hàng chỉ cần hàng ngay trên, có thể dùng một mảng một chiều và ghi đè từ trái sang phải:

```python
def unique_paths(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [0] * cols
    dp[0] = 1 if grid[0][0] == 0 else 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                dp[c] = 0                  # ô bị chặn: không đường nào đi qua
            elif c > 0:
                dp[c] += dp[c-1]           # dp[c] cũ là "từ trên", dp[c-1] là "từ trái"
    return dp[-1]
```

Đã chạy thử: lưới 3×3 có vật cản giữa cho 2, lưới 2×2 có một vật cản cho 1, ô xuất phát bị chặn cho 0.

Mẹo đọc dòng `dp[c] += dp[c-1]`: tại thời điểm đó, `dp[c]` vẫn là giá trị của hàng trên (ô phía trên), còn `dp[c-1]` đã được cập nhật cho hàng này (ô bên trái). Đó chính là công thức hai chiều, viết gọn.

### Tổng nhỏ nhất

Đề bài ([LeetCode 64](https://leetcode.com/problems/minimum-path-sum/)): cho một lưới số không âm, đi từ ô trên trái tới ô dưới phải, mỗi bước chỉ được xuống hoặc sang phải, sao cho tổng các số trên đường đi là nhỏ nhất. Với `[[1,3,1],[1,5,1],[4,2,1]]` đáp án là 7, theo đường 1 → 3 → 1 → 1 → 1 (sang phải hai bước rồi xuống hai bước).

Cùng khuôn, đổi `+` thành `min` và cộng thêm giá trị ô hiện tại:

```python
def min_path_sum(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [float("inf")] * cols
    dp[0] = 0
    for r in range(rows):
        dp[0] += grid[r][0]                       # cột đầu chỉ đi được từ trên xuống
        for c in range(1, cols):
            dp[c] = min(dp[c], dp[c-1]) + grid[r][c]
    return dp[-1]
```

Đã chạy thử: `[[1,3,1],[1,5,1],[4,2,1]]` cho 7, `[[1,2,3],[4,5,6]]` cho 12.

### Ba chỗ hay sai

- **Hàng đầu và cột đầu.** Chúng không có đủ hai hướng đi tới, nên phải xử lí riêng hoặc viết điều kiện như trên.
- **Thứ tự duyệt.** `dp[r][c]` cần `dp[r-1][c]` và `dp[r][c-1]`, nên duyệt hàng từ trên xuống và cột từ trái sang.
- **Giá trị khởi tạo.** Bài đếm dùng 0 và ô xuất phát bằng 1; bài tối thiểu dùng vô cực. Nhầm hai cái này là lỗi âm thầm.

Độ phức tạp cả hai bài: O(rows × cols) thời gian, O(cols) bộ nhớ sau khi nén một chiều. Khi phỏng vấn, viết bảng hai chiều trước cho dễ kiểm tra rồi nêu phần nén như một cải tiến.

## 2. DP 2D trên hai chuỗi

Khi đề có **hai** dãy hoặc hai chuỗi, trạng thái thường là một cặp tiền tố: `dp[i][j]` tính trên `i` kí tự đầu của chuỗi thứ nhất và `j` kí tự đầu của chuỗi thứ hai. Nhận ra được khuôn này là giải được cả một họ bài.

### Dãy con chung dài nhất (LCS)

Đề bài ([LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence/)): cho hai chuỗi, tìm độ dài dãy con chung dài nhất của chúng. Dãy con là chuỗi thu được bằng cách xoá bớt một số kí tự mà không đổi thứ tự các kí tự còn lại, nên không cần liên tiếp. Với `"abcde"` và `"ace"`, dãy con chung dài nhất là `"ace"`, độ dài 3.

Lựa chọn cuối cùng: nhìn hai kí tự cuối `a[i-1]` và `b[j-1]`.

- Giống nhau: ghép chúng vào dãy chung, rồi lùi **cả hai**.
- Khác nhau: ít nhất một trong hai kí tự không được dùng, nên thử lùi từng bên và lấy cái tốt hơn.

```python
def lcs(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[n][m]
```

Đã chạy thử: `"abcde"` và `"ace"` cho 3, hai chuỗi giống hệt cho 3, hai chuỗi không chung kí tự nào cho 0.

### Khoảng cách biên tập (edit distance)

Đề bài ([LeetCode 72](https://leetcode.com/problems/edit-distance/)): cho hai chuỗi, hỏi cần ít nhất bao nhiêu thao tác để biến chuỗi thứ nhất thành chuỗi thứ hai, mỗi thao tác là chèn, xoá hoặc thay một kí tự. Từ `"horse"` sang `"ros"` cần 3 thao tác: thay `h` thành `r` được `rorse`, xoá `r` ở giữa được `rose`, xoá `e` được `ros`.

Cùng khuôn, nhưng lựa chọn cuối cùng có ba thao tác thay vì hai, và đây là chỗ đáng thuộc:

| Thao tác | Tiêu thụ của chuỗi 1 | Tiêu thụ của chuỗi 2 | Công thức | Ý nghĩa |
| --- | --- | --- | --- | --- |
| Xoá kí tự của chuỗi 1 | 1 kí tự | không | `dp[i-1][j] + 1` | Bỏ `a[i-1]` |
| Chèn kí tự vào chuỗi 1 | không | 1 kí tự | `dp[i][j-1] + 1` | Thêm `b[j-1]` |
| Thay kí tự | 1 kí tự | 1 kí tự | `dp[i-1][j-1] + 1` | Đổi `a[i-1]` thành `b[j-1]` |

Quy luật của cả ba dòng: thao tác tiêu thụ kí tự của bên nào thì chỉ số bên đó giảm. Chèn không lấy kí tự nào từ chuỗi 1 nên `i` giữ nguyên, đó là lí do nó ra `dp[i][j-1]` chứ không phải `dp[i-1][j-1]`.

Nếu hai kí tự cuối đã giống nhau thì không tốn thao tác nào: `dp[i][j] = dp[i-1][j-1]`.

```python
def edit(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = i              # xoá hết i kí tự
    for j in range(m + 1):
        dp[0][j] = j              # chèn đủ j kí tự
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[n][m]
```

Đã chạy thử: `"horse"` sang `"ros"` cho 3, `"intention"` sang `"execution"` cho 5, chuỗi rỗng sang `"abc"` cho 3.

### Ba điểm chung của cả họ bài này

- **Bảng có kích thước (n+1) × (m+1)**, không phải n × m. Hàng 0 và cột 0 ứng với chuỗi rỗng, và chúng là trường hợp cơ sở.
- **Lệch một chỉ số.** `dp[i][j]` nói về `i` kí tự đầu, nên kí tự thứ `i` là `a[i-1]`. Đây là lỗi phổ biến nhất của dạng này.
- **Độ phức tạp O(n × m)** thời gian và bộ nhớ. Nén được xuống O(min(n, m)) bộ nhớ vì mỗi hàng chỉ cần hàng trước, nhưng chỉ nêu khi được hỏi: nén xong thì không truy vết lại được lời giải cụ thể.

## 3. Backtracking

Backtracking là duyệt có hệ thống toàn bộ không gian lời giải: xây dần một lời giải, đi sâu hết một nhánh, rồi **hoàn tác bước vừa làm** để thử nhánh khác.

Dùng nó khi đề yêu cầu **liệt kê** chứ không phải đếm hay tối ưu hoá: "liệt kê mọi tập con", "liệt kê mọi hoán vị", "tìm tất cả các cách". Kết quả nhiều theo cấp số nhân nên ràng buộc luôn nhỏ, thường n ≤ 20.

### Khuôn mẫu và ba câu hỏi

```python
def backtrack(trạng thái):
    if đủ điều kiện là một lời giải:
        res.append(path[:])          # chép, không append thẳng path
        return
    for mỗi lựa chọn hợp lệ:
        path.append(lựa chọn)        # chọn
        backtrack(trạng thái mới)    # đi sâu
        path.pop()                   # hoàn tác
```

Ba câu hỏi phải trả lời trước khi viết:

1. **Khi nào một `path` là lời giải hoàn chỉnh?**
2. **Tại mỗi bước, những lựa chọn nào hợp lệ?**
3. **Hoàn tác cần phục hồi những gì?** Mọi thứ bạn đã sửa trước khi đệ quy đều phải phục hồi.

### Tập con

Đề bài ([LeetCode 78](https://leetcode.com/problems/subsets/)): cho một mảng số nguyên khác nhau đôi một, liệt kê mọi tập con của nó, kể cả tập rỗng và chính nó. Mảng n phần tử có 2ⁿ tập con, nên `[1,2,3]` cho 8 kết quả. Thứ tự liệt kê không quan trọng.

```python
def subsets(nums):
    res, path = [], []
    def bt(start):
        res.append(path[:])              # mọi path đều là một tập con hợp lệ
        for i in range(start, len(nums)):
            path.append(nums[i])
            bt(i + 1)                    # i + 1: không dùng lại phần tử đã chọn
            path.pop()
    bt(0)
    return res
```

Với `[1,2,3]` cho ra 8 tập con, bắt đầu từ tập rỗng.

Tham số `start` là thứ ngăn sinh ra tập trùng: nó buộc các phần tử được chọn theo thứ tự chỉ số tăng dần, nên `[1,2]` xuất hiện một lần chứ không kèm `[2,1]`.

### Hoán vị

Đề bài ([LeetCode 46](https://leetcode.com/problems/permutations/)): cho một mảng số nguyên khác nhau đôi một, liệt kê mọi cách sắp xếp lại toàn bộ các phần tử. Mảng n phần tử có n! hoán vị, nên `[1,2,3]` cho 6 kết quả.

Khác tập con ở chỗ thứ tự có nghĩa, nên không dùng `start` mà dùng một mảng cờ `used`, trong đó `used[i]` cho biết chỉ số `i` có đang nằm trong `path` hay không. `start` là một con trỏ, đóng vĩnh viễn mọi chỉ số nhỏ hơn nó; còn cờ thì bật tắt được, nên sau khi hoàn tác bạn quay lại dùng được chỉ số cũ — đúng là thứ hoán vị cần, vì `[2,1,3]` phải dùng lại chỉ số 0 sau khi đã chọn chỉ số 1.

```python
def permute(nums):
    res, path, used = [], [], [False] * len(nums)
    def bt():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True; path.append(nums[i])
            bt()
            path.pop(); used[i] = False       # hoàn tác CẢ HAI thứ
    bt()
    return res
```

Với `[1,2,3]` cho ra 6 hoán vị. Chú ý dòng hoàn tác phục hồi cả `path` lẫn `used`; quên một trong hai là lỗi kinh điển.

### Cắt nhánh

Cắt nhánh là bỏ sớm những nhánh chắc chắn không dẫn tới lời giải. Nó không đổi độ phức tạp trên giấy nhưng thường quyết định việc có Time Limit hay không.

Ví dụ dưới đây là [LeetCode 39](https://leetcode.com/problems/combination-sum/): cho một mảng số nguyên dương khác nhau đôi một và một số `target`, liệt kê mọi tổ hợp các số trong mảng có tổng đúng bằng `target`. Mỗi số được dùng bao nhiêu lần cũng được, nhưng hai tổ hợp chỉ khác nhau về thứ tự thì tính là một.

```python
def combination_sum(candidates, target):
    candidates.sort()                        # sắp xếp để cắt nhánh được
    res, path = [], []
    def bt(start, remain):
        if remain == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remain:
                break                        # các số sau còn lớn hơn, khỏi thử
            path.append(candidates[i])
            bt(i, remain - candidates[i])    # i chứ không i+1: được dùng lại
            path.pop()
    bt(0, target)
    return res
```

Đã chạy thử: `[2,3,6,7]` với target 7 cho `[[2,2,3],[7]]`; `[2,3,5]` với 8 cho ba bộ.

`break` chỉ đúng vì mảng đã sắp xếp. Đó là lí do dòng `sort()` có mặt, dù đề không đòi thứ tự.

### Lỗi hay gặp nhất

`res.append(path)` thay vì `res.append(path[:])`. Bản đầu lưu **tham chiếu** tới cùng một list, nên sau khi backtracking chạy xong, mọi phần tử trong `res` đều trỏ tới một list rỗng. Đây là cùng một bẫy với chuyện `a = b` ở ca 3.

## 4. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Lưới, đi từ góc này tới góc kia, đếm hoặc tối ưu | DP 2D trên lưới |
| Hai chuỗi, tìm phần chung | DP 2D trên cặp tiền tố |
| Biến chuỗi này thành chuỗi kia, ít thao tác nhất | Edit distance |
| So khớp có kí tự đại diện, kiểm tra chuỗi con | DP 2D trên cặp tiền tố |
| Liệt kê tất cả tập con, hoán vị, tổ hợp | Backtracking |
| Tìm mọi cách, in ra mọi đường đi | Backtracking |
| Xếp hậu, Sudoku, tô màu | Backtracking có cắt nhánh |
| Tìm từ trong lưới kí tự | Backtracking trên grid, nhớ hoàn tác |

### Phân biệt backtracking với DP

Hai kĩ thuật này hay bị lẫn vì cả hai đều "thử mọi khả năng". Phân biệt bằng câu hỏi của đề:

| Đề hỏi | Dùng | Ràng buộc thường thấy |
| --- | --- | --- |
| Liệt kê ra từng lời giải | Backtracking | n ≤ 20 |
| Đếm xem có bao nhiêu | DP | n tới hàng nghìn |
| Giá trị tốt nhất là bao nhiêu | DP hoặc greedy | n tới hàng nghìn |
| Có tồn tại không | DP bảng `bool`, hoặc backtracking nếu n rất nhỏ | tuỳ |

Lí do sâu hơn: DP ghi nhớ **giá trị** của bài con nên không tính lại, còn backtracking phải liệt kê từng lời giải nên không gộp được. Khi số lượng lời giải tự nó là cấp số nhân, không kĩ thuật nào cứu được, và đó là lí do đề phải cho n nhỏ.

Một mẹo đọc ràng buộc, nối lại bảng ở ca 1: thấy n ≤ 20 thì gần như chắc chắn đề chờ một lời giải mũ 2^n, tức backtracking hoặc bitmask.

## 5. Bài luyện tập

Bốn bài chính, hai DP 2D và hai backtracking. Gợi ý nằm ở mục 8.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [62. Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium | DP 2D trên lưới | O(rows × cols) |
| 2 | [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | DP 2D trên cặp tiền tố | O(n × m) |
| 3 | [78. Subsets](https://leetcode.com/problems/subsets/) | Medium | Backtracking cơ bản | O(n × 2ⁿ) |
| 4 | [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | Medium | Backtracking có cắt nhánh | — |

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | Medium | DP 2D trên lưới |
| [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) | Medium | Lưới có vật cản |
| [72. Edit Distance](https://leetcode.com/problems/edit-distance/) | Medium | Ba thao tác |
| [46. Permutations](https://leetcode.com/problems/permutations/) | Medium | Backtracking với mảng đánh dấu |
| [79. Word Search](https://leetcode.com/problems/word-search/) | Medium | Backtracking trên grid |
| [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | Medium | Backtracking kết hợp kiểm tra đối xứng |

Với hai bài DP, vẫn giữ thói quen viết trước hai dòng định nghĩa và công thức. Với hai bài backtracking, viết trước ba câu trả lời ở mục 3.

## 6. Buổi mock

Làm ở cuối ca 7, khi đã đi qua đủ bảy chủ đề. Mục tiêu không phải giải đúng mà là **tập nói trong lúc nghĩ**, vì đó là thứ khác hẳn so với tự làm bài một mình.

### Kịch bản 45 phút

| Thời gian | Việc làm |
| --- | --- |
| 0–5 phút | Đọc đề, **nói lại đề bằng lời của bạn**, hỏi về ràng buộc và trường hợp biên |
| 5–15 phút | Nêu brute force kèm độ phức tạp, rồi nêu hướng tối ưu và lí do |
| 15–35 phút | Viết code, vừa viết vừa nói đang làm gì |
| 35–40 phút | Chạy tay một ví dụ nhỏ, tự tìm lỗi |
| 40–45 phút | Nói độ phức tạp cuối cùng và nêu một hướng cải tiến |

### Cách tự chạy

1. Chọn một bài medium bạn **chưa từng làm**. Lấy ngẫu nhiên trong Top Interview 150 là được.
2. Đặt hẹn giờ 45 phút, bật ghi âm điện thoại.
3. **Nói thành tiếng từ đầu tới cuối**, bằng tiếng Anh. Không được im lặng nghĩ rồi mới nói kết luận.
4. Không chạy code, không tìm kiếm, không xem gợi ý. Viết vào trình soạn thảo thường hoặc trên giấy.
5. Hết giờ mới chạy thử và nộp.

### Tự chấm

Nghe lại bản ghi âm và chấm năm mục, mỗi mục đạt hay chưa đạt:

- [ ] Có hỏi về ràng buộc trước khi giải không?
- [ ] Có nêu brute force kèm độ phức tạp trước khi tối ưu không?
- [ ] Có im lặng quá 30 giây lần nào không?
- [ ] Có tự chạy tay một ví dụ trước khi nói "xong" không?
- [ ] Độ phức tạp nói ra có đúng không?

Mục thứ ba thường là mục hỏng ở lần mock đầu tiên. Cách chữa: khi bí, nói ra chính cái bí đó. Ví dụ "tôi đang nghĩ greedy nhưng chưa chắc nó đúng, để tôi thử tìm phản ví dụ". Câu đó vừa giữ mạch nói, vừa cho người phỏng vấn cơ hội gợi ý.

### Tiếng Anh

Bạn sẽ phỏng vấn bằng tiếng Anh, nên mock cũng phải bằng tiếng Anh. Vài cụm dùng đi dùng lại, nên thuộc để không phải nghĩ cách diễn đạt trong lúc đang nghĩ thuật toán:

- "Let me make sure I understand the problem correctly."
- "What are the constraints on n?" / "Can the input be empty?"
- "The brute force would be O(n²) because ... Let me think about how to do better."
- "I'll use a hash map to remember what I've seen so far."
- "Let me trace through the first example."
- "This runs in O(n log n) time and O(n) extra space."

Giữ lại bản tự chấm của từng buổi để so với buổi sau. Nếu có bạn cùng ôn, đổi vai cho nhau: một người ra đề và hỏi dồn về độ phức tạp cùng trường hợp biên, người kia giải và nói thành tiếng.

## 7. Tự kiểm tra và chặng tiếp theo

### Tự kiểm tra cuối ca

- [ ] Trong DP trên lưới, vì sao hàng đầu và cột đầu phải xử lí riêng?
- [ ] Trong DP trên hai chuỗi, vì sao bảng có kích thước (n+1) × (m+1)?
- [ ] Ba thao tác của edit distance ứng với ba ô nào của bảng?
- [ ] Ba câu hỏi phải trả lời trước khi viết một hàm backtracking?
- [ ] Vì sao phải viết `res.append(path[:])` chứ không phải `res.append(path)`?
- [ ] Trong `combination_sum`, vì sao gọi `bt(i)` chứ không phải `bt(i + 1)`?
- [ ] Thấy ràng buộc n ≤ 20 thì nghĩ tới điều gì?
- [ ] Viết lại từ trí nhớ: `lcs`, `subsets`, và `permute`.

### Sau bảy ca

Bảy ca này đã phủ gần hết các dạng hay gặp ở vòng phỏng vấn intern. Nhưng như đã nói từ buổi đầu, biết dạng khác với thuần thục. Giai đoạn tiếp theo khác giai đoạn vừa rồi ở ba điểm:

| Việc | Cách làm | Tần suất |
| --- | --- | --- |
| Trộn chủ đề | Lấy bài ngẫu nhiên, không biết trước nó thuộc dạng nào | 3–4 bài mỗi buổi |
| Làm lại bài cũ | Các bài đã phải xem lời giải, cách nhau 3–7 ngày | 1–2 bài mỗi buổi |
| Mock tính giờ | Theo kịch bản ở mục 6 | 1–2 buổi mỗi tuần |

Việc nhận dạng bài mới là kĩ năng khó nhất và chỉ luyện được bằng cách trộn chủ đề. Khi làm theo từng ca như bảy buổi vừa rồi, bạn đã biết trước câu trả lời là heap hay DP, nên phần khó nhất bị bỏ qua.

Các bảng "nhận dạng dạng bài" rải rác ở bảy tài liệu đã được gom thành một trang duy nhất để ôn nhanh trước buổi phỏng vấn: [bảng nhận dạng](cheatsheet.md). Hai trang còn lại đáng đọc ở giai đoạn này là [sổ tay 45 phút phỏng vấn](interview-playbook.md) và [tài liệu tham khảo](references.md).

## 8. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**62. Unique Paths**

- Nấc 1: bước cuối cùng tới ô góc dưới phải đến từ đâu? Hai khả năng đó có trùng nhau không?
- Nấc 2: `dp[r][c] = dp[r-1][c] + dp[r][c-1]`, hàng đầu và cột đầu đều bằng 1 vì chỉ có một đường đi thẳng. Bài này còn có lời giải bằng tổ hợp, nêu ra là điểm cộng nhưng không bắt buộc.

**1143. Longest Common Subsequence**

- Nấc 1: so hai kí tự cuối của hai chuỗi. Giống nhau thì làm gì, khác nhau thì làm gì?
- Nấc 2: hàm `lcs` ở mục 2. Nhớ bảng (n+1) × (m+1) và chỉ số lệch một.

**78. Subsets**

- Nấc 1: mỗi phần tử có đúng hai khả năng. Làm sao duyệt hết mà không sinh tập trùng?
- Nấc 2: hàm `subsets` ở mục 3. Mọi `path` đều hợp lệ nên ghi nhận ngay đầu hàm, không cần điều kiện dừng riêng.

**39. Combination Sum**

- Nấc 1: một số được dùng nhiều lần, nhưng `[2,3]` và `[3,2]` tính là một. Hai yêu cầu đó ảnh hưởng tới tham số truyền cho lời gọi đệ quy thế nào?
- Nấc 2: hàm `combination_sum` ở mục 3. `bt(i, ...)` cho phép dùng lại chính số đó, còn việc bắt đầu từ `start` ngăn bộ trùng.

**Bài thêm, chỉ nấc 1**

- 64: cùng khuôn bài 62, đổi phép cộng thành `min` và cộng giá trị ô hiện tại.
- 63: ô có vật cản thì số đường đi qua nó bằng 0; cẩn thận khi chính ô xuất phát bị chặn.
- 72: ba thao tác ở bảng mục 2; trường hợp cơ sở là biến một chuỗi thành chuỗi rỗng.
- 46: hàm `permute` ở mục 3; nhớ hoàn tác cả `path` lẫn `used`.
- 79: backtracking trên grid; đánh dấu ô đang đi qua rồi **phục hồi** sau khi quay lại, khác hẳn `visited` của DFS ở ca 4.
- 131: tại mỗi bước thử mọi điểm cắt; chỉ đi sâu khi đoạn vừa cắt là chuỗi đối xứng, đó chính là phần cắt nhánh.
