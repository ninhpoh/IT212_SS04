# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

# 1. Mô tả ý đồ thiết kế quy trình 2 bước

Mục tiêu của quy trình là khai thác AI theo phương pháp **Iterative Prompting** (Prompt lặp), gồm hai giai đoạn:

- **Bước 1:** Yêu cầu AI sinh mã nguồn Java đúng nghiệp vụ (FraudDetector), đảm bảo xử lý đầy đủ các quy tắc phát hiện giao dịch đáng ngờ và các trường hợp dữ liệu biên.
- **Bước 2:** Sau khi có mã nguồn ban đầu, tiếp tục yêu cầu AI đóng vai trò chuyên gia tối ưu thuật toán để phân tích hiệu năng, tìm điểm nghẽn và cải tiến thuật toán nhằm giảm độ phức tạp từ **O(N²)** xuống **O(NlogN)**.

Quy trình này giúp đảm bảo cả **tính đúng đắn của nghiệp vụ** và **hiệu năng của hệ thống** khi xử lý dữ liệu lớn.

---

# 2. Prompt sinh mã nguồn (Bước 1)

```text
Hãy đóng vai trò là một Java Backend Developer có kinh nghiệm phát triển hệ thống FinTech.

Nhiệm vụ của bạn là xây dựng lớp FraudDetector cho ứng dụng SmartCheck.

Yêu cầu nghiệp vụ:

1. Nếu một giao dịch có giá trị lớn hơn 100000000 VND thì đánh dấu là giao dịch đáng ngờ.

2. Nếu có hai giao dịch liên tiếp của cùng cardId xảy ra ở hai địa điểm khác nhau trong khoảng thời gian dưới 10 phút thì cả hai giao dịch đều bị đánh dấu đáng ngờ.

Đầu vào:

List<Transaction> transactions

Trong đó Transaction gồm:

- String transactionId
- String cardId
- double amount
- String location
- LocalDateTime transactionTime

Đầu ra:

List<Transaction> detectFraud(List<Transaction> transactions)

Ràng buộc:

- Sử dụng Java 8.
- Sử dụng LocalDateTime và Duration để tính thời gian.
- Xử lý các trường hợp:
  + transactions == null
  + transactions rỗng
  + location bị null hoặc rỗng
- Không sửa đổi dữ liệu đầu vào.
- Viết mã theo chuẩn Clean Code.
- Trả về mã Java hoàn chỉnh trong khối code Markdown.
- Giải thích ngắn gọn thuật toán sử dụng.
```

---

# 3. Prompt kiểm chứng chéo hiệu năng (Bước 2)

```text
Hãy đóng vai trò là một Java Performance Auditor.

Đây là mã nguồn FraudDetector đã được sinh ở bước trước.

Nhiệm vụ:

1. Phân tích độ phức tạp thuật toán hiện tại.

2. Chỉ ra điểm nghẽn hiệu năng nếu danh sách giao dịch có khoảng 10000 phần tử.

3. Nếu thuật toán đang dùng hai vòng lặp lồng nhau O(N²), hãy giải thích vì sao không phù hợp.

4. Đề xuất thuật toán tối ưu hơn.

Yêu cầu tối ưu:

- Gom nhóm giao dịch theo cardId.
- Sắp xếp mỗi nhóm theo transactionTime.
- Chỉ so sánh các giao dịch liền kề theo thời gian.
- Độ phức tạp mục tiêu khoảng O(NlogN).
- Giữ nguyên nghiệp vụ.
- Không thay đổi chữ ký phương thức detectFraud().
- Trả về mã Java hoàn chỉnh sau khi tối ưu.
- Giải thích sự khác biệt giữa thuật toán cũ và mới.
```

---

# 4. Minh chứng thực tế (Log Chat)

## Lượt chat 1

### User

```text
(Hoàn toàn giống Prompt ở Bước 1)
```

### AI

Đã sinh lớp:

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> result = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return result;
        }

        for (Transaction t : transactions) {

            if (t.getAmount() > 100000000) {
                result.add(t);
            }

        }

        for (int i = 0; i < transactions.size(); i++) {

            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction a = transactions.get(i);
                Transaction b = transactions.get(j);

                if (a.getCardId().equals(b.getCardId())) {

                    Duration d = Duration.between(
                        a.getTransactionTime(),
                        b.getTransactionTime());

                    if (Math.abs(d.toMinutes()) < 10 &&
                        !a.getLocation().equals(b.getLocation())) {

                        result.add(a);
                        result.add(b);

                    }

                }

            }

        }

        return result;

    }

}
```

### Nhận xét

Thuật toán sử dụng hai vòng lặp lồng nhau.

Độ phức tạp:

```text
O(N²)
```

---

## Lượt chat 2

### User

```text
(Hoàn toàn giống Prompt ở Bước 2)
```

### AI

### Phân tích

Thuật toán hiện tại sử dụng:

```text
for (...)
    for (...)
```

để so sánh toàn bộ các giao dịch.

Với:

```text
N = 10000
```

số lần so sánh gần:

```text
10000 × 10000
≈ 100 triệu lần
```

Điều này làm giảm hiệu năng đáng kể.

### Đề xuất

- Gom nhóm theo cardId.
- Sắp xếp theo transactionTime.
- Chỉ kiểm tra các giao dịch liền kề trong từng nhóm.

Độ phức tạp mới:

```text
O(NlogN)
```

---

## Mã nguồn tối ưu

```java
Map<String, List<Transaction>> groups = new HashMap<>();

for (Transaction t : transactions) {
    groups.computeIfAbsent(t.getCardId(), k -> new ArrayList<>())
          .add(t);
}

for (List<Transaction> list : groups.values()) {

    list.sort(Comparator.comparing(Transaction::getTransactionTime));

    for (int i = 1; i < list.size(); i++) {

        Transaction previous = list.get(i - 1);
        Transaction current = list.get(i);

        Duration duration = Duration.between(
                previous.getTransactionTime(),
                current.getTransactionTime());

        if (duration.toMinutes() < 10 &&
            !previous.getLocation().equals(current.getLocation())) {

            // Đánh dấu cả hai giao dịch là đáng ngờ

        }
    }
}
```

### Kết quả

| Thuật toán | Độ phức tạp |
|------------|------------|
| Hai vòng lặp lồng nhau | O(N²) |
| Gom nhóm + Sắp xếp + So sánh lân cận | O(NlogN) |

Thuật toán sau khi tối ưu vẫn giữ nguyên nghiệp vụ nhưng có hiệu năng tốt hơn đáng kể khi xử lý khoảng 10.000 giao dịch hoặc nhiều hơn.