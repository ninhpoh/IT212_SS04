# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Java Debugger (chuyên gia gỡ lỗi Java).

Nhiệm vụ của bạn là phân tích nguyên nhân gây lỗi, giải thích Stack Trace và đề xuất cách sửa an toàn nhất cho đoạn mã dưới đây.

### Mã nguồn Java:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Danh sách chưa được khởi tạo

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
```

### Stack Trace:

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

### Yêu cầu:

1. Giải thích ý nghĩa của Stack Trace.
2. Phân tích nguyên nhân gốc rễ (Root Cause) gây ra lỗi.
3. Chỉ ra dòng mã gây lỗi.
4. Đề xuất cách sửa an toàn nhất bằng cách khởi tạo danh sách với ArrayList.
5. Không làm thay đổi tính bao đóng (Encapsulation) của OOP.
6. Không thay đổi tên lớp, tên phương thức hoặc kiểu dữ liệu.
7. Sử dụng Java 11.
8. Trả về mã nguồn Java hoàn chỉnh nằm trong khối code Markdown và giải thích ngắn gọn bằng tiếng Việt.
```

---

# 2. Mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    // Khởi tạo danh sách ngay khi tạo đối tượng
    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
```

---

# Giải thích

## Nguyên nhân lỗi (Root Cause)

Biến `users` chỉ được khai báo:

```java
private List<String> users;
```

nhưng chưa được khởi tạo bằng một đối tượng cụ thể (`new ArrayList<>()`).

Do đó, giá trị của `users` là `null`.

Khi chương trình thực hiện:

```java
users.add(user);
```

thì Java cố gọi phương thức `add()` trên một đối tượng `null`, dẫn đến phát sinh lỗi:

```text
NullPointerException
```

---

## Ý nghĩa của Stack Trace

```text
Exception in thread "main"
```

Lỗi xảy ra trên luồng chính của chương trình.

```text
java.lang.NullPointerException
```

Kiểu lỗi là `NullPointerException`, tức là truy cập phương thức hoặc thuộc tính của một đối tượng chưa được khởi tạo (`null`).

```text
at UserManager.addUser(UserManager.java:7)
```

Lỗi phát sinh tại dòng 7 trong phương thức `addUser()` của lớp `UserManager`.

```text
at Main.main(Main.java:6)
```

Phương thức `main()` của lớp `Main` đã gọi `addUser()`, từ đó dẫn đến lỗi.

---

## Cách sửa an toàn

Khởi tạo danh sách trong constructor:

```java
public UserManager() {
    this.users = new ArrayList<>();
}
```

Cách này giúp:

- Tránh lỗi `NullPointerException`.
- Đảm bảo mọi đối tượng `UserManager` đều có danh sách hợp lệ.
- Giữ nguyên tính bao đóng (Encapsulation) vì biến `users` vẫn là `private`.
- Phương thức `getUsers()` trả về một bản sao (`new ArrayList<>(users)`) để tránh cho mã bên ngoài sửa trực tiếp dữ liệu nội bộ của lớp.