# Ca 3 — Linked List và Tree (DFS/BFS)

Ca này dạy hai cấu trúc dựa trên con trỏ: linked list (ba kĩ thuật) và binary tree (DFS và BFS). Cách học giữ như cũ: tự nghĩ 15 phút, gợi ý nấc 1, tới 30 phút thì gợi ý nấc 2.

## 0. Khởi động

| Bài | Độ khó | Mục đích |
| --- | --- | --- |
| [15. 3Sum](https://leetcode.com/problems/3sum/) | Medium | Làm lại từ đầu, không nhìn code cũ. Đã qua 2 ngày kể từ ca 1. |
| [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Stack tính biểu thức, bài thêm của ca 2 |
| [155. Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Thiết kế cấu trúc dữ liệu, bài thêm của ca 2 |

Với 3Sum, mục tiêu là viết xong trong 15 phút và qua ngay lần Submit đầu. Nếu chưa được, đánh dấu để làm lại lần nữa sau 3 ngày. Gợi ý cho 150 và 155 nằm ở cuối tài liệu ca 2.

Thói quen riêng của ca này: **vẽ ra giấy**. Với linked list và tree, lỗi gần như luôn là một con trỏ trỏ sai chỗ, và nhìn code thì không thấy được. Vẽ 3–4 node, rồi đi từng dòng code và vẽ lại mũi tên.

## 1. Linked list cơ bản

Linked list là chuỗi các node, mỗi node giữ một giá trị và một con trỏ tới node kế tiếp. Khác với array, nó không truy cập được theo chỉ số: muốn tới node thứ k phải đi k bước từ đầu. Bù lại, chèn và xoá tại một vị trí đã biết là O(1), chỉ cần đổi vài con trỏ.

LeetCode định nghĩa sẵn node như sau, bạn không cần viết lại:

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

Hàm nhận vào `head`, là node đầu tiên, hoặc `None` nếu list rỗng. Node cuối có `next` là `None`.

Khuôn mẫu duyệt:

```python
cur = head
while cur:                 # dừng khi đi quá node cuối
    print(cur.val)
    cur = cur.next
```

Hai điều kiện dừng hay bị nhầm:

| Điều kiện | Khi vòng lặp kết thúc, `cur` là | Dùng khi |
| --- | --- | --- |
| `while cur:` | `None` | Cần xử lí mọi node |
| `while cur.next:` | Node cuối cùng | Cần dừng ở node cuối để nối thêm |

Lỗi phổ biến nhất của cả ca này là `AttributeError: 'NoneType' object has no attribute 'next'`. Nó xảy ra khi bạn viết `x.next` hoặc `x.val` mà `x` đang là `None`. Trước mỗi dấu chấm, tự hỏi: biến này có thể là `None` ở đây không? Đặc biệt với `while cur.next:` thì phải chắc `cur` khác `None` ngay từ đầu, tức list không rỗng.

Một điểm về Python: gán `a = b` với node không sao chép node, mà cho `a` và `b` cùng trỏ tới một node. Sửa `a.next` thì nhìn qua `b` cũng thấy thay đổi.

## 2. Ba kĩ thuật linked list

Gần như mọi bài linked list trong phỏng vấn là tổ hợp của ba kĩ thuật sau.

### Dummy node

Khi xây một list mới hoặc khi node đầu có thể bị xoá, tạo một node giả đứng trước `head`. Nhờ đó mọi node thật đều có node đứng trước, và bạn không phải viết trường hợp riêng cho node đầu. Ví dụ xoá mọi node có giá trị bằng `val`:

```python
def remove_value(head, val):
    dummy = ListNode(0, head)
    cur = dummy
    while cur.next:
        if cur.next.val == val:
            cur.next = cur.next.next   # bỏ qua node cần xoá
        else:
            cur = cur.next
    return dummy.next                  # head mới, có thể khác head cũ
```

Để xoá một node, bạn phải đứng ở node **trước** nó. Vì vậy code kiểm tra `cur.next` chứ không kiểm tra `cur`. Luôn trả về `dummy.next`, không phải `head`, vì `head` cũ có thể đã bị xoá.

### Đảo list

Đây là thao tác nên thuộc lòng nhất, vì nó là bước con của nhiều bài khó hơn. Ý tưởng: đi dọc list, ở mỗi node đổi mũi tên `next` quay ngược lại.

```python
def reverse(head):
    prev = None
    cur = head
    while cur:
        nxt = cur.next     # 1. giữ lại phần còn lại trước khi cắt
        cur.next = prev    # 2. đảo mũi tên
        prev = cur         # 3. tiến prev
        cur = nxt          # 4. tiến cur
    return prev            # prev là head mới
```

Chạy tay với `1 -> 2 -> 3`:

| Sau vòng lặp | Phần đã đảo (bắt đầu từ `prev`) | Phần chưa xử lí (bắt đầu từ `cur`) |
| --- | --- | --- |
| Ban đầu | rỗng | 1 -> 2 -> 3 |
| 1 | 1 | 2 -> 3 |
| 2 | 2 -> 1 | 3 |
| 3 | 3 -> 2 -> 1 | rỗng |

Bước 1 là bước hay bị quên: nếu đảo mũi tên trước khi lưu `cur.next`, bạn mất đường tới phần còn lại của list.

### Con trỏ nhanh và chậm

Hai con trỏ cùng xuất phát từ đầu, `slow` đi mỗi lần một bước, `fast` đi hai bước. Khi `fast` tới cuối thì `slow` ở giữa. Ví dụ tìm node giữa:

```python
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

Điều kiện `fast and fast.next` cần cả hai vế: `fast.next.next` chỉ an toàn khi cả `fast` lẫn `fast.next` đều khác `None`. Thứ tự cũng quan trọng: phải kiểm tra `fast` trước.

Kĩ thuật này còn dùng cho hai việc nữa. Phát hiện vòng lặp trong list: nếu có vòng, con trỏ nhanh sẽ đuổi kịp con trỏ chậm. Tìm node thứ k từ cuối: cho một con trỏ đi trước k bước, rồi cả hai cùng đi tới khi con trước chạm cuối.

## 3. Tree cơ bản và cách nghĩ đệ quy

Binary tree là cấu trúc mà mỗi node có tối đa hai con, trái và phải. LeetCode định nghĩa sẵn:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

Ví dụ dùng xuyên suốt phần này:

```
        4
       / \
      2   6
     / \   \
    1   3   7
```

Thuật ngữ cần biết: node gốc (root) là 4; lá (leaf) là node không có con, ở đây là 1, 3, 7; độ sâu của cây là số node trên đường dài nhất từ gốc tới lá, ở đây là 3. LeetCode ghi cây này dưới dạng `[4,2,6,1,3,null,7]`, liệt kê theo từng tầng từ trái sang phải.

**Cách nghĩ đệ quy.** Mỗi cây con cũng là một cây, nên hầu hết bài về tree giải được bằng cách trả lời ba câu hỏi:

1. Cây rỗng (`None`) thì đáp án là gì? Đây là trường hợp cơ sở.
2. Giả sử đã có đáp án của cây con trái và cây con phải, ta cần gì từ chúng?
3. Kết hợp hai đáp án đó với node hiện tại thế nào?

Ví dụ đếm số node của cây: cây rỗng có 0 node; cây khác rỗng có số node bằng 1 cộng số node hai cây con.

```python
def count(root):
    if not root:
        return 0
    return 1 + count(root.left) + count(root.right)
```

Điều cần tập là **tin vào lời gọi đệ quy**: khi viết `count(root.left)`, coi như nó đã trả về đúng, và chỉ lo cho node hiện tại. Cố lần theo từng lời gọi trong đầu là cách nhanh nhất để rối. Nếu cần kiểm tra, chạy tay trên cây một node và cây ba node là đủ.

Độ phức tạp: mỗi node được thăm một lần nên thời gian là O(n). Bộ nhớ là O(h) cho ngăn xếp đệ quy, với h là chiều cao cây: O(log n) nếu cây cân bằng, O(n) nếu cây lệch hẳn về một phía.

## 4. DFS trên tree

DFS đi sâu hết một nhánh rồi mới quay lại, và đệ quy chính là DFS. Thông tin có thể chảy theo hai hướng, và chọn đúng hướng là bước quyết định của mọi bài.

### Từ dưới lên: con trả kết quả về cho cha

Dùng khi đáp án của một node phụ thuộc vào cây con của nó. Hàm `count` ở mục 3 thuộc kiểu này. Một ví dụ khác, tổng mọi giá trị trong cây:

```python
def tree_sum(root):
    if not root:
        return 0
    return root.val + tree_sum(root.left) + tree_sum(root.right)
```

### Từ trên xuống: cha truyền thông tin cho con qua tham số

Dùng khi một node cần biết điều gì đó về đường đi từ gốc tới nó. Ví dụ kiểm tra có đường đi nào từ gốc tới lá có tổng bằng `target` không; phần tổng còn thiếu được truyền dần xuống:

```python
def has_path_sum(root, target):
    if not root:
        return False
    remaining = target - root.val
    if not root.left and not root.right:      # root là lá
        return remaining == 0
    return has_path_sum(root.left, remaining) or has_path_sum(root.right, remaining)
```

Kiểm tra "là lá" là `not root.left and not root.right`. Chỉ kiểm tra `not root` là chưa đủ, vì node có một con cũng có một phía là `None` nhưng không phải lá.

### Ba thứ tự duyệt

Chúng chỉ khác nhau ở chỗ xử lí node hiện tại vào lúc nào so với hai lời gọi đệ quy.

| Thứ tự | Xử lí node hiện tại | Kết quả trên cây ví dụ |
| --- | --- | --- |
| Preorder | Trước cả hai con | 4, 2, 1, 3, 6, 7 |
| Inorder | Giữa con trái và con phải | 1, 2, 3, 4, 6, 7 |
| Postorder | Sau cả hai con | 1, 3, 2, 7, 6, 4 |

```python
def inorder(root, out):
    if not root:
        return
    inorder(root.left, out)
    out.append(root.val)       # chuyển dòng này lên đầu là preorder, xuống cuối là postorder
    inorder(root.right, out)
```

### Binary search tree (BST)

BST là binary tree có thêm ràng buộc: mọi giá trị trong cây con trái nhỏ hơn node, mọi giá trị trong cây con phải lớn hơn node. Cây ví dụ ở mục 3 là một BST. Hai tính chất cần nhớ:

- Duyệt inorder một BST cho ra dãy tăng dần. Bảng trên cho thấy điều đó.
- Tìm kiếm trong BST giống binary search: so với node hiện tại rồi đi trái hoặc phải, tốn O(h).

Ràng buộc nói về **mọi** node trong cây con, không chỉ con trực tiếp. Đây là cái bẫy của bài Validate BST trong phần luyện tập.

## 5. BFS trên tree

BFS thăm cây theo từng tầng, từ gốc xuống. Dùng nó khi đề nói về tầng, về khoảng cách tới gốc, hoặc về node gần gốc nhất thoả một điều kiện. BFS dùng hàng đợi thay cho đệ quy.

```python
from collections import deque

def level_sums(root):
    if not root:
        return []
    res = []
    queue = deque([root])
    while queue:
        level_sum = 0
        for _ in range(len(queue)):        # số node của tầng hiện tại
            node = queue.popleft()
            level_sum += node.val
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        res.append(level_sum)
    return res
```

Với cây ví dụ, kết quả là `[4, 8, 11]`.

Ba chi tiết làm nên khuôn mẫu này:

- **`for _ in range(len(queue))`** là cách tách tầng. `len(queue)` được tính một lần khi vòng `for` bắt đầu, đúng bằng số node của tầng hiện tại. Các node con được thêm vào trong lúc lặp thuộc về tầng sau và không bị xử lí lẫn.
- **Dùng `deque` và `popleft()`**, không dùng `list.pop(0)`. Lấy ở đầu list tốn O(n), còn `popleft` là O(1).
- **Kiểm tra `if node.left` trước khi thêm**, để hàng đợi không bao giờ chứa `None`.

Độ phức tạp là O(n) thời gian. Bộ nhớ là O(w), với w là số node của tầng rộng nhất, có thể tới n/2.

**Chọn DFS hay BFS.** Nhiều bài giải được bằng cả hai. Chọn BFS khi đáp án gắn với tầng hoặc cần node gần gốc nhất. Chọn DFS khi đáp án gắn với đường đi từ gốc tới lá hoặc với toàn bộ cây con, vì code đệ quy ngắn hơn.

## 6. Nhận dạng dạng bài

| Dấu hiệu trong đề | Kĩ thuật nghĩ tới đầu tiên |
| --- | --- |
| Xây list mới, trộn hai list, node đầu có thể bị xoá | Dummy node |
| Đảo list, đảo một đoạn, kiểm tra list đối xứng | Đảo list với `prev`, `cur`, `nxt` |
| Node giữa, có vòng lặp không, node thứ k từ cuối | Con trỏ nhanh và chậm, hoặc hai con trỏ cách nhau k bước |
| Độ sâu, số node, cây cân bằng, đường kính | DFS từ dưới lên |
| Tổng đường đi từ gốc, ràng buộc do tổ tiên đặt ra | DFS từ trên xuống, truyền tham số |
| Theo từng tầng, nhìn từ bên phải, độ sâu nhỏ nhất | BFS theo tầng |
| BST, phần tử nhỏ thứ k, kiểm tra hợp lệ | Inorder cho dãy tăng dần, hoặc khoảng giá trị cho phép |
| Hai cây giống nhau, cây đối xứng | Đệ quy trên hai node cùng lúc |

## 7. Bài luyện tập

Ca này có 5 bài chính vì ba bài đầu là Easy và ngắn. Gợi ý nằm ở mục 9.

| # | Bài | Độ khó | Luyện kĩ thuật | Đích độ phức tạp |
| --- | --- | --- | --- | --- |
| 1 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Dummy node | O(n + m) |
| 2 | [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Con trỏ nhanh và chậm | O(n) thời gian, O(1) bộ nhớ |
| 3 | [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | DFS từ dưới lên | O(n) |
| 4 | [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS theo tầng | O(n) |
| 5 | [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | DFS từ trên xuống | O(n) |

Bài thêm cho buổi củng cố:

| Bài | Độ khó | Luyện kĩ thuật |
| --- | --- | --- |
| [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Viết lại khuôn mẫu đảo list từ trí nhớ |
| [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Medium | Dummy node và hai con trỏ cách nhau n bước |
| [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | Medium | Dummy node, xử lí số nhớ |
| [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Đệ quy cơ bản |
| [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) | Medium | BFS theo tầng |
| [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium | DFS từ dưới lên, trả về node |

Với bài 98, trước khi code hãy tự vẽ một cây mà mọi node đều đúng so với hai con trực tiếp nhưng cả cây vẫn không phải BST. Nếu vẽ được, bạn đã hiểu cái bẫy của bài.

## 8. Tự kiểm tra cuối ca

- [ ] Vì sao dùng dummy node thì phải trả về `dummy.next` chứ không phải `head`?
- [ ] Trong khuôn mẫu đảo list, nếu bỏ dòng `nxt = cur.next` thì hỏng ở đâu?
- [ ] Vì sao điều kiện của con trỏ nhanh là `fast and fast.next`, và vì sao thứ tự hai vế quan trọng?
- [ ] Ba câu hỏi cần trả lời khi viết một hàm đệ quy trên tree là gì?
- [ ] Khi nào thông tin cần đi từ trên xuống thay vì từ dưới lên?
- [ ] Dòng `for _ in range(len(queue))` trong BFS có tác dụng gì?
- [ ] Viết lại từ trí nhớ: đảo list và BFS theo tầng.

## 9. Gợi ý (chỉ xem sau khi đã tự nghĩ)

Nấc 1 xem sau 15 phút, nấc 2 xem sau 30 phút.

**21. Merge Two Sorted Lists**

- Nấc 1: tạo dummy node và một con trỏ `tail` chỉ vào cuối list kết quả. Mỗi bước nối thêm node nào?
- Nấc 2: khi cả hai list còn node, nối node có giá trị nhỏ hơn vào `tail.next`, tiến list đó và tiến `tail`. Khi một list hết, nối cả phần còn lại của list kia bằng một phép gán. Trả về `dummy.next`.

**141. Linked List Cycle**

- Nấc 1: nếu list có vòng, một con trỏ nhanh và một con trỏ chậm sẽ ra sao sau đủ nhiều bước?
- Nấc 2: dùng vòng lặp của hàm `middle`. Sau mỗi lần di chuyển, nếu `slow is fast` thì có vòng. Vòng lặp kết thúc bình thường nghĩa là không có vòng. So sánh node bằng `is`, không so `val`.

**104. Maximum Depth of Binary Tree**

- Nấc 1: trả lời ba câu hỏi ở mục 3 cho bài này.
- Nấc 2: cây rỗng có độ sâu 0. Cây khác rỗng có độ sâu bằng 1 cộng độ sâu lớn hơn trong hai cây con.

**102. Binary Tree Level Order Traversal**

- Nấc 1: khuôn mẫu mục 5 tính tổng mỗi tầng. Bài này cần gì thay cho tổng?
- Nấc 2: ở đầu mỗi tầng tạo một list rỗng, thêm `node.val` của từng node vào, hết tầng thì thêm list đó vào kết quả. Nhớ trường hợp cây rỗng.

**98. Validate Binary Search Tree**

- Nấc 1: so mỗi node với hai con trực tiếp là chưa đủ. Mỗi node bị ràng buộc bởi mọi tổ tiên của nó; ràng buộc đó có thể gói lại thành hai con số nào để truyền xuống?
- Nấc 2: viết hàm phụ nhận `(node, low, high)`, nghĩa là giá trị của node phải nằm trong khoảng mở từ `low` tới `high`. Node rỗng thì hợp lệ. Đi sang trái thì `high` thành `node.val`, đi sang phải thì `low` thành `node.val`. Bắt đầu với âm vô cực và dương vô cực. Cách khác: duyệt inorder và kiểm tra dãy tăng nghiêm ngặt.

**Bài thêm, chỉ nấc 1**

- 206: đây chính là khuôn mẫu mục 2, viết lại mà không nhìn.
- 19: dummy node, cho một con trỏ đi trước n bước rồi cả hai cùng đi; con sau sẽ dừng ngay trước node cần xoá.
- 2: dummy node và một biến nhớ; lặp khi còn node ở một trong hai list hoặc còn số nhớ.
- 226: đổi chỗ hai con của node hiện tại, rồi đệ quy xuống cả hai.
- 199: BFS theo tầng, lấy node cuối cùng của mỗi tầng.
- 236: hàm trả về node tìm thấy trong cây con. Nếu cả hai phía đều trả về khác `None` thì node hiện tại là đáp án.
