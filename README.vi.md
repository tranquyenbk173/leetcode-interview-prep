# Ôn LeetCode cho phỏng vấn — khoá 7 ca

Một khoá ngắn và có chủ kiến để ôn phỏng vấn thuật toán: bảy ca lí thuyết, mỗi ca kèm khuôn mẫu code Python đã chạy thử và một bộ bài luyện nhỏ, cùng một phương pháp luyện tập hướng tới việc tạo phản xạ chứ không phải học thuộc lời giải.

Có bản [Tiếng Việt](#bảy-ca-học) và [English](README.md).

## Dành cho ai

Người đã viết được Python và sắp đi phỏng vấn. Không cần nền competitive programming. Cần khoảng 1,5 tiếng mỗi ca.

Khoá này **không** phủ hết mọi chủ đề. Nó chỉ lấy những chủ đề thật sự hay gặp, theo thứ tự mà ca sau dùng được kết quả của ca trước.

## Bảy ca học

| # | Ca học | Nội dung |
| --- | --- | --- |
| 1 | [Array, hash map, two pointers, sliding window](vi/01-mang-hashmap-two-pointers-sliding-window.md) | prefix sum, hash map/set, two pointers, sliding window |
| 2 | [Binary search và stack](vi/02-binary-search-stack.md) | hai quy ước khoảng, tìm biên, nhị phân trên đáp án, monotonic stack |
| 3 | [Linked list và tree](vi/03-linked-list-tree.md) | dummy node, đảo danh sách, con trỏ nhanh/chậm, DFS trên xuống và dưới lên, BFS theo tầng |
| 4 | [Graph](vi/04-graph.md) | danh sách kề, lưới như đồ thị, BFS nhiều nguồn, sắp xếp tô-pô, union-find |
| 5 | [Heap, intervals và greedy](vi/05-heap-intervals-greedy.md) | `heapq`, top-k, sắp theo đầu và theo cuối, lập luận đổi chỗ |
| 6 | [Dynamic programming](vi/06-dynamic-programming.md) | định nghĩa trạng thái, DP 1D, bài toán ba lô, và xưởng chứng minh greedy |
| 7 | [DP 2D, backtracking và buổi mock](vi/07-dp-2d-backtracking-mock.md) | DP trên lưới, LCS, edit distance, chọn/đệ quy/hoàn tác, kịch bản mock 45 phút |

Phần thêm:

- [Bảng nhận dạng](vi/cheatsheet.md) — gộp bảng nhận dạng của cả 7 ca vào một trang. Đọc trang này trước khi vào phỏng vấn.
- [Sổ tay phỏng vấn](vi/interview-playbook.md) — 45 phút nên dùng thế nào, nên nói gì thành tiếng, và điều gì làm mất điểm.
- [Tài liệu tham khảo](vi/references.md) — năm nguồn đáng đọc, và mỗi nguồn thực ra dùng để làm gì.

## Cách luyện

Phương pháp quan trọng hơn nội dung. Cả bảy ca đều giả định bạn luyện theo cách này.

1. Đọc lí thuyết và **tự gõ lại từng khuôn mẫu một lần**. Không copy.
2. Với mỗi bài, tự nghĩ 15 phút. **Nêu brute force và độ phức tạp của nó trước**, rồi mới tối ưu.
3. Sau 15 phút chưa có hướng: xem gợi ý nấc 1 ở cuối ca, nghĩ tiếp.
4. Sau 30 phút chưa xong: xem gợi ý nấc 2, hoặc xem lời giải.
5. **Nếu đã xem lời giải: đóng lại và tự code từ đầu** cho tới khi qua hết test. Đọc lời giải không dạy bạn gì; viết lại được nó thì có.
6. Đánh dấu mọi bài phải xem gợi ý. **Làm lại các bài đó sau 2–3 ngày.**

Học thuộc *khuôn mẫu*, không học thuộc bài. Cả khoá có khoảng mười mấy khuôn mẫu, còn số bài thì hàng nghìn; chỉ khuôn mẫu là thứ chuyển được sang bài mới.

Một bài chỉ coi là biết khi vài ngày sau bạn viết lại được từ đầu mà không cần gợi ý.

## Vì sao có bộ này

Tôi soạn bộ tài liệu này trong lúc tự ôn LeetCode để đi phỏng vấn. Tôi hi vọng nó là một hệ thống khởi đầu — một thứ tự học hợp lí cùng bộ bài tập cơ bản — giúp bạn có tư duy đúng ngay từ đầu khi tiếp cận một bài phỏng vấn.

Toàn bộ code là Python 3 và đều đã được chạy thử trước khi đưa vào tài liệu. Nếu bạn thấy lỗi, hãy mở issue.
