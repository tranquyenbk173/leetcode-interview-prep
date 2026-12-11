# Tài liệu tham khảo

Năm nguồn, và điều quan trọng hơn: mỗi nguồn dùng để làm gì. Phần lớn thời gian mất oan khi ôn là do dùng sai nguồn — đọc CLRS để học code, hay xem video giải thay cho việc tự nghĩ.

## Thứ tự dùng khi bí một bài

Đây mới là phần cốt yếu, nguồn chỉ là phụ:

1. Tự nghĩ 15 phút, có nêu brute force.
2. Gợi ý nấc 1 ở cuối ca tương ứng.
3. Gợi ý nấc 2, hoặc **một** lời giải bên ngoài. Một thôi.
4. Đóng lời giải lại, tự code từ đầu.
5. Ghi bài đó vào danh sách làm lại sau 2–3 ngày.

Xem hai, ba lời giải khác nhau cho cùng một bài cho cảm giác hiểu bài, nhưng cái bạn học được là cách đọc lời giải, không phải cách tìm ra nó.

## Nguồn bài tập

**[LeetCode — Top Interview 150](https://leetcode.com/studyplan/top-interview-150/)** — dùng làm kho bài, không dùng làm giáo trình. Thứ tự học đã có trong bảy ca ở đây; danh sách đó để lấy thêm bài cùng dạng khi muốn luyện dày hơn một chủ đề, và để lấy bài lạ cho buổi mock.

**[NeetCode](https://neetcode.io/)** — roadmap và video giải thích. Dùng ở bước 3 bên trên, sau khi đã tự nghĩ và thất bại. Điểm mạnh là giải thích tại sao chọn hướng đó, không chỉ đưa code.

## Sách

**Steven Skiena, *The Algorithm Design Manual*** — phần hai là một mục lục tra cứu kiểu "tôi có bài toán thế này, người ta biết gì về nó". Dùng để trả lời câu "bài này thuộc họ nào, cấu trúc nào phù hợp", không dùng để học viết code. Phần "war stories" đáng đọc vì nó cho thấy quá trình chọn hướng, đúng thứ phỏng vấn chấm.

**Cormen và cộng sự, *Introduction to Algorithms* (CLRS)** — sách tra, không phải sách đọc từ đầu tới cuối để ôn phỏng vấn. Mở ra khi cần một phát biểu chính xác hoặc một chứng minh: tại sao Dijkstra cần trọng số không âm, vì sao union-find với path compression gần như O(1). Đọc tuần tự thì tốn hàng trăm giờ cho thứ phỏng vấn không hỏi.

**Gayle Laakmann McDowell, *Cracking the Coding Interview*** — phần bài tập đã cũ so với mặt bằng hiện nay, nhưng phần nói về quy trình phỏng vấn, cách trình bày và vòng behavioural thì vẫn dùng được.

## Tài liệu Python

**[Thư viện chuẩn: `collections`, `heapq`, `bisect`, `functools`](https://docs.python.org/3/library/)** — nguồn duy nhất trong danh sách này nên đọc hết một lần. `heapq` và `bisect` đều ngắn, mỗi trang mươi phút, và chúng là thứ bạn gõ đi gõ lại trong mọi bài heap hay binary search. Biết sẵn `deque`, `defaultdict`, `Counter`, `lru_cache` giúp bạn khỏi tự cài lại những thứ đã có.

Ba chỗ trong tài liệu Python đáng đọc kĩ vì đúng là nơi hay sai:

- `list.sort` sửa tại chỗ và trả về `None`, còn `sorted` trả về list mới. Lẫn hai cái này là lỗi hay gặp nhất.
- `heapq` chỉ có min-heap. Muốn max-heap thì đẩy giá trị âm vào.
- Giới hạn độ sâu đệ quy mặc định là 1000, nên DFS đệ quy trên dữ liệu lớn sẽ gãy; đó là lí do ca 4 dùng BFS cho lưới lớn.

## Thứ không có trong danh sách này

Các khoá "học thuật toán trong 30 ngày" và danh sách 500 bài. Vấn đề của chúng không phải chất lượng mà là tỉ lệ: khối lượng lớn, phản xạ thu được ít. Mười hai khuôn mẫu viết lại được từ đầu có giá trị hơn ba trăm bài đã từng đọc lời giải.
