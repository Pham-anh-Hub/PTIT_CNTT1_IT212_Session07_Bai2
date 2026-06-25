

#       BÀI TẬP 2

## 1. Prompt đã tối ưu theo cấu trúc 5 thành phần

````
 1. Vai trò
Bạn là một Java Debugger chuyên nghiệp, có kinh nghiệm xử lý lỗi runtime trong Java 17 và các dự án Spring Boot.

 2. Bối cảnh
Tôi đang chạy thử nghiệm lớp PaymentProcessor trong dự án Spring Boot. Chương trình bị dừng do lỗi NullPointerException khi xử lý thanh toán theo loại tiền tệ.

3. Mã nguồn gây lỗi
   import java.util.Map;
   
   public class PaymentProcessor {
   
       private Map<String, Double> exchangeRates; // Chưa được khởi tạo, giá trị null
   
       public double processPayment(String currency, double amount) {
           double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
           return amount * rate;
       }
   }

````

### 4. Stack Trace thực tế

```
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)
```

### 5. Yêu cầu và ràng buộc đầu ra

Hãy thực hiện các yêu cầu sau:

1. Phân tích Stack Trace và xác định chính xác dòng mã gây lỗi.
2. Giải thích Root Cause của lỗi NullPointerException.
3. Sửa lỗi theo cách an toàn bằng ConcurrentHashMap.
4. Không được làm mất tính bao đóng (Encapsulation) của OOP:

    * Không khai báo exchangeRates là public.
    * Không cho phép bên ngoài truy cập hoặc thay thế trực tiếp Map.
5. Bổ sung kiểm tra dữ liệu đầu vào:

    * currency không được null hoặc rỗng.
    * amount phải lớn hơn 0.
    * Nếu không tìm thấy tỷ giá của currency thì phải báo lỗi rõ ràng.
6. Trả về:

    * Phân tích lỗi.
    * Mã Java hoàn chỉnh đã sửa.
    * Giải thích ngắn gọn từng thay đổi quan trọng.

````

 2. Mã Java hoàn chỉnh đã sửa và giải thích lỗi

```
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Giữ private để bảo vệ tính bao đóng của đối tượng.
    // ConcurrentHashMap hỗ trợ truy cập an toàn khi có nhiều luồng.
    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public PaymentProcessor() {
        // Có thể nạp tỷ giá mặc định khi khởi tạo đối tượng.
        exchangeRates.put("USD", 1.0);
        exchangeRates.put("VND", 25_000.0);
        exchangeRates.put("EUR", 0.92);
    }

    /**
     * Thêm hoặc cập nhật tỷ giá.
     * Không trả Map ra bên ngoài, tránh việc bên ngoài sửa trực tiếp dữ liệu nội bộ.
     */
    public void updateExchangeRate(String currency, double rate) {
        validateCurrency(currency);

        if (rate <= 0) {
            throw new IllegalArgumentException("Tỷ giá phải lớn hơn 0.");
        }

        exchangeRates.put(currency.toUpperCase(), rate);
    }

    /**
     * Xử lý thanh toán theo loại tiền tệ.
     */
    public double processPayment(String currency, double amount) {
        validateCurrency(currency);

        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền thanh toán phải lớn hơn 0.");
        }

        String normalizedCurrency = currency.toUpperCase();

        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                "Không tìm thấy tỷ giá cho loại tiền tệ: " + normalizedCurrency
            );
        }

        return amount * rate;
    }

    private void validateCurrency(String currency) {
        if (Objects.isNull(currency) || currency.isBlank()) {
            throw new IllegalArgumentException("Mã tiền tệ không được null hoặc rỗng.");
        }
    }
}
````

### Giải thích lỗi do AI cần sinh ra

* Lỗi xảy ra tại dòng:

```
double rate = exchangeRates.get(currency);
```

* Theo Stack Trace:

```
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
```

Điều này cho biết biến `exchangeRates` chưa được khởi tạo. Khi một thuộc tính kiểu đối tượng không được gán giá trị, Java mặc định gán `null`.

* Vì `exchangeRates` là `null`

sẽ gây ra `NullPointerException`.

* Cách sửa là khởi tạo Map ngay khi khai báo:

```
private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();
```

* `ConcurrentHashMap` phù hợp hơn `HashMap` trong bối cảnh ứng dụng Spring Boot vì nhiều request có thể truy cập `PaymentProcessor` đồng thời.

* Thuộc tính vẫn là `private final`, do đó mã bên ngoài không thể thay thế trực tiếp `exchangeRates`. Việc cập nhật tỷ giá chỉ được thực hiện qua phương thức `updateExchangeRate()`, giúp duy trì tính bao đóng của OOP.
