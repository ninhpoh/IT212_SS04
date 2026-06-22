# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế Prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# Giải thích vì sao chọn phương án B

Phương án B là prompt tối ưu nhất vì chứa đầy đủ **5 thành phần quan trọng của một Prompt chất lượng**, giúp AI hiểu chính xác yêu cầu và giảm nguy cơ tạo ra kết quả sai.

| Thành phần | Có trong Prompt B | Phân tích |
|------------|-------------------|-----------|
| **1. Vai trò (Role)** | ✅ Có | "Hãy đóng vai trò là một Java Senior Developer." Điều này giúp AI trả lời theo góc nhìn của một lập trình viên nhiều kinh nghiệm, ưu tiên Clean Code và Best Practices. |
| **2. Mục tiêu (Task)** | ✅ Có | Yêu cầu rất rõ: tái cấu trúc (refactor) logic if-else lồng nhau thành **Guard Clauses (Return sớm)**. AI biết chính xác phải làm gì. |
| **3. Ngữ cảnh (Context)** | ✅ Có | Chỉ rõ class cần refactor là **DiscountService** và mục đích là xử lý logic rẽ nhánh phức tạp. Điều này giúp AI hiểu đúng bối cảnh. |
| **4. Ràng buộc (Constraints)** | ✅ Có | Giữ nguyên logic nghiệp vụ, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Đây là phần rất quan trọng để tránh AI làm sai yêu cầu. |
| **5. Định dạng đầu ra (Output Format)** | ✅ Có | Yêu cầu trả về mã Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt. Người dùng nhận được kết quả đúng nhu cầu ngay mà không cần yêu cầu thêm. |

---

# Vì sao Prompt B là lựa chọn tối ưu

Prompt B có mức độ cụ thể rất cao nên AI sẽ:

- Hiểu đúng nhiệm vụ cần thực hiện.
- Không tự ý thay đổi logic tính chiết khấu.
- Áp dụng đúng kỹ thuật **Guard Clauses (Return sớm)**.
- Sinh mã nguồn theo chuẩn **Clean Code**.
- Giữ nguyên khả năng hoạt động của chương trình.
- Có giải thích giúp người đọc hiểu quá trình refactor.

Đây là cách thiết kế prompt chuyên nghiệp, đầy đủ và rõ ràng.

---

# Phân tích loại trừ các phương án còn lại

## Phương án A

**Prompt:**

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

Prompt này quá ngắn và quá chung chung.

Không có:

- Vai trò
- Mục tiêu cụ thể
- Ngữ cảnh
- Ràng buộc
- Định dạng đầu ra

Do đó AI có thể:

- Đổi tên biến.
- Chia nhỏ thành nhiều hàm.
- Dùng switch.
- Dùng Strategy Pattern.
- Hoặc chỉ format lại code.

Trong khi đề bài yêu cầu phải chuyển sang **Guard Clauses**, AI hoàn toàn có thể không thực hiện đúng.

Ngoài ra AI cũng có thể vô tình làm thay đổi logic nghiệp vụ.

**=> Không đáp ứng yêu cầu bài toán.**

---

## Phương án C

**Prompt:**

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

Prompt này yêu cầu sử dụng **Java Stream API**.

Tuy nhiên:

- Stream API được thiết kế để xử lý tập dữ liệu (Collection).
- Logic của `DiscountService` chỉ là các điều kiện if-else.
- Việc ép sử dụng Stream sẽ làm code phức tạp và khó đọc.

Ngoài ra:

- Không yêu cầu giữ nguyên nghiệp vụ.
- Không yêu cầu sử dụng Guard Clauses.
- Không có ràng buộc về Java version.
- Không yêu cầu định dạng đầu ra.

Nguy hiểm hơn, AI có thể cố gắng biến đổi toàn bộ thuật toán sang Stream dẫn đến:

- Code khó hiểu hơn.
- Giảm khả năng bảo trì.
- Có nguy cơ phát sinh lỗi logic.

**=> Không phù hợp với mục tiêu refactor Clean Code.**

---

# Kết luận

Trong ba phương án, **Prompt B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ **5 thành phần của một Prompt hiệu quả**:

1. **Vai trò (Role)**
    - Java Senior Developer

2. **Mục tiêu (Task)**
    - Refactor logic if-else lồng nhau thành Guard Clauses

3. **Ngữ cảnh (Context)**
    - Class `DiscountService` với logic rẽ nhánh phức tạp

4. **Ràng buộc (Constraints)**
    - Giữ nguyên nghiệp vụ
    - Không đổi kiểu dữ liệu
    - Sử dụng Java 11

5. **Định dạng đầu ra (Output Format)**
    - Mã Java hoàn chỉnh
    - Kèm giải thích bằng tiếng Việt

Nhờ có đầy đủ các thành phần trên, Prompt B giúp AI tạo ra kết quả chính xác, nhất quán, dễ bảo trì và đúng yêu cầu của bài toán.