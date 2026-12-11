# Sổ tay 45 phút phỏng vấn

Khoá này dạy kĩ thuật. Trang này nói về việc khác: dùng 45 phút trong phòng phỏng vấn thế nào. Hai thứ đó tách rời nhau — nhiều người giải được bài ở nhà nhưng mất điểm trong phòng vì quy trình, không vì thuật toán.

Phần mock có kịch bản và bảng tự chấm nằm ở [ca 7, mục 6](07-dp-2d-backtracking-mock.md). Trang này là phần nền của kịch bản đó.

## Vòng lặp sáu bước

Luôn theo thứ tự này, kể cả khi bạn nhìn ra cách giải ngay từ giây đầu.

**1. Nói lại đề bằng lời của bạn (1–2 phút).**
Một câu thôi: "Vậy đề cho một mảng số nguyên và cần tìm đoạn con liên tiếp có tổng lớn nhất, đúng không?" Nếu bạn hiểu sai đề, đây là chỗ duy nhất phát hiện ra mà chưa mất gì.

**2. Hỏi ràng buộc (1–2 phút).**
Bốn câu gần như luôn đáng hỏi:

- n lớn nhất khoảng bao nhiêu?
- Dữ liệu có thể rỗng không? Có số âm, số trùng không?
- Có cần giữ nguyên mảng vào không?
- Nếu có nhiều đáp án, trả về cái nào cũng được không?

Câu đầu quyết định độ phức tạp bạn phải nhắm tới ([bảng ràng buộc](cheatsheet.md)). Ba câu sau là nguồn của phần lớn lỗi biên.

**3. Nêu brute force kèm độ phức tạp (2–3 phút).**
"Cách thô là thử mọi cặp, O(n²)." Làm vậy có ba cái lợi: chứng minh bạn hiểu đề, cho bạn một mốc để so, và nếu hết giờ thì bạn vẫn có một lời giải để nói. Đừng bỏ bước này vì sợ trông kém. Người phỏng vấn muốn thấy bạn đi từ đâu tới đâu.

**4. Nêu hướng tối ưu và lí do, rồi chờ phản hồi (2–3 phút).**
"Chỗ lãng phí là tôi tính lại cùng một tổng nhiều lần. Nếu nhớ các tổng đã thấy trong một hash map thì còn một lượt, O(n)." Nói xong hãy dừng một nhịp. Người phỏng vấn thường gật hoặc đẩy bạn sang hướng khác — rẻ hơn nhiều so với việc code 20 phút theo hướng sai.

**5. Code, vừa viết vừa nói (15–20 phút).**
Viết tên biến có nghĩa. Nói mình đang làm gì ở mức ý định, không đọc code thành tiếng: "giờ tôi đi hết mảng, với mỗi phần tử thì kiểm tra phần bù đã gặp chưa" chứ không phải "for i in range len nums".

**6. Tự chạy tay rồi chốt độ phức tạp (3–5 phút).**
Lấy ví dụ nhỏ nhất **chưa tầm thường**, chạy từng dòng, viết giá trị các biến ra bên cạnh. Sau đó thử nghĩ nhanh ba ca biên: rỗng, một phần tử, toàn phần tử giống nhau. Cuối cùng nói độ phức tạp thời gian và bộ nhớ. Đừng bao giờ nói "xong rồi" mà chưa chạy tay — người phỏng vấn sẽ tìm ra lỗi thay bạn, và điều đó khác hẳn việc bạn tự tìm ra.

## Khi bí

Bí là bình thường và không mất điểm. Im lặng thì mất.

Khi không biết đi tiếp thế nào, **nói ra chính cái bí đó**: "Tôi đang nghĩ greedy, nhưng chưa chắc nó đúng. Để tôi thử tìm phản ví dụ." Câu đó giữ mạch nói, và nó cho người phỏng vấn một chỗ để gợi ý — họ thường muốn gợi ý, nhưng không gợi ý được nếu không biết bạn đang vướng ở đâu.

Ba việc đáng làm khi bí, theo thứ tự:

1. Làm bài nhỏ lại. Giải cho n = 3 bằng tay, tìm quy luật.
2. Hỏi ngược đề bài: ràng buộc nào mình chưa dùng? Đề cho "mảng đã sắp xếp" mà mình chưa dùng tính sắp xếp thì gần như chắc chắn đó là chỗ phải khai thác.
3. Quay về brute force và hỏi: chỗ nào trong đó bị tính lại? Chỗ bị tính lại luôn chỉ đúng vào kĩ thuật cần dùng — nhớ lại thì dùng hash map hoặc DP, loại bỏ nửa thì dùng binary search.

## Những thứ làm mất điểm

Theo thứ tự hay gặp:

1. **Code trước khi hỏi.** Lao vào viết ngay giây thứ 30. Tiết kiệm 2 phút, mất 20 phút khi hiểu sai đề.
2. **Im lặng dài.** Nghĩ 5 phút trong đầu rồi mới nói kết luận. Người phỏng vấn không chấm được cái họ không thấy.
3. **Không chạy tay.** Nói "xong" rồi để người phỏng vấn tìm ra lỗi off-by-one.
4. **Nói độ phức tạp sai.** Đặc biệt hay sai ở ba chỗ: bỏ qua chi phí sắp xếp, nói nhầm O(n) cho vòng lặp lồng có `break`, và không tính bộ nhớ của ngăn xếp đệ quy.
5. **Bỏ qua ca biên.** Rỗng, một phần tử, toàn phần tử giống nhau, giá trị âm.
6. **Bảo vệ hướng sai.** Khi người phỏng vấn gợi ý một hướng khác, đó gần như luôn là tín hiệu. Hãy nghe thử, đừng cố chứng minh hướng cũ.
7. **Học thuộc lời giải.** Lộ ra ngay khi bị hỏi "vì sao chỗ này là `<=` chứ không phải `<`". Đây đúng là lí do khoá này bắt học khuôn mẫu chứ không học bài.

## Vài câu nên thuộc

Phỏng vấn bằng tiếng Anh thì đừng vừa nghĩ thuật toán vừa nghĩ cách diễn đạt. Thuộc sẵn mấy câu khung:

- "Let me make sure I understand the problem correctly."
- "What's the maximum size of n?" / "Can the input be empty?" / "Are there duplicates?"
- "The brute force is O(n²) because I'd check every pair. Let me think about how to do better."
- "The wasteful part is that I recompute the same sum, so I'll remember what I've seen in a hash map."
- "Before I code this, does that approach sound reasonable to you?"
- "Let me trace through a small example."
- "This runs in O(n log n) time and O(n) extra space."
- "I'm stuck on whether this greedy rule is correct — let me try to find a counterexample."

## Hai điều cuối

**Phỏng vấn không phải competitive programming.** Không ai chấm tốc độ gõ hay số dòng. Người ta chấm việc bạn có đi tới lời giải một cách có hệ thống không, có nói được vì sao không, và có tự tìm ra lỗi của mình không.

**Một bài giải đúng kèm quy trình tốt hơn hai bài giải đúng trong im lặng.** Nếu phải chọn giữa tối ưu thêm một chút và chạy tay cho chắc, hãy chọn chạy tay.
