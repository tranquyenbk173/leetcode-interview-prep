# Ca 4 — Graph (DFS, BFS, Topological Sort, Union-Find)

Ca này dạy bốn công cụ trên graph: DFS, BFS, topological sort và union-find. Graph là tree được nới lỏng: một node có thể có nhiều hàng xóm, có thể có chu trình, và có thể không liên thông. Hôm nay đọc lí thuyết, phần luyện tập ở mục 7 để dành cho buổi sau.

## 1. Graph cơ bản

Graph gồm các đỉnh (node) và các cạnh nối chúng. Cạnh có thể vô hướng (đi được hai chiều) hoặc có hướng (một chiều).

### Cách biểu diễn

Đề bài thường cho danh sách cạnh, và việc đầu tiên bạn làm gần như luôn là đổi nó sang danh sách kề: với mỗi đỉnh, lưu các hàng xóm của nó.

```python
from collections import defaultdict

# n đỉnh đánh số 0..n-1, edges = [[0, 1], [0, 2], [3, 4]]
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)        # bỏ dòng này nếu cạnh có hướng u -> v
```

Với ví dụ trên, `graph` là `{0: [1, 2], 1: [0], 2: [0], 3: [4], 4: [3]}`. Graph này có hai thành phần liên thông: `{0, 1, 2}` và `{3, 4}`.

### Grid là graph ngầm

Rất nhiều bài cho một lưới hai chiều. Mỗi ô là một đỉnh, và hai ô kề nhau theo bốn hướng là có cạnh. Không cần dựng danh sách kề, chỉ cần một vòng lặp sinh hàng xóm:

```python
rows, cols = len(grid), len(grid[0])
for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols:
        ...                   # (nr, nc) là một hàng xóm hợp lệ
```

### Tập visited

Đây là khác biệt lớn nhất so với tree. Tree không có chu trình nên đệ quy tự dừng. Graph có chu trình, nên nếu không ghi nhớ đỉnh đã thăm, bạn sẽ đi vòng mãi. Mọi thuật toán duyệt graph đều cần một tập `visited`, và quy tắc là **đánh dấu ngay khi đưa đỉnh vào hàng chờ, không đợi tới lúc lấy ra**. Đánh dấu muộn làm một đỉnh bị thêm vào nhiều lần.

Độ phức tạp của DFS và BFS là O(V + E), với V là số đỉnh và E là số cạnh. Trên grid là O(rows × cols).

## 2. DFS trên graph

DFS trên graph giống DFS trên tree, thêm tập `visited`. Dùng nó để trả lời các câu hỏi về tính liên thông: từ A có tới được B không, có bao nhiêu nhóm tách rời, một vùng rộng bao nhiêu.

```python
def dfs(node, graph, visited):
    visited.add(node)
    for nei in graph[node]:
        if nei not in visited:
            dfs(nei, graph, visited)
```

Sau khi gọi `dfs(s, ...)`, `visited` chứa đúng những đỉnh tới được từ `s`.

### Đếm thành phần liên thông

Thử bắt đầu DFS từ từng đỉnh. Mỗi lần gặp một đỉnh chưa thăm là phát hiện một thành phần mới, và DFS từ đó sẽ đánh dấu hết cả thành phần.

```python
def count_components(n, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node):
        visited.add(node)
        for nei in graph[node]:
            if nei not in visited:
                dfs(nei)

    count = 0
    for node in range(n):
        if node not in visited:
            count += 1
            dfs(node)
    return count
```

Vòng `for node in range(n)` ở ngoài là phần hay bị quên: một lần DFS chỉ phủ một thành phần, nên graph không liên thông cần vòng lặp này để không bỏ sót.

### DFS trên grid

Ví dụ tính diện tích vùng đất (các ô có giá trị 1 kề nhau) chứa ô `(r, c)`:

