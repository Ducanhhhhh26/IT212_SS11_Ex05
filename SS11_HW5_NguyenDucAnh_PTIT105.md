# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng (What & Why)

**Input (Dữ liệu đầu vào):**
*   `amount` (double): Tổng giá trị đơn hàng bằng VNĐ.
*   `purchaseDate` (LocalDate): Ngày mua hàng để xác định có phải cuối tuần không.
*   `isVip` (boolean): Cờ xác định khách hàng có thẻ hạng VIP hay không.

**Output (Kết quả đầu ra):**
*   `points` (int): Tổng điểm thưởng cuối cùng mà khách hàng nhận được (đã tính qua các điều kiện nhân đôi và cộng dồn).

**Sơ đồ khối luồng xử lý logic:**
```text
[Input] (amount, date, isVip)
   |
   |-- 1. Base Points: Kiểm tra (amount < 100k) ? -> Trả về 0 điểm 
   |                                            : -> (amount / 100k) lấy phần nguyên.
   v
[Base Points = X]
   |
   |-- 2. Weekend Multiplier: Ngày mua là (Thứ 7 OR CN) ? -> X = X * 2 
   |                                                    : -> X giữ nguyên.
   v
[Multiplier Points = Y]
   |
   |-- 3. VIP Bonus: Khách (isVip == true) ? -> Y = Y * 1.2 (Làm tròn xuống)
   |                                       : -> Y giữ nguyên.
   v
[Output: Tổng điểm trả về]
```

## 2. Xây dựng Workflow / Mega-Prompt

```text
Đóng vai AI Solution Architect và Senior Java Developer. 
Nhiệm vụ: Chuyển hóa yêu cầu kinh doanh thô (Business Requirements) thành mã nguồn hoàn chỉnh chuẩn production (Code + Javadoc + Unit Test) cho tính năng "Tính điểm thưởng (Loyalty Points)".

Quy tắc nghiệp vụ:
1. Base Points: Cứ tiêu 100.000 VNĐ -> 1 điểm thưởng (Sử dụng phép chia lấy phần nguyên). Các đơn hàng có giá trị âm hoặc dưới 100k sẽ nhận 0 điểm.
2. Weekend Bonus: Nếu mua vào cuối tuần (Thứ 7, CN) -> Tổng số điểm tính từ bước 1 được nhân đôi.
3. VIP Bonus: Nếu khách hàng là VIP, luôn được cộng thêm 20% vào tổng số điểm (tính sau bước 1 và bước 2). Ép kiểu về int (làm tròn xuống).

Yêu cầu cụ thể:
- BƯỚC 1: Viết class `LoyaltyPointCalculator` bằng Java. Phương thức chính là `calculatePoints(double amount, LocalDate date, boolean isVip)`.
- BƯỚC 2: Thêm Javadoc đầy đủ cho class và phương thức.
- BƯỚC 3: Viết Unit Test bằng JUnit 5 bao phủ các test case: Đơn hàng ngày thường/không VIP, Đơn hàng ngày thường/VIP, Đơn hàng cuối tuần/không VIP, Đơn hàng cuối tuần/VIP và các Edge Cases (Đơn hàng giá trị âm, Đơn hàng dưới 100k).

Định dạng đầu ra:
- Trả về mã nguồn chính trong Block Code số 1 (Java).
- Trả về mã nguồn Unit Test trong Block Code số 2 (Java).
- Không thêm bất kỳ văn bản giải thích ngoài lề nào.
```

## 3. Kiểm chứng thực tế (Text Log giả lập)

*Dưới đây là mô phỏng 100% cuộc trò chuyện Text Log giữa người dùng và công cụ AI thông qua Mega-Prompt ở trên.*

**[User]:** (Gửi Mega-Prompt thiết kế bên trên)

**[AI]:**
```java
import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Calculator for evaluating customer loyalty points based on order amount, purchase date, and VIP status.
 */
public class LoyaltyPointCalculator {

    /**
     * Calculates the loyalty points earned for an order.
     *
     * @param amount       The total order amount in VND.
     * @param purchaseDate The date of purchase.
     * @param isVip        Flag indicating if the customer has a VIP membership.
     * @return             The total accumulated loyalty points.
     */
    public int calculatePoints(double amount, LocalDate purchaseDate, boolean isVip) {
        // Edge case: Negative amount or less than 100,000 VND
        if (amount < 100000) {
            return 0;
        }

        // 1. Calculate base points (1 point per 100,000 VND, discarding remainder)
        int points = (int) (amount / 100000);

        // 2. Weekend multiplier (Double points on Saturday and Sunday)
        DayOfWeek day = purchaseDate.getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
            points *= 2;
        }

        // 3. VIP Bonus (Add 20% to the current points, truncated to integer)
        if (isVip) {
            points = (int) (points * 1.2);
        }

        return points;
    }
}
```

```java
import org.junit.jupiter.api.Test;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.assertEquals;

public class LoyaltyPointCalculatorTest {

    private final LoyaltyPointCalculator calculator = new LoyaltyPointCalculator();
    private final LocalDate weekday = LocalDate.of(2023, 10, 18); // Wednesday
    private final LocalDate weekend = LocalDate.of(2023, 10, 21); // Saturday

    @Test
    void testNormalOrderWeekdayNoVip() {
        // Base: 2 points.
        assertEquals(2, calculator.calculatePoints(250000, weekday, false));
    }

    @Test
    void testNormalOrderWeekdayVip() {
        // Base: 10 points. VIP bonus +20% -> 12 points.
        assertEquals(12, calculator.calculatePoints(1000000, weekday, true)); 
    }

    @Test
    void testWeekendOrderNoVip() {
        // Base: 3 points. Weekend *2 -> 6 points.
        assertEquals(6, calculator.calculatePoints(399000, weekend, false));
    }

    @Test
    void testWeekendOrderVip() {
        // Base: 5 points. Weekend *2 -> 10 points. VIP +20% -> 12 points.
        assertEquals(12, calculator.calculatePoints(550000, weekend, true)); 
    }

    @Test
    void testEdgeCaseNegativeAmount() {
        assertEquals(0, calculator.calculatePoints(-50000, weekday, true));
    }

    @Test
    void testEdgeCaseLessThan100k() {
        assertEquals(0, calculator.calculatePoints(99999, weekend, true));
    }
}
```
