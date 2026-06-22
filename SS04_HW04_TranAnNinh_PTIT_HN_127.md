# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# Giải thích vì sao chọn phương án B

Phương án B là lựa chọn tối ưu nhất vì áp dụng đúng kỹ thuật **Iterative Prompting (Prompt lặp)** để tinh chỉnh kết quả AI đã sinh ra ở lượt trước.

Thay vì chỉ nói rằng chương trình chạy chậm, prompt này chỉ rõ:

- Vấn đề hiện tại của thuật toán.
- Nguyên nhân gây chậm.
- Độ phức tạp hiện tại.
- Thuật toán mong muốn.
- Độ phức tạp mục tiêu.
- Ràng buộc kỹ thuật cần giữ nguyên.

Nhờ đó AI có thể tạo ra lời giải đúng định hướng và đạt được hiệu năng mong muốn.

---

# Phân tích chi tiết phương án B

### Prompt B

> "Hàm fib đệ quy trên có độ phức tạp O(2N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

---

## Ưu điểm

### 1. Chỉ rõ nguyên nhân vấn đề

Prompt không chỉ nói "chạy chậm" mà còn xác định nguyên nhân:

```text
Hàm fib đệ quy có độ phức tạp rất lớn
```

AI hiểu rằng cần xử lý vấn đề thuật toán chứ không phải tối ưu cú pháp.

---

### 2. Chỉ định thuật toán cần sử dụng

Prompt yêu cầu cụ thể:

```text
Dynamic Programming
- Tabulation
hoặc
- Memoization
```

Điều này giúp AI đi đúng hướng thay vì tự suy đoán.

---

### 3. Xác định mục tiêu hiệu năng

Prompt quy định rõ:

```text
Time Complexity: O(N)
```

và

```text
Space Complexity: O(1) hoặc O(N)
```

Đây là tiêu chí kỹ thuật rất quan trọng.

---

### 4. Giữ nguyên ràng buộc kỹ thuật

Prompt yêu cầu:

```text
Giữ nguyên kiểu trả về long
```

Giúp tránh việc AI tự ý thay đổi API hiện có.

---

### 5. Thể hiện đúng tinh thần Iterative Prompting

Quy trình:

- AI sinh lời giải đầu tiên.
- Người dùng đánh giá nhược điểm.
- Người dùng bổ sung yêu cầu kỹ thuật cụ thể.
- AI tạo ra phiên bản tối ưu hơn.

Đây chính là kỹ thuật Prompt lặp trong phát triển phần mềm.

---

# Phân tích nhược điểm của phương án A

### Prompt A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

---

## Nhược điểm

Prompt quá mơ hồ.

AI không biết:

- Thuật toán hiện tại đang có độ phức tạp bao nhiêu.
- Cần đạt độ phức tạp nào.
- Có được thay đổi chữ ký hàm hay không.
- Nên dùng Dynamic Programming hay kỹ thuật khác.

Do đó AI có thể:

- Dùng vòng lặp thông thường.
- Dùng cache tạm thời.
- Dùng công thức Binet.
- Dùng thuật toán Matrix Exponentiation.
- Hoặc tối ưu không đúng kỳ vọng.

### Rủi ro

Kết quả tạo ra có thể:

- Không đạt O(N).
- Thay đổi kiểu dữ liệu.
- Không đúng yêu cầu của bài toán.

**=> Prompt thiếu tính định hướng kỹ thuật.**

---

# Phân tích nhược điểm của phương án C

### Prompt C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

---

## Nhược điểm

Prompt tập trung vào:

```text
Java Stream API
```

và

```text
Parallel Processing
```

thay vì giải quyết nguyên nhân gốc rễ.

---

## Sai hướng tối ưu

Vấn đề của thuật toán ban đầu là:

```text
Đệ quy sinh ra số lượng lời gọi hàm khổng lồ
```

Đây là bài toán về:

```text
Algorithm Complexity
```

không phải:

```text
CPU Parallelism
```

---

## Parallel Stream không giải quyết được vấn đề

Ngay cả khi chạy song song:

```java
fib(n - 1)
fib(n - 2)
```

vẫn bị tính toán lặp lại rất nhiều lần.

Ví dụ:

```text
fib(48)
fib(47)
```

đều tiếp tục tính lại:

```text
fib(46)
fib(45)
...
```

Do đó độ phức tạp vẫn tăng theo cấp số nhân.

---

## Có thể còn làm chậm hơn

Parallel Stream còn tạo thêm:

- Thread management overhead.
- Context switching.
- Chi phí đồng bộ.

Với Fibonacci đệ quy, việc song song hóa thường không hiệu quả bằng việc thay đổi thuật toán sang Dynamic Programming.

**=> Tối ưu sai lớp vấn đề (optimization at the wrong level).**

---

# Kết luận

**Đáp án đúng: B**

Vì Prompt B:

- Xác định rõ nguyên nhân gây chậm.
- Chỉ định chính xác kỹ thuật cần dùng (Dynamic Programming).
- Đưa ra mục tiêu độ phức tạp cụ thể (O(N)).
- Giữ nguyên các ràng buộc kỹ thuật quan trọng.
- Thể hiện đúng quy trình Iterative Prompting để cải thiện kết quả AI ở vòng lặp tiếp theo.

Trong khi đó:

- **A** quá chung chung, thiếu thông số kỹ thuật.
- **C** tập trung vào Stream/Parallelism thay vì giải quyết nguyên nhân gốc rễ là độ phức tạp thuật toán.