```python
def region_size(grid, r, c, visited):
    rows, cols = len(grid), len(grid[0])
    if not (0 <= r < rows and 0 <= c < cols):
        return 0                       # ra ngoài lưới
    if grid[r][c] != 1 or (r, c) in visited:
        return 0                       # không phải đất, hoặc đã thăm
    visited.add((r, c))
    size = 1
    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
        size += region_size(grid, r + dr, c + dc, visited)
    return size
```

Cách viết này kiểm tra điều kiện ở đầu hàm thay vì trước mỗi lời gọi, nên code ngắn hơn. Thứ tự kiểm tra quan trọng: phải chắc `(r, c)` nằm trong lưới trước khi đọc `grid[r][c]`.

Hai lưu ý thực tế:

- Nhiều lời giải đánh dấu đã thăm bằng cách sửa thẳng vào lưới, ví dụ đổi 1 thành 0. Cách này tiết kiệm bộ nhớ nhưng làm hỏng dữ liệu đầu vào; khi phỏng vấn nên hỏi trước có được sửa đầu vào không.
- Đệ quy trên lưới lớn có thể đi rất sâu. Nếu gặp `RecursionError`, chuyển sang BFS ở mục 3, hoặc DFS dùng stack tường minh: thay `deque` bằng list và `popleft()` bằng `pop()`.

## 3. BFS trên graph

BFS thăm các đỉnh theo thứ tự khoảng cách tăng dần từ điểm xuất phát: trước hết các đỉnh cách 1 bước, rồi 2 bước, và cứ thế. Vì vậy **lần đầu BFS chạm tới một đỉnh cũng là đường đi ngắn nhất tới đỉnh đó**, tính theo số cạnh. Đây là lí do duy nhất nhưng rất quan trọng để chọn BFS thay vì DFS.

Điều này chỉ đúng khi mọi cạnh có cùng độ dài. Cạnh có trọng số khác nhau thì cần thuật toán Dijkstra, sẽ học ở ca về heap.

```python
from collections import deque

def shortest_path(graph, start, target):
    visited = {start}
    queue = deque([(start, 0)])            # (đỉnh, khoảng cách từ start)
    while queue:
        node, dist = queue.popleft()
        if node == target:
            return dist
        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)           # đánh dấu ngay khi thêm vào hàng đợi
                queue.append((nei, dist + 1))
    return -1                              # không tới được
```

So với BFS trên tree ở ca 3, chỉ thêm tập `visited`. Có hai cách theo dõi khoảng cách: lưu kèm trong hàng đợi như trên, hoặc xử lí theo từng tầng bằng `for _ in range(len(queue))` như ca 3 rồi tăng biến đếm sau mỗi tầng.

### BFS nhiều nguồn

Khi có nhiều điểm xuất phát cùng lúc, ví dụ lửa lan từ nhiều ô hay khoảng cách tới cổng gần nhất, đưa **tất cả** các nguồn vào hàng đợi ngay từ đầu với khoảng cách 0, rồi chạy BFS bình thường. Kết quả là khoảng cách từ mỗi ô tới nguồn gần nó nhất.

```python
queue = deque()
visited = set()
for r in range(rows):
    for c in range(cols):
        if is_source(grid[r][c]):
            queue.append((r, c, 0))
            visited.add((r, c))
# sau đó là vòng while của BFS như trên
```

Chạy BFS riêng từ từng nguồn cho kết quả đúng nhưng tốn gấp số nguồn lần. Một lần BFS nhiều nguồn vẫn là O(rows × cols).

### Chọn DFS hay BFS

| Câu hỏi của đề | Chọn |
| --- | --- |
| Có tới được không, đếm số vùng, diện tích vùng | DFS hoặc BFS đều được; DFS đệ quy ngắn hơn |
| Số bước ít nhất, đường đi ngắn nhất, thời gian lan truyền | BFS |
| Lan đồng thời từ nhiều điểm | BFS nhiều nguồn |
| Liệt kê mọi đường đi, phát hiện chu trình trên graph có hướng | DFS |

## 4. Topological sort

