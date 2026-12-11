# Ca 5 — Heap, Intervals và Greedy

Tài liệu này gồm hai phần: một buổi củng cố cho các ca 2, 3, 4 (mục 0), rồi bài giảng ca 5 về heap, intervals và greedy (mục 1 trở đi). Nên làm xong mục 0 trước khi đọc lí thuyết mới.

## 0. Buổi củng cố trước ca 5

Tới đây bạn đã học bốn ca và gần như chắc chắn còn bài chưa làm hết. Trước khi sang chủ đề mới, dành một hoặc hai buổi khoảng 2 giờ để trả nợ và làm lại. Dưới đây là một cách chia đã dùng được; thay bằng đúng các bài còn nợ của bạn.

### Buổi A: bài của ca 4 và làm lại bài cũ

Làm bài ca 4 trước vì lí thuyết graph vừa học xong, để lâu sẽ quên.

| # | Bài | Mục đích | Thời gian đích |
| --- | --- | --- | --- |
| 1 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Ca 4: DFS trên grid | 30 phút |
| 2 | [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Ca 4: BFS nhiều nguồn | 30 phút |
| 3 | [15. 3Sum](https://leetcode.com/problems/3sum/) | Làm lại, không nhìn code cũ | 15 phút |
| 4 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Làm lại | 15 phút |
| 5 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Làm lại, dùng khuôn mẫu tìm biên | 10 phút |

### Buổi B: phần còn lại của ca 4 và các bài stack, linked list

| # | Bài | Mục đích | Thời gian đích |
| --- | --- | --- | --- |
| 1 | [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Ca 4: topological sort | 30 phút |
| 2 | [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Ca 4: Union-Find | 30 phút |
| 3 | [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Làm lại | 15 phút |
| 4 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Làm lại | 10 phút |
| 5 | [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Bài thêm của ca 2 | 20 phút |
| 6 | [155. Min Stack](https://leetcode.com/problems/min-stack/) | Bài thêm của ca 2 | 20 phút |

Nếu thiếu thời gian, hai bài cuối của buổi B bỏ được; đừng bỏ các bài "làm lại".

### Cách tính một bài "làm lại" là đạt

Viết xong trong thời gian đích, không mở code cũ hay gợi ý, và qua ngay lần Submit đầu tiên. Bài nào chưa đạt thì ghi lại, làm lại lần nữa sau 3 ngày. Bài nào đạt thì coi như xong, chỉ gặp lại ở giai đoạn ôn trộn chủ đề.

Gợi ý cho các bài ca 4 nằm ở mục 9 của tài liệu ca 4. Trước khi bấm Run, vẫn giữ thói quen chạy tay một input nhỏ.

## 1. Heap

Heap (hàng đợi ưu tiên) là cấu trúc trả lời nhanh một câu hỏi duy nhất: phần tử nhỏ nhất hiện tại là gì. Nó cho phép thêm phần tử và lấy phần tử nhỏ nhất ra, mỗi thao tác O(log n), và xem phần tử nhỏ nhất trong O(1).

Dùng heap khi bạn cần lấy phần tử nhỏ nhất (hoặc lớn nhất) **nhiều lần**, xen kẽ với việc thêm phần tử mới. Nếu chỉ cần một lần thì `min()` là đủ; nếu dữ liệu không đổi thì sort một lần là đủ.

| Cách làm | Thêm | Lấy phần tử nhỏ nhất |
| --- | --- | --- |
| List không sắp xếp | O(1) | O(n) |
| List luôn giữ sắp xếp | O(n) | O(1) |
| Heap | O(log n) | O(log n) |

### heapq trong Python

Python không có lớp heap riêng. Module `heapq` cung cấp các hàm thao tác trên một list thường, và list đó được giữ theo thứ tự heap.

```python
import heapq

h = []
heapq.heappush(h, 5)
heapq.heappush(h, 2)
heapq.heappush(h, 8)

h[0]                      # 2: xem phần tử nhỏ nhất, không lấy ra
heapq.heappop(h)          # 2: lấy phần tử nhỏ nhất ra
heapq.heappop(h)          # 5

nums = [5, 2, 8, 1]
heapq.heapify(nums)       # biến một list có sẵn thành heap, O(n)
```

Ba điều cần nhớ:

- **Chỉ `h[0]` là có nghĩa.** List heap không được sắp xếp hoàn toàn; `h[1]` không phải phần tử nhỏ thứ hai. Muốn duyệt theo thứ tự thì phải `heappop` lần lượt.
- **`heapq` chỉ có min-heap.** Muốn lấy phần tử lớn nhất, đẩy vào số đối: `heappush(h, -x)`, và khi lấy ra thì đổi dấu lại: `-heappop(h)`.
- **Đẩy tuple để gắn thêm dữ liệu.** `heappush(h, (dist, node))` sắp theo `dist` trước; nếu `dist` bằng nhau thì so tiếp tới `node`. Phần tử thứ hai vì vậy phải so sánh được với nhau; nếu không, chèn một số thứ tự vào giữa: `(dist, counter, obj)`.

```python
# max-heap bằng cách đổi dấu
h = []
for x in [5, 2, 8]:
    heapq.heappush(h, -x)
largest = -heapq.heappop(h)    # 8
```

## 2. Hai mẫu dùng heap

### Mẫu 1: top-k với heap cỡ k

Để tìm k phần tử lớn nhất trong n phần tử, giữ một **min-heap chỉ chứa k phần tử**. Nghe ngược, nhưng lí do là: đỉnh của min-heap là phần tử nhỏ nhất trong k ứng viên, tức ứng viên yếu nhất, và đó là phần tử cần loại khi có ứng viên tốt hơn.

```python
def k_largest(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)       # loại phần tử nhỏ nhất trong k + 1 ứng viên
    return h                       # k phần tử lớn nhất, chưa theo thứ tự
```

Chạy tay với `nums = [3, 1, 5, 2, 4]`, `k = 2`:

| Đọc x | Heap sau khi thêm | Vượt quá k? | Heap cuối bước |
| --- | --- | --- | --- |
| 3 | {3} | không | {3} |
| 1 | {1, 3} | không | {1, 3} |
| 5 | {1, 3, 5} | có, bỏ 1 | {3, 5} |
| 2 | {2, 3, 5} | có, bỏ 2 | {3, 5} |
| 4 | {3, 4, 5} | có, bỏ 3 | {4, 5} |

Kết thúc, heap giữ hai phần tử lớn nhất, và `h[0]` là phần tử lớn thứ k.

Độ phức tạp là O(n log k) thời gian và O(k) bộ nhớ, tốt hơn sort O(n log n) khi k nhỏ so với n. Quy tắc nhớ: **tìm k lớn nhất thì dùng min-heap, tìm k nhỏ nhất thì dùng max-heap**.

### Mẫu 2: luôn xử lí phần tử nhỏ nhất tiếp theo

Nhiều bài có dạng: lấy phần tử tốt nhất hiện có, xử lí nó, việc xử lí sinh ra phần tử mới, lặp lại. Heap giữ tập các phần tử đang chờ.

Ví dụ nối các thanh gỗ lại với nhau, mỗi lần nối hai thanh tốn chi phí bằng tổng độ dài, tìm tổng chi phí nhỏ nhất. Cách tối ưu là luôn nối hai thanh ngắn nhất:

```python
def min_cost_to_connect(sticks):
    heapq.heapify(sticks)
    total = 0
    while len(sticks) > 1:
        a = heapq.heappop(sticks)
        b = heapq.heappop(sticks)
        total += a + b
        heapq.heappush(sticks, a + b)   # thanh mới quay lại hàng chờ
    return total
```

Với `[2, 4, 3]`: nối 2 và 3 (tốn 5), rồi nối 4 và 5 (tốn 9), tổng 14. Sort một lần ở đầu là không đủ, vì thanh mới sinh ra phải được xếp lại vào đúng vị trí; đó là việc của heap.

Mẫu này cũng là nền của thuật toán Dijkstra ở mục 5, và của việc trộn k list đã sắp xếp.

## 3. Intervals

Bài về intervals cho một danh sách các đoạn `[start, end]`: lịch họp, khoảng thời gian, đoạn trên trục số. Gần như mọi bài đều bắt đầu bằng một bước: **sắp xếp**. Câu hỏi duy nhất là sắp theo đầu hay theo cuối.

### Điều kiện chồng lấn

Hai đoạn `a` và `b` chồng lấn khi đoạn nào cũng bắt đầu trước khi đoạn kia kết thúc:

```python
overlap = a[0] <= b[1] and b[0] <= a[1]
```

Sau khi sắp xếp theo `start`, điều kiện này gọn lại nhiều. Đoạn đứng sau chắc chắn bắt đầu không sớm hơn đoạn đứng trước, nên chỉ còn phải kiểm tra một vế: đoạn sau có bắt đầu trước khi đoạn trước kết thúc không.

```python
overlap = cur[0] <= prev[1]      # với prev đứng trước cur sau khi sắp theo start
```

Dùng `<=` hay `<` tuỳ đề: hai đoạn `[1, 3]` và `[3, 5]` chạm nhau tại 3. Bài gộp đoạn thường coi là chồng lấn; bài xếp lịch họp thường coi là không, vì cuộc họp này kết thúc thì cuộc kia mới bắt đầu. Luôn kiểm tra chi tiết này với ví dụ của đề.

### Sắp theo đầu: gộp, chèn, phát hiện xung đột

Ví dụ kiểm tra một người có dự được tất cả các cuộc họp không:

```python
def can_attend_all(meetings):
    meetings.sort()                          # sắp theo start
    for i in range(1, len(meetings)):
        if meetings[i][0] < meetings[i - 1][1]:
            return False                     # bắt đầu khi cuộc trước chưa xong
    return True
```

Bài gộp các đoạn chồng lấn dùng cùng ý: sắp theo `start`, giữ một danh sách kết quả, với mỗi đoạn mới thì so với **đoạn cuối cùng trong kết quả**. Nếu chồng lấn thì kéo dài đoạn cuối đó, nếu không thì thêm đoạn mới vào. Khi kéo dài, điểm cuối mới là giá trị lớn hơn trong hai điểm cuối, vì đoạn mới có thể nằm gọn bên trong đoạn cũ.

### Sắp theo cuối: chọn được nhiều đoạn không chồng lấn nhất

Khi đề hỏi "giữ lại nhiều đoạn nhất" hoặc "bỏ đi ít đoạn nhất" để không còn chồng lấn, sắp theo `end` và luôn chọn đoạn kết thúc sớm nhất còn hợp lệ.

```python
def max_non_overlapping(intervals):
    intervals.sort(key=lambda x: x[1])       # sắp theo end
    count = 0
    last_end = float("-inf")
    for start, end in intervals:
        if start >= last_end:                # không đụng đoạn đã chọn
            count += 1
            last_end = end
    return count
```

Vì sao chọn đoạn kết thúc sớm nhất: nó để lại nhiều chỗ nhất cho các đoạn phía sau. Đây là một thuật toán greedy, và lập luận này được nói kĩ hơn ở mục 4.

| Mục tiêu | Sắp theo | So sánh với |
| --- | --- | --- |
| Gộp các đoạn chồng lấn | `start` | Đoạn cuối trong kết quả |
| Có xung đột lịch không | `start` | Đoạn ngay trước |
| Chọn nhiều đoạn rời nhau nhất, bỏ ít nhất | `end` | Điểm cuối của đoạn vừa chọn |
| Số phòng họp cần cùng lúc | `start`, kèm min-heap các `end` | Đỉnh heap |

## 4. Greedy

Thuật toán greedy xây lời giải từng bước, ở mỗi bước chọn phương án tốt nhất ngay lúc đó và **không bao giờ quay lại sửa**. Code thường rất ngắn: sắp xếp, rồi một vòng lặp. Phần khó không nằm ở code mà ở chỗ biết được lựa chọn tham lam đó có đúng không.

### Một ví dụ đúng

Có các đứa trẻ, mỗi đứa cần một cái bánh có kích thước ít nhất bằng mức đòi hỏi của nó, và có một số cái bánh. Mỗi đứa nhận tối đa một bánh. Tìm số đứa trẻ được thoả mãn nhiều nhất.

Quy tắc tham lam: xét bánh từ nhỏ tới lớn, đưa mỗi bánh cho đứa trẻ dễ tính nhất còn chưa có bánh, nếu bánh đủ lớn cho nó.

```python
def content_children(greed, cookies):
    greed.sort()
    cookies.sort()
    child = 0
    for size in cookies:
        if child < len(greed) and size >= greed[child]:
            child += 1                 # đứa này được thoả mãn
    return child
```

Vì sao đúng: một cái bánh nhỏ mà không đủ cho đứa dễ tính nhất thì cũng không đủ cho ai khác, nên bỏ nó không mất gì. Còn nếu nó đủ cho đứa dễ tính nhất, đưa cho đứa đó là cách dùng ít lãng phí nhất, và các bánh lớn hơn được để dành cho những đứa khó tính hơn.

### Một ví dụ sai

Đổi tiền với các mệnh giá `[1, 3, 4]`, cần đổi số tiền 6 bằng ít đồng nhất. Quy tắc tham lam "luôn lấy đồng lớn nhất còn vừa" cho ra 4 + 1 + 1, tức 3 đồng. Đáp án đúng là 3 + 3, chỉ 2 đồng.

Lựa chọn tốt nhất trước mắt (lấy đồng 4) đã chặn mất lời giải tốt nhất toàn cục. Bài này phải giải bằng dynamic programming, là nội dung của ca 6.

### Làm sao biết greedy có đúng không

Không có công thức chung, nhưng có ba việc nên làm theo thứ tự:

1. **Phát biểu quy tắc tham lam thành một câu.** Ví dụ: "luôn chọn đoạn kết thúc sớm nhất". Nếu không nói gọn được thì chưa có thuật toán.
2. **Cố tìm phản ví dụ nhỏ.** Thử 3–4 phần tử với các giá trị gần nhau, giá trị trùng nhau, và trường hợp lựa chọn đầu tiên trông hấp dẫn nhưng dẫn vào ngõ cụt. Ví dụ đổi tiền ở trên được tìm ra theo cách này.
3. **Lập luận đổi chỗ.** Giả sử có một lời giải tối ưu không dùng lựa chọn tham lam ở bước đầu. Chỉ ra rằng có thể đổi lựa chọn của nó thành lựa chọn tham lam mà kết quả không tệ đi. Nếu làm được, luôn tồn tại một lời giải tối ưu bắt đầu bằng lựa chọn tham lam.

Áp dụng bước 3 cho bài chọn đoạn ở mục 3: lấy một lời giải tối ưu bất kì, thay đoạn đầu tiên của nó bằng đoạn kết thúc sớm nhất. Đoạn mới kết thúc không muộn hơn đoạn cũ, nên không đụng vào các đoạn còn lại, và số đoạn giữ nguyên.

### Khi phỏng vấn

- Nói ra quy tắc và một câu lí do trước khi code. Người phỏng vấn chấm phần lí do nhiều hơn phần code.
- Nếu không chắc greedy đúng, nói thẳng điều đó, thử một hai phản ví dụ thành tiếng, và nêu phương án dự phòng là DP.
- Dấu hiệu bài có thể là greedy: hỏi giá trị lớn nhất hoặc nhỏ nhất, dữ liệu sắp xếp được theo một tiêu chí tự nhiên, và ràng buộc lớn tới mức O(n²) không qua nổi.

## 5. Dijkstra

Ở ca 4, BFS tìm đường đi ngắn nhất khi mọi cạnh dài bằng nhau. Khi cạnh có trọng số khác nhau, ví dụ thời gian đi giữa hai thành phố, cần thuật toán Dijkstra. Nó là BFS với hàng đợi thường được thay bằng min-heap, và cũng là một thuật toán greedy: luôn chốt đỉnh gần nguồn nhất trong số các đỉnh chưa chốt.

```python
import heapq
from collections import defaultdict

def dijkstra(edges, src):
    # edges chứa các bộ (u, v, w): cạnh có hướng từ u tới v, dài w
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))

    dist = {}                              # đỉnh -> khoảng cách ngắn nhất đã chốt
    heap = [(0, src)]                      # (khoảng cách từ src, đỉnh)
    while heap:
        d, node = heapq.heappop(heap)
        if node in dist:
            continue                       # đã chốt bằng một đường ngắn hơn
        dist[node] = d
        for nei, w in graph[node]:
            if nei not in dist:
                heapq.heappush(heap, (d + w, nei))
    return dist
```

Chạy tay với các cạnh `(A, B, 4)`, `(A, C, 1)`, `(C, B, 2)`, nguồn là A:

| Bước | Lấy ra | Chốt | Heap sau bước này |
| --- | --- | --- | --- |
| Ban đầu |  |  | (0, A) |
| 1 | (0, A) | A = 0 | (1, C), (4, B) |
| 2 | (1, C) | C = 1 | (3, B), (4, B) |
| 3 | (3, B) | B = 3 | (4, B) |
| 4 | (4, B) | bỏ qua, B đã chốt | rỗng |

Đường thẳng từ A tới B dài 4, nhưng đường vòng qua C chỉ dài 3. BFS thường sẽ trả lời sai ở đây vì nó chỉ đếm số cạnh.

Ba điểm cần nhớ:

- **Một đỉnh có thể nằm trong heap nhiều lần** với các khoảng cách khác nhau, như B ở bước 2. Lần đầu nó được lấy ra là lần có khoảng cách nhỏ nhất; các lần sau bị dòng `if node in dist: continue` bỏ qua. Khác với BFS, ở đây đánh dấu lúc **lấy ra**, không phải lúc thêm vào.
- **Chỉ đúng khi trọng số không âm.** Với cạnh âm, một đỉnh đã chốt vẫn có thể được cải thiện sau đó, và lập luận greedy không còn đúng.
- **Độ phức tạp** là O(E log E), vì mỗi cạnh gây tối đa một lần đẩy vào heap.

| Graph | Tìm đường ngắn nhất bằng |
| --- | --- |
| Không trọng số, hoặc mọi cạnh dài bằng nhau | BFS |
| Trọng số không âm | Dijkstra |
| Có trọng số âm | Bellman-Ford, ít khi gặp trong phỏng vấn |

## 6. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Phần tử lớn thứ k, k phần tử lớn nhất, k phần tử hay gặp nhất | Heap cỡ k |
| Lặp lại việc lấy phần tử nhỏ nhất hoặc lớn nhất rồi thêm phần tử mới | Heap |
| Trộn k list đã sắp xếp, trung vị của dòng dữ liệu | Heap (trung vị dùng hai heap) |
| Gộp đoạn, chèn đoạn, lịch có xung đột không | Sắp theo `start` |
| Chọn nhiều đoạn rời nhau nhất, bỏ ít đoạn nhất, số mũi tên ít nhất | Sắp theo `end`, greedy |
| Số phòng họp cần cùng lúc | Sắp theo `start`, min-heap các `end` |
| Có tới được đích không, số bước nhảy ít nhất trên mảng | Greedy theo vị trí xa nhất tới được |
| Đường đi ngắn nhất, cạnh có trọng số không âm | Dijkstra |
| Lớn nhất hoặc nhỏ nhất, greedy có phản ví dụ | Dynamic programming, ca 6 |

## 7. Bài luyện tập

Bốn bài chính. Gợi ý nằm ở mục 9.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Heap cỡ k | O(n log k) |
| 2 | [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Intervals, sắp theo `start` | O(n log n) |
| 3 | [55. Jump Game](https://leetcode.com/problems/jump-game/) | Medium | Greedy | O(n) |
| 4 | [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Medium | Intervals, sắp theo `end`, greedy | O(n log n) |

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Hash map kết hợp heap cỡ k |
| [57. Insert Interval](https://leetcode.com/problems/insert-interval/) | Medium | Intervals |
| [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium | Greedy |
| [134. Gas Station](https://leetcode.com/problems/gas-station/) | Medium | Greedy, cần lập luận |
| [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra |
| [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Hai heap |

Với hai bài greedy (55 và 452), trước khi code hãy viết ra một câu quy tắc tham lam và một câu vì sao nó đúng, như hướng dẫn ở mục 4. Viết hai câu đó ra trước khi code: phần lập luận quan trọng ngang phần code.

## 8. Tự kiểm tra cuối ca

- [ ] Khi nào dùng heap thay vì sort một lần?
- [ ] Vì sao tìm k phần tử lớn nhất lại dùng min-heap?
- [ ] Làm sao có max-heap với `heapq`?
- [ ] Sau khi sắp theo `start`, vì sao chỉ cần so mỗi đoạn với đoạn ngay trước nó?
- [ ] Bài nào sắp theo `start`, bài nào sắp theo `end`?
- [ ] Cho một ví dụ mà greedy cho đáp án sai.
- [ ] Dijkstra khác BFS ở hai điểm nào, và vì sao không dùng được với cạnh âm?
- [ ] Viết lại từ trí nhớ: `k_largest`, `max_non_overlapping` và `dijkstra`.

## 9. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**215. Kth Largest Element in an Array**

- Nấc 1: đây là mẫu 1 ở mục 2. Sau khi duyệt hết, phần tử lớn thứ k nằm ở đâu trong heap?
- Nấc 2: giữ min-heap cỡ k như hàm `k_largest`, cuối cùng trả về `h[0]`.

**56. Merge Intervals**

- Nấc 1: sắp theo `start`. Mỗi đoạn mới chỉ cần so với một đoạn nào?
- Nấc 2: giữ list kết quả. Nếu kết quả khác rỗng và `cur[0] <= res[-1][1]` thì đặt `res[-1][1] = max(res[-1][1], cur[1])`, ngược lại thêm `cur` vào. Đừng quên `max`: thử với `[1, 10]` và `[2, 3]`.

**55. Jump Game**

- Nấc 1: không cần biết đi theo đường nào. Chỉ cần theo dõi một con số khi duyệt từ trái sang phải; con số đó là gì?
- Nấc 2: giữ `farthest` là chỉ số xa nhất tới được. Tại mỗi `i`, nếu `i > farthest` thì không tới được `i`, trả về `False`; ngược lại cập nhật `farthest = max(farthest, i + nums[i])`. Duyệt hết thì trả về `True`.

**452. Minimum Number of Arrows to Burst Balloons**

- Nấc 1: xét quả bóng kết thúc sớm nhất. Bắn mũi tên ở đâu thì chắc chắn nổ nó và nổ thêm được nhiều quả khác nhất?
- Nấc 2: sắp theo `end`. Giữ vị trí mũi tên gần nhất. Với mỗi quả bóng, nếu `start` lớn hơn vị trí đó thì cần mũi tên mới, bắn tại `end` của quả này. Hai quả chạm nhau tại một điểm vẫn nổ chung được, nên so sánh là `>` chứ không phải `>=`.

**Bài thêm, chỉ nấc 1**

- 347: đếm bằng `Counter`, rồi dùng heap cỡ k với các cặp `(tần suất, giá trị)`.
- 57: chia làm ba pha: các đoạn nằm hẳn trước đoạn mới, các đoạn chồng lấn (gộp dần vào đoạn mới), các đoạn nằm hẳn sau.
- 45: coi như BFS theo tầng trên mảng: theo dõi điểm cuối của tầng hiện tại và điểm xa nhất tới được; tới cuối tầng thì tăng số bước.
- 134: nếu tổng xăng không nhỏ hơn tổng chi phí thì chắc chắn có đáp án. Khi bình xăng âm tại trạm i, mọi trạm từ điểm xuất phát tới i đều không thể là đáp án.
- 743: chạy `dijkstra` từ nguồn; đáp án là khoảng cách lớn nhất, hoặc -1 nếu có đỉnh không tới được.
- 295: giữ hai heap: max-heap cho nửa nhỏ, min-heap cho nửa lớn, và giữ kích thước chênh nhau không quá 1.
