# Bảng nhận dạng dạng bài

Gộp bảng nhận dạng của cả bảy ca vào một trang. Dùng theo hai cách:

- **Khi luyện:** đọc đề, tự đoán kĩ thuật, rồi mới tra bảng để đối chiếu. Tra trước thì bảng làm hộ bạn phần khó nhất.
- **Trước khi phỏng vấn:** đọc cột bên phải và tự nhớ lại khuôn mẫu code của từng kĩ thuật. Nếu có kĩ thuật nào không nhớ nổi khuôn mẫu, mở lại ca tương ứng.

## Mảng, chuỗi, hash map

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Tìm cặp hoặc phần bù, mảng chưa sắp xếp, cần chỉ số gốc | Hash map "nhớ cái đã thấy" | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Đếm, tìm trùng lặp, anagram, gom nhóm | `Counter` hoặc hash map theo khoá chuẩn hoá | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Mảng đã sắp xếp, tìm cặp hoặc bộ ba theo tổng | Two pointers ngược chiều | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Sửa mảng tại chỗ, bộ nhớ phụ O(1) | Two pointers cùng chiều | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Palindrome, so hai đầu | Two pointers ngược chiều | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Đoạn con liên tiếp dài nhất hoặc ngắn nhất thoả điều kiện | Sliding window co giãn | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Đoạn con liên tiếp độ dài đúng bằng k | Sliding window cố định | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Tổng đoạn con, có số âm, hoặc đếm số đoạn | Prefix sum kết hợp hash map | [1](01-mang-hashmap-two-pointers-sliding-window.md) |
| Nhiều truy vấn tổng trên cùng một mảng | Prefix sum | [1](01-mang-hashmap-two-pointers-sliding-window.md) |

"subarray" và "substring" là liên tiếp, "subsequence" thì không. Sliding window chỉ dùng cho loại liên tiếp.

## Binary search và stack

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Mảng đã sắp xếp, yêu cầu O(log n) | Binary search | [2](02-binary-search-stack.md) |
| Vị trí đầu tiên hoặc cuối cùng của một giá trị, vị trí chèn | Tìm biên (`first_true`) | [2](02-binary-search-stack.md) |
| Mảng sắp xếp bị xoay, mảng "núi", tìm đỉnh | Binary search với điều kiện loại nửa riêng | [2](02-binary-search-stack.md) |
| "Nhỏ nhất sao cho...", "lớn nhất sao cho...", kiểm tra dễ hơn tìm | Binary search trên đáp án | [2](02-binary-search-stack.md) |
| Ngoặc, thẻ lồng nhau, cặp mở và đóng | Stack | [2](02-binary-search-stack.md) |
| Tính biểu thức, hoàn tác, đường dẫn thư mục | Stack | [2](02-binary-search-stack.md) |
| "Phần tử lớn hơn kế tiếp", "bao nhiêu ngày cho tới khi" | Monotonic stack | [2](02-binary-search-stack.md) |
| Diện tích hình chữ nhật lớn nhất trong biểu đồ cột, hứng nước mưa | Monotonic stack | [2](02-binary-search-stack.md) |

## Linked list và tree

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Xây list mới, trộn hai list, node đầu có thể bị xoá | Dummy node | [3](03-linked-list-tree.md) |
| Đảo list, đảo một đoạn, kiểm tra list đối xứng | Đảo với `prev`, `cur`, `nxt` | [3](03-linked-list-tree.md) |
| Node giữa, có vòng lặp không, node thứ k từ cuối | Con trỏ nhanh và chậm | [3](03-linked-list-tree.md) |
| Độ sâu, số node, cây cân bằng, đường kính | DFS từ dưới lên | [3](03-linked-list-tree.md) |
| Tổng đường đi từ gốc, ràng buộc do tổ tiên đặt ra | DFS từ trên xuống, truyền tham số | [3](03-linked-list-tree.md) |
| Theo từng tầng, nhìn từ bên phải, độ sâu nhỏ nhất | BFS theo tầng | [3](03-linked-list-tree.md) |
| BST, phần tử nhỏ thứ k, kiểm tra hợp lệ | Inorder cho dãy tăng, hoặc khoảng giá trị cho phép | [3](03-linked-list-tree.md) |
| Hai cây giống nhau, cây đối xứng | Đệ quy trên hai node cùng lúc | [3](03-linked-list-tree.md) |

## Graph

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Lưới ô vuông, đếm số vùng, đảo, diện tích vùng | DFS hoặc BFS trên grid | [4](04-graph.md) |
| Số nhóm bạn bè, số tỉnh, mạng có liên thông không | Đếm thành phần liên thông, hoặc Union-Find | [4](04-graph.md) |
| Số bước ít nhất, biến đổi ngắn nhất từ A sang B | BFS | [4](04-graph.md) |
| Lan truyền theo thời gian từ nhiều điểm | BFS nhiều nguồn | [4](04-graph.md) |
| Môn tiên quyết, thứ tự thực hiện, phụ thuộc | Topological sort (Kahn) | [4](04-graph.md) |
| "Có hoàn thành hết được không" với ràng buộc trước sau | Topological sort để phát hiện chu trình | [4](04-graph.md) |
| Cạnh thêm dần, hỏi đã nối chưa, tìm cạnh thừa | Union-Find | [4](04-graph.md) |
| Đường đi ngắn nhất, trọng số không âm | Dijkstra | [5](05-heap-intervals-greedy.md) |