Topological sort xếp các đỉnh của một graph có hướng thành một hàng, sao cho mọi cạnh đều đi từ trái sang phải. Nó trả lời câu hỏi "làm các việc theo thứ tự nào khi có việc phải xong trước việc khác": môn tiên quyết, thứ tự build, phụ thuộc giữa các gói.

Thứ tự như vậy chỉ tồn tại khi graph **không có chu trình**. Nếu A cần B, B cần C và C cần A thì không việc nào bắt đầu được. Vì vậy cùng một thuật toán vừa tìm thứ tự, vừa phát hiện chu trình.

### Thuật toán Kahn

Ý tưởng giống cách bạn tự xếp lịch học: môn nào không còn môn tiên quyết thì học được ngay; học xong thì các môn phụ thuộc vào nó bớt đi một điều kiện.

Khái niệm cần biết là **bậc vào** (in-degree) của một đỉnh: số cạnh đi vào nó, tức số điều kiện còn chờ.

```python
from collections import defaultdict, deque

def topo_order(n, edges):
    # edges chứa các cặp (a, b) nghĩa là a phải đứng trước b
    graph = defaultdict(list)
    indegree = [0] * n
    for a, b in edges:
        graph[a].append(b)
        indegree[b] += 1

    queue = deque(i for i in range(n) if indegree[i] == 0)
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for nei in graph[node]:
            indegree[nei] -= 1             # node đã xong, nei bớt một điều kiện
            if indegree[nei] == 0:
                queue.append(nei)

    return order if len(order) == n else []    # thiếu đỉnh nghĩa là có chu trình
```

Chạy tay với 4 đỉnh và các cạnh `(0,1)`, `(0,2)`, `(1,3)`, `(2,3)`:

| Bước | Lấy ra | `order` | Bậc vào của 0, 1, 2, 3 | Hàng đợi sau bước này |
| --- | --- | --- | --- | --- |
| Ban đầu |  | \[\] | 0, 1, 1, 2 | \[0\] |
| 1 | 0 | \[0\] | 0, 0, 0, 2 | \[1, 2\] |
| 2 | 1 | \[0, 1\] | 0, 0, 0, 1 | \[2\] |
| 3 | 2 | \[0, 1, 2\] | 0, 0, 0, 0 | \[3\] |
| 4 | 3 | \[0, 1, 2, 3\] | 0, 0, 0, 0 | \[\] |

Vì sao `len(order) < n` nghĩa là có chu trình: các đỉnh nằm trên chu trình luôn chờ lẫn nhau, bậc vào của chúng không bao giờ về 0, nên chúng không bao giờ vào hàng đợi.

Ba điểm hay sai:

- **Hướng của cạnh.** Đọc kĩ đề xem cặp `[a, b]` nghĩa là a trước b hay b trước a. Bài Course Schedule cho `[a, b]` với nghĩa "muốn học a phải học b trước", tức cạnh đi từ b tới a.
- **Không cần tập `visited`.** Mỗi đỉnh vào hàng đợi đúng một lần, vào lúc bậc vào của nó chạm 0.
- **Thứ tự không duy nhất.** Ở ví dụ trên, `[0, 2, 1, 3]` cũng hợp lệ.

Độ phức tạp là O(V + E).

## 5. Union-Find

Union-Find (còn gọi là Disjoint Set Union) quản lí các nhóm rời nhau và làm nhanh hai việc: gộp hai nhóm, và hỏi hai phần tử có cùng nhóm không. Dùng nó khi các cạnh được thêm dần và bạn chỉ quan tâm ai đang nối với ai, không quan tâm đường đi cụ thể.

### Ý tưởng

Mỗi nhóm là một cây, và gốc của cây là đại diện của nhóm. Mỗi phần tử lưu `parent` của nó; gốc là phần tử có `parent` bằng chính nó.

