# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi

Prompt thô:

> **"Mã này bị lỗi gì?"**

là một prompt quá chung chung và thiếu thông tin cần thiết, khiến AI dễ bỏ sót lỗi logic của chương trình.

### Nguyên nhân

- **Không có vai trò (Role):** AI không được định hướng đóng vai trò là chuyên gia kiểm thử hoặc Code Auditor nên có thể chỉ kiểm tra cú pháp hoặc cảnh báo phổ biến.
- **Không có ngữ cảnh (Context):** Prompt không mô tả mục đích của hàm là tìm phần tử trùng lặp đầu tiên trong mảng.
- **Không có ca kiểm thử (Test Case):** AI không được cung cấp ví dụ đầu vào cụ thể để quan sát hành vi sai của chương trình.
- **Không có yêu cầu phân tích nguyên nhân gốc rễ:** AI có thể chỉ nhận xét chung chung mà không phát hiện lỗi nằm ở điều kiện của vòng lặp.
- **Không có yêu cầu tối ưu thuật toán:** AI có thể chỉ sửa chỉ số vòng lặp (`j = i + 1`) mà không cải thiện hiệu năng.

Trong đoạn mã trên, chương trình **không có lỗi cú pháp**, **không sinh lỗi khi biên dịch** và **không phát sinh Exception khi chạy**, vì vậy nếu prompt không đủ rõ ràng thì AI rất dễ bỏ sót lỗi logic.

Lỗi thực sự là:

```java
for (int j = i; j < arr.length; j++)
```

Do `j` bắt đầu từ `i`, nên ngay lần lặp đầu tiên:

```java
arr[i] == arr[j]
```

sẽ luôn là:

```java
arr[i] == arr[i]
```

điều này luôn đúng.

Vì vậy hàm sẽ luôn trả về:

```java
arr[0]
```

ngay ở lần lặp đầu tiên, kể cả khi mảng hoàn toàn **không có phần tử trùng lặp**.

Ví dụ:

```java
{1, 2, 3, 4}
```

Kết quả đúng phải là:

```text
null
```

Nhưng chương trình lại trả về:

```text
1
```

đây là lỗi logic (Logical Error).

---

# 2. Prompt tối ưu mới

```text
Hãy đóng vai trò là một Code Auditor và Java Performance Expert.

Nhiệm vụ của bạn là phân tích đoạn mã Java dưới đây để tìm lỗi logic, giải thích nguyên nhân gốc rễ và đề xuất cách sửa tối ưu.

### Mã nguồn:

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}
```

### Ca kiểm thử

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong muốn:

```text
null
```

Nhưng chương trình lại trả về:

```text
1
```

### Yêu cầu

1. Giải thích vì sao chương trình cho kết quả sai.
2. Phân tích nguyên nhân gốc rễ (Root Cause).
3. Chỉ ra dòng mã gây lỗi.
4. Đánh giá độ phức tạp thuật toán hiện tại.
5. Viết lại thuật toán sử dụng HashSet để giảm độ phức tạp từ O(N²) xuống O(N).
6. Giữ nguyên chữ ký phương thức:

```java
public static Integer findDuplicate(int[] arr)
```

7. Trả về mã nguồn Java hoàn chỉnh trong khối code Markdown và giải thích ngắn bằng tiếng Việt.
```

---

# 3. Mã nguồn Java đã sửa sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> visited = new HashSet<>();

        for (int value : arr) {
            if (visited.contains(value)) {
                return value;
            }
            visited.add(value);
        }

        return null;
    }
}
```

---

# Giải thích

## Nguyên nhân lỗi

Ở phiên bản ban đầu:

```java
for (int j = i; j < arr.length; j++)
```

`j` bắt đầu bằng `i`, nên phép so sánh đầu tiên luôn là:

```java
arr[i] == arr[i]
```

điều này luôn đúng.

Do đó chương trình trả về ngay phần tử đầu tiên của mảng mà không thực sự kiểm tra xem có phần tử trùng lặp hay không.

---

## Cách sửa

Thay vì sử dụng hai vòng lặp lồng nhau, ta sử dụng `HashSet`.

Ý tưởng:

- Nếu phần tử chưa xuất hiện thì thêm vào `HashSet`.
- Nếu phần tử đã tồn tại trong `HashSet` thì đó chính là phần tử trùng lặp đầu tiên và trả về ngay.

---

## Độ phức tạp

| Thuật toán | Độ phức tạp |
|------------|------------|
| Hai vòng lặp lồng nhau | **O(N²)** |
| Sử dụng `HashSet` | **O(N)** |

Việc sử dụng `HashSet` giúp giảm đáng kể thời gian thực thi đối với các mảng có kích thước lớn, đồng thời mã nguồn ngắn gọn, dễ đọc và dễ bảo trì hơn.