Nhiều đề không nói chữ "graph". Có các đối tượng và quan hệ giữa từng cặp thì thử coi đối tượng là đỉnh, quan hệ là cạnh.

## Heap, intervals, greedy

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Phần tử lớn thứ k, k phần tử lớn nhất hay hay gặp nhất | Heap cỡ k | [5](05-heap-intervals-greedy.md) |
| Lặp lại việc lấy nhỏ nhất rồi thêm phần tử mới | Heap | [5](05-heap-intervals-greedy.md) |
| Trộn k list đã sắp xếp, trung vị của dòng dữ liệu | Heap (trung vị dùng hai heap) | [5](05-heap-intervals-greedy.md) |
| Gộp đoạn, chèn đoạn, lịch có xung đột không | Sắp theo `start` | [5](05-heap-intervals-greedy.md) |
| Chọn nhiều đoạn rời nhau nhất, bỏ ít đoạn nhất | Sắp theo `end`, greedy | [5](05-heap-intervals-greedy.md) |
| Số phòng họp cần cùng lúc | Sắp theo `start`, min-heap các `end` | [5](05-heap-intervals-greedy.md) |
| Có tới được đích không, số bước nhảy ít nhất | Greedy theo vị trí xa nhất tới được | [5](05-heap-intervals-greedy.md) |

## Dynamic programming và backtracking

| Dấu hiệu trong đề | Kĩ thuật | Ca |
| --- | --- | --- |
| Đếm số cách làm một việc | DP, cộng các nhánh | [6](06-dynamic-programming.md) |
| Lớn nhất hoặc nhỏ nhất, mà greedy có phản ví dụ | DP, lấy max hoặc min các nhánh | [6](06-dynamic-programming.md) |
| Có đạt được không, có chia được không | DP với bảng `bool` | [6](06-dynamic-programming.md) |
| Chọn một tập con thoả ràng buộc tổng | DP kiểu ba lô | [6](06-dynamic-programming.md) |
| Không được chọn hai phần tử liền kề | DP 1D kiểu House Robber | [6](06-dynamic-programming.md) |
| Dãy con, không cần liên tiếp | DP, trạng thái "kết thúc tại i" | [6](06-dynamic-programming.md) |
| Lưới, đếm đường đi hoặc tổng nhỏ nhất | DP 2D trên lưới | [7](07-dp-2d-backtracking-mock.md) |
| Hai chuỗi, tìm phần chung | DP 2D trên cặp tiền tố | [7](07-dp-2d-backtracking-mock.md) |
| Biến chuỗi này thành chuỗi kia, ít thao tác nhất | Edit distance | [7](07-dp-2d-backtracking-mock.md) |
| Liệt kê tất cả tập con, hoán vị, tổ hợp | Backtracking | [7](07-dp-2d-backtracking-mock.md) |
| Xếp hậu, Sudoku, tô màu | Backtracking có cắt nhánh | [7](07-dp-2d-backtracking-mock.md) |
| Tìm từ trong lưới kí tự | Backtracking trên grid, nhớ hoàn tác | [7](07-dp-2d-backtracking-mock.md) |

## Ràng buộc nói cho bạn độ phức tạp cần đạt

Giả định thô: khoảng 10⁸ phép tính một giây.

| n lớn nhất | Độ phức tạp đề chờ đợi | Thường là |
| --- | --- | --- |
| ≤ 10 | O(n!) | Hoán vị, vét cạn |
| ≤ 20 | O(2ⁿ) | Backtracking, bitmask |
| ≤ 100 | O(n³) | DP 2D nặng, Floyd–Warshall |
| ≤ 1 000 | O(n²) | DP 2D, hai vòng lặp |
| ≤ 10⁵ | O(n log n) | Sắp xếp, heap, binary search ngoài vòng |
| ≤ 10⁶ | O(n) | Một lượt duyệt, hash map, two pointers |
| tới 10⁹ | O(log n) hoặc công thức | Binary search trên đáp án, toán |

Đọc ràng buộc **trước** khi nghĩ cách giải. Nó loại bỏ phần lớn các hướng sai mà không tốn một phút nào.

## Hai câu hỏi phân biệt hay phải trả lời

**Greedy hay DP?** Phát biểu quy tắc greedy thành một câu, dành 2 phút tìm phản ví dụ. Tìm được thì dùng DP. Không tìm được thì phác một lập luận đổi chỗ; lập luận trôi chảy thì dùng greedy. Dấu hiệu phụ khá đáng tin: đề **cấm** một thứ gì đó (không chọn hai phần tử liền kề, mỗi món chỉ lấy một lần) thì khả năng cao là DP, vì chính ràng buộc đó làm lựa chọn trước mắt ảnh hưởng tới tương lai. Chi tiết và bài tập ở [xưởng greedy, ca 6](06-dynamic-programming.md).

**Backtracking hay DP?** Xem đề hỏi gì: liệt kê ra từng lời giải thì backtracking; đếm số lượng, hỏi giá trị tốt nhất, hay hỏi có tồn tại không thì DP. DP ghi nhớ giá trị của bài con nên không tính lại, còn backtracking phải in ra từng lời giải nên không gộp được.