- `find(x)`: đi ngược theo `parent` tới gốc. Hai phần tử cùng nhóm khi và chỉ khi có cùng gốc.
- `union(x, y)`: tìm gốc của hai bên, rồi cho gốc này trỏ vào gốc kia.

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))       # ban đầu mỗi phần tử là một nhóm riêng
        self.size = [1] * n
        self.count = n                     # số nhóm hiện tại

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # nén đường đi
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                   # đã cùng nhóm, cạnh này tạo chu trình
        if self.size[rx] < self.size[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx               # gắn cây nhỏ vào cây lớn
        self.size[rx] += self.size[ry]
        self.count -= 1
        return True
```

Chạy tay với 5 phần tử và lần lượt `union(0, 1)`, `union(3, 4)`, `union(1, 4)`:

| Thao tác | `parent` | Số nhóm |
| --- | --- | --- |
| Ban đầu | \[0, 1, 2, 3, 4\] | 5 |
| `union(0, 1)` | \[0, 0, 2, 3, 4\] | 4 |
| `union(3, 4)` | \[0, 0, 2, 3, 3\] | 3 |
| `union(1, 4)` | \[0, 0, 2, 0, 3\] | 2 |

Ở thao tác cuối, gốc của 1 là 0 và gốc của 4 là 3, nên gốc 3 được gắn vào gốc 0. Phần tử 4 vẫn trỏ vào 3, nhưng `find(4)` đi 4 → 3 → 0 và trả về 0. Kết quả là hai nhóm: `{0, 1, 3, 4}` và `{2}`.

### Hai tối ưu trong khuôn mẫu

- **Nén đường đi:** trong lúc `find` đi lên, cho mỗi phần tử trỏ lên ông của nó, nên cây ngày càng thấp.
- **Gộp theo kích thước:** luôn gắn cây nhỏ vào cây lớn, để cây không bị cao lên vô ích.

Có cả hai thì mỗi thao tác gần như O(1). Khi phỏng vấn, nói "gần như hằng số" là đủ.

### Khi nào dùng Union-Find thay cho DFS

| Tình huống | Nên dùng |
| --- | --- |
| Graph có sẵn toàn bộ, hỏi một lần về số nhóm hoặc tính liên thông | DFS hoặc BFS, code ngắn hơn |
| Cạnh được thêm dần, hỏi xen kẽ "đã nối với nhau chưa" | Union-Find |
| Tìm cạnh thừa tạo chu trình trong graph vô hướng | Union-Find: cạnh nào có `union` trả về `False` |
| Gộp các nhóm theo quan hệ tương đương, ví dụ tài khoản trùng email | Union-Find |

Giá trị trả về `True` hoặc `False` của `union` và biến `count` là hai thứ lấy ra dùng nhiều nhất: một cái phát hiện chu trình, một cái cho số thành phần liên thông.

## 6. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Lưới ô vuông, đếm số vùng, đảo, diện tích vùng | DFS hoặc BFS trên grid |
| Số nhóm bạn bè, số tỉnh, mạng có liên thông không | Đếm thành phần liên thông bằng DFS, hoặc Union-Find |
| Số bước ít nhất, biến đổi ngắn nhất từ A sang B | BFS |
| Lan truyền theo thời gian từ nhiều điểm, khoảng cách tới điểm gần nhất | BFS nhiều nguồn |
| Môn tiên quyết, thứ tự thực hiện, phụ thuộc | Topological sort (Kahn) |
| "Có thể hoàn thành hết không" với các ràng buộc trước sau | Topological sort để phát hiện chu trình |
| Cạnh thêm dần, hỏi đã nối chưa, tìm cạnh thừa | Union-Find |
| Sao chép graph, duyệt mà không lặp vô hạn | Hash map từ node cũ sang node mới, đóng vai trò `visited` |

Nhiều đề không nói chữ "graph". Nếu có các đối tượng và quan hệ giữa từng cặp đối tượng, hãy thử coi đối tượng là đỉnh và quan hệ là cạnh. Ví dụ các từ khác nhau đúng một kí tự, hay các trạng thái của một ổ khoá số.

## 7. Bài luyện tập

Bốn bài chính, mỗi bài luyện một công cụ. Gợi ý nằm ở mục 9.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS trên grid | O(rows × cols) |
| 2 | [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | BFS nhiều nguồn | O(rows × cols) |
| 3 | [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological sort | O(V + E) |
| 4 | [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Medium | Union-Find | O(n²) do đầu vào là ma trận |

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [133. Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium | DFS với hash map |
| [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topological sort, trả về thứ tự |
| [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | Medium | DFS trên grid, bắt đầu từ biên |
| [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium | Union-Find phát hiện chu trình |
| [127. Word Ladder](https://leetcode.com/problems/word-ladder/) | Hard | BFS trên graph ngầm |

Với bài 547, hãy làm bằng Union-Find để luyện khuôn mẫu, dù DFS cũng giải được. Tự gõ lại lớp `UnionFind` từ trí nhớ thay vì chép từ mục 5.

## 8. Tự kiểm tra cuối ca

- [ ] Vì sao duyệt graph cần tập `visited` còn duyệt tree thì không?
- [ ] Vì sao phải đánh dấu `visited` lúc thêm vào hàng đợi, không phải lúc lấy ra?
- [ ] Vì sao BFS cho đường đi ngắn nhất, và điều kiện nào thì điều đó không còn đúng?
- [ ] BFS nhiều nguồn khác gì so với chạy BFS riêng từ từng nguồn?
- [ ] Trong thuật toán Kahn, vì sao `len(order) < n` nghĩa là có chu trình?
- [ ] `union` trả về `False` khi nào, và điều đó dùng để làm gì?
- [ ] Viết lại từ trí nhớ: vòng lặp sinh bốn hàng xóm trên grid, thuật toán Kahn, và lớp `UnionFind`.

## 9. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**200. Number of Islands**

- Nấc 1: mỗi hòn đảo là một thành phần liên thông trên grid. Khuôn mẫu nào ở mục 2 đếm thành phần liên thông?
- Nấc 2: duyệt mọi ô; gặp ô đất chưa thăm thì tăng biến đếm và chạy DFS từ đó để đánh dấu cả hòn đảo. Chú ý grid chứa kí tự `"1"` và `"0"`, không phải số.

**994. Rotting Oranges**

- Nấc 1: mọi quả thối lan ra cùng lúc, và đề hỏi số phút. Kĩ thuật nào ở mục 3 mô tả đúng việc này?
- Nấc 2: đưa mọi quả thối vào hàng đợi và đếm số quả tươi. Chạy BFS theo từng tầng, mỗi tầng là một phút; quả tươi bị lan thì đổi thành thối và giảm biến đếm. Cuối cùng còn quả tươi thì trả về -1. Cẩn thận hai trường hợp: không có quả tươi nào ngay từ đầu, và không đếm thừa một phút ở tầng cuối.

**207. Course Schedule**

- Nấc 1: học hết được mọi môn tương đương với điều gì về graph phụ thuộc?
- Nấc 2: dùng thuật toán Kahn và đếm số môn lấy ra khỏi hàng đợi; bằng `numCourses` thì trả về `True`. Với cặp `[a, b]`, cạnh đi từ `b` tới `a`.

**547. Number of Provinces**

- Nấc 1: đầu vào là ma trận kề thay vì danh sách cạnh. Bài hỏi số thành phần liên thông.
- Nấc 2: tạo `UnionFind(n)`; với mỗi cặp `i < j` có `isConnected[i][j] == 1` thì gọi `union(i, j)`; trả về `count`.

**Bài thêm, chỉ nấc 1**

- 133: giữ một dict từ node gốc sang bản sao của nó; dict này cũng là tập `visited`.
- 210: chính là hàm `topo_order` ở mục 4, chú ý hướng cạnh.
- 130: thay vì tìm vùng bị bao, tìm vùng **không** bị bao: bắt đầu DFS từ các ô `O` nằm trên biên.
- 684: gọi `union` cho từng cạnh theo thứ tự; cạnh đầu tiên trả về `False` là đáp án.
- 127: mỗi từ là một đỉnh, hai từ khác nhau đúng một kí tự thì có cạnh; BFS từ từ đầu tới từ đích.
