## Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

### 1. Mega-Prompt đã sử dụng

```markdown
Đóng vai Senior QA Automation Engineer và Java Developer.
Nhiệm vụ: Sinh bộ dữ liệu giả lập (Mock Data) và viết class Unit Test cho phương thức `login(String username, String password)` của class `UserAuthentication`.
Ngữ cảnh: Hệ thống không có sẵn Database để test, cần sử dụng Mock Data. Bạn hãy tự giả định các kết quả trả về hoặc ngoại lệ (Exception) của hàm `login` cho phù hợp với từng kịch bản.
Ràng buộc:
1. Sinh một mảng Mock Data chuẩn JSON bao gồm 5 object đại diện cho 5 kịch bản sau: 
   - (1) Đăng nhập thành công (Thông tin đúng).
   - (2) Sai mật khẩu.
   - (3) Tài khoản bị khóa.
   - (4) Tên đăng nhập chứa mã độc SQL Injection (vd: ' OR 1=1 --).
   - (5) Mật khẩu rỗng.
2. Viết class test bằng framework JUnit 5 (Java). Có thể dùng ParameterizedTest hoặc viết 5 test method riêng biệt đọc dữ liệu từ kịch bản tương ứng.
Định dạng đầu ra: Cung cấp chính xác 2 khối code block. Khối đầu tiên là định dạng JSON chứa Mock Data. Khối thứ hai là định dạng Java chứa mã nguồn JUnit 5. Không kèm theo bất kỳ văn bản giải thích nào khác.


[
  {
    "scenario": "Valid credentials",
    "username": "john_doe",
    "password": "securePassword123!",
    "expectedResult": "SUCCESS"
  },
  {
    "scenario": "Invalid password",
    "username": "john_doe",
    "password": "wrongPassword",
    "expectedResult": "INVALID_CREDENTIALS"
  },
  {
    "scenario": "Locked account",
    "username": "locked_user",
    "password": "securePassword123!",
    "expectedResult": "ACCOUNT_LOCKED"
  },
  {
    "scenario": "SQL Injection attempt",
    "username": "admin' OR 1=1 --",
    "password": "anyPassword",
    "expectedResult": "INVALID_INPUT"
  },
  {
    "scenario": "Empty password",
    "username": "john_doe",
    "password": "",
    "expectedResult": "EMPTY_PASSWORD"
  }
]

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class UserAuthenticationTest {

    private UserAuthentication auth;

    @BeforeEach
    void setUp() {
        // Giả định khởi tạo class UserAuthentication
        auth = new UserAuthentication();
    }

    @Test
    @DisplayName("Kịch bản 1: Đăng nhập với thông tin đúng")
    void testLogin_ValidCredentials_ReturnsSuccess() {
        String result = auth.login("john_doe", "securePassword123!");
        assertEquals("SUCCESS", result);
    }

    @Test
    @DisplayName("Kịch bản 2: Đăng nhập với mật khẩu sai")
    void testLogin_InvalidPassword_ThrowsExceptionOrReturnsError() {
        String result = auth.login("john_doe", "wrongPassword");
        assertEquals("INVALID_CREDENTIALS", result);
    }

    @Test
    @DisplayName("Kịch bản 3: Đăng nhập vào tài khoản đã bị khóa")
    void testLogin_LockedAccount_ReturnsLockedStatus() {
        String result = auth.login("locked_user", "securePassword123!");
        assertEquals("ACCOUNT_LOCKED", result);
    }

    @Test
    @DisplayName("Kịch bản 4: Đăng nhập chứa mã độc SQL Injection")
    void testLogin_SqlInjectionAttempt_ReturnsInvalidInput() {
        // Giả định hàm login có filter kiểm tra ký tự đặc biệt
        String result = auth.login("admin' OR 1=1 --", "anyPassword");
        assertEquals("INVALID_INPUT", result);
    }

    @Test
    @DisplayName("Kịch bản 5: Đăng nhập với mật khẩu rỗng")
    void testLogin_EmptyPassword_ReturnsEmptyPasswordError() {
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            auth.login("john_doe", "");
        });
        assertEquals("Password cannot be empty", exception.getMessage());
    }
}