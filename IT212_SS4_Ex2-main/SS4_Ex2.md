# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Nội dung Prompt sau khi tối ưu

**Prompt:**
> **[Role]** Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java (Senior Java Debugger).
> **[Goal]** Nhiệm vụ của bạn là phân tích dấu vết lỗi (Stack Trace) và sửa lỗi sập chương trình cho lớp `UserManager` của tôi.
> **[Context]** Dưới đây là mã nguồn gây lỗi và Stack Trace tôi nhận được trên Console:
> - Mã nguồn: 
> `public class UserManager { private List<String> users; public void addUser(String user) { users.add(user); } }`
> - Stack Trace: 
> `Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null at UserManager.addUser(UserManager.java:7)`
> **[Constraint]** Bạn bắt buộc phải:
> 1. Giải thích rõ nguyên nhân gốc rễ (Root Cause) của lỗi này một cách dễ hiểu.
> 2. Cung cấp mã nguồn sửa lỗi bằng cách khởi tạo danh sách bằng `ArrayList` một cách an toàn nhất, tuyệt đối không được phá vỡ tính bao đóng (Encapsulation) của nguyên lý OOP.
> **[Format]** Trình bày kết quả dưới dạng văn bản giải thích nguyên nhân, theo sau là khối mã nguồn Java đã được sửa lỗi hoàn chỉnh (code block).

---

### 2. Phản hồi từ AI (Giải thích và Mã nguồn an toàn)

**Giải thích nguyên nhân gốc rễ (Root Cause):**
Lỗi `NullPointerException` xảy ra ở dòng 7 là do biến `users` mới chỉ được **khai báo** kiểu dữ liệu `List<String>` nhưng chưa hề được **khởi tạo** (cấp phát bộ nhớ). Trong Java, các biến đối tượng (Object) nếu không được khởi tạo sẽ mang giá trị mặc định là `null`. Khi bạn gọi phương thức `.add(user)` trên một đối tượng `null`, hệ thống không có vùng nhớ nào để tương tác, dẫn đến ứng dụng bị sập và ném ra ngoại lệ `NullPointerException`.

**Mã nguồn Java hoàn chỉnh và an toàn:**

Để sửa lỗi này mà vẫn bảo toàn tính bao đóng (Encapsulation), chúng ta cần giữ biến `users` ở trạng thái `private` (không cho phép truy cập trực tiếp từ ngoài lớp) và khởi tạo nó bằng `new ArrayList<>()` ngay tại vị trí khai báo hoặc trong Constructor.

```java
import java.util.List;
import java.util.ArrayList;

public class UserManager {
    
    // Sửa lỗi: Khởi tạo sẵn danh sách bằng ArrayList.
    // Giữ access modifier là 'private' để bảo vệ tính bao đóng (Encapsulation) của OOP,
    // ngăn không cho các class khác tự ý ghi đè (overwrite) hoặc can thiệp trực tiếp vào danh sách.
    private List<String> users = new ArrayList<>();
   
    public void addUser(String user) {
        // Tối ưu an toàn: Kiểm tra giá trị đầu vào không bị null hoặc chuỗi rỗng trước khi thêm
        if (user != null && !user.trim().isEmpty()) {
            users.add(user);
        } else {
            System.out.println("Cảnh báo: Không thể thêm người dùng rỗng hoặc null.");
        }
    }
    
    // Nếu cần lấy danh sách từ bên ngoài, nên trả về một bản sao (Unmodifiable List) 
    // để tránh bị sửa đổi ngoài ý muốn, bảo vệ tính toàn vẹn của dữ liệu gốc.
    // public List<String> getUsers() {
    //     return java.util.Collections.unmodifiableList(users);
    // }
}