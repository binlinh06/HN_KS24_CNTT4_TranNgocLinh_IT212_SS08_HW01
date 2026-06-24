# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON (100 điểm)

### 1. Phân tích các trường hợp biên khi đọc dữ liệu từ hệ thống cũ
Việc xử lý dữ liệu từ hệ thống Legacy (Core Banking cũ) luôn tiềm ẩn rủi ro "rác dữ liệu" cao do các ràng buộc đầu vào ở hệ thống cũ có thể đã bị lỏng lẻo. Các trường hợp biên cần lưu tâm bao gồm:
- **Thiếu dữ liệu bắt buộc (Missing Fields):** Đối tượng JSON thiếu trường `id` hoặc `transactionDate`, gây lỗi `NullPointerException` hoặc lỗi định dạng khi parse.
- **Dữ liệu sai kiểu (Data Type Mismatch):** Trường `amount` là chuỗi văn bản (ví dụ "abc") thay vì số, hoặc `transactionDate` sai định dạng ISO-8601, khiến `ObjectMapper` không thể tự động mapping.
- **Giá trị không hợp lệ (Logic Validation Error):** Dữ liệu đúng kiểu nhưng sai logic nghiệp vụ: `amount` là số âm hoặc bằng 0, `status` mang các giá trị lạ không nằm trong danh mục "SUCCESS"/"FAILED".
- **Lỗi cú pháp JSON (Malformed JSON):** Chuỗi JSON bị cắt cụt, thiếu dấu đóng ngoặc, gây lỗi `JsonParseException`. Nếu không xử lý khéo, lỗi này sẽ khiến toàn bộ tiến trình import bị ngắt quãng, ảnh hưởng đến việc xử lý các giao dịch khác.

---

### 2. Nội dung Prompt tối ưu thiết kế
```text
[Vai trò] Hãy đóng vai trò là một Senior Java Developer chuyên về tích hợp dữ liệu (Data Integration).
[Bối cảnh] Tôi đang xây dựng phân hệ nhập giao dịch từ hệ thống Core Banking cũ của SecureBank. Dữ liệu nhận về là một chuỗi JSON thô, thường xuyên chứa các dòng lỗi biên. Tôi cần bạn viết một class `TransactionParser` để chuẩn hóa dữ liệu này.

[Nhiệm vụ & Quy trình CoT] Hãy thực hiện theo trình tự sau trước khi xuất code:
1. Quy trình suy luận (CoT):
   - Phác thảo thuật toán phân tích chuỗi JSON.
   - Phân tích cách xử lý từng trường hợp lỗi: Dòng thiếu id, amount sai định dạng (chữ), status không hợp lệ, hoặc dữ liệu amount <= 0.
   - Giải thích cách thiết kế cơ chế "Bỏ qua dòng lỗi nhưng ghi log" để không làm sập cả tiến trình.
2. Sinh mã nguồn Java 17:
   - Sử dụng thư viện `Jackson ObjectMapper` của Spring Boot.
   - Định nghĩa `TransactionDTO` là một Java Record với các trường: `String id`, `double amount`, `String status`, `LocalDateTime transactionDate`.
   - Viết phương thức `parse(String json)` trả về `List<TransactionDTO>`.

[Ràng buộc kỹ thuật]
- Kiểm duyệt biên: `amount` > 0, `status` phải là "SUCCESS" hoặc "FAILED", `id` không được null/trống.
- Sử dụng `@Slf4j` để ghi log các lỗi biên chi tiết cho từng dòng bị bỏ qua.
- Code phải sạch, tuân thủ Clean Code.
```

---

### 3. Minh chứng chạy thực tế (Log phản hồi của AI)

Chào bạn, với tư cách là Senior Java Developer, tôi xin đưa ra giải pháp xử lý dữ liệu giao dịch từ hệ thống cũ một cách an toàn và bền bỉ như sau:

#### Phân tích thuật toán và xử lý lỗi (CoT)
1. **Thuật toán:** Chuyển đổi chuỗi JSON thô thành `JsonNode` (cây dữ liệu của Jackson) để kiểm tra từng trường trước khi mapping thành Object, giúp tránh lỗi `JsonMappingException` ném ra cho toàn bộ chuỗi.
2. **Xử lý từng dòng lỗi:** Sử dụng `try-catch` trong vòng lặp `for`. Mỗi `JsonNode` là một đơn vị dữ liệu độc lập. Nếu một dòng thất bại, chúng ta chỉ `log.error`, bỏ qua dòng đó và tiếp tục với dòng tiếp theo.
3. **Cấu hình định dạng:** Sử dụng `JavaTimeModule` của Jackson để tự động nhận diện `LocalDateTime`.

#### Mã nguồn Java hoàn chỉnh

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import lombok.Builder;
import lombok.extern.slf4j.Slf4j;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

// Định nghĩa Java Record
record TransactionDTO(String id, double amount, String status, LocalDateTime transactionDate) {}

@Slf4j
public class TransactionParser {

    private final ObjectMapper objectMapper;

    public TransactionParser() {
        this.objectMapper = new ObjectMapper();
        this.objectMapper.registerModule(new JavaTimeModule());
    }

    public List<TransactionDTO> parse(String jsonInput) {
        List<TransactionDTO> validTransactions = new ArrayList<>();
        try {
            JsonNode rootNode = objectMapper.readTree(jsonInput);
            
            if (rootNode.isArray()) {
                for (JsonNode node : rootNode) {
                    try {
                        TransactionDTO dto = validateAndMap(node);
                        if (dto != null) {
                            validTransactions.add(dto);
                        }
                    } catch (Exception e) {
                        log.error("Dòng giao dịch bị bỏ qua do lỗi nghiệp vụ: {}. Lỗi: {}", node.toString(), e.getMessage());
                    }
                }
            }
        } catch (Exception e) {
            log.error("Cấu trúc JSON bị lỗi định dạng: {}", e.getMessage());
        }
        return validTransactions;
    }

    private TransactionDTO validateAndMap(JsonNode node) {
        // 1. Kiểm tra ID
        String id = node.path("id").asText(null);
        if (id == null || id.isEmpty()) throw new RuntimeException("Thiếu ID giao dịch");

        // 2. Kiểm tra Amount
        double amount = node.path("amount").asDouble(0);
        if (amount <= 0) throw new RuntimeException("Số tiền không hợp lệ: " + amount);

        // 3. Kiểm tra Status
        String status = node.path("status").asText();
        if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
            throw new RuntimeException("Trạng thái không hợp lệ: " + status);
        }

        // 4. Parse Date
        LocalDateTime date = LocalDateTime.parse(node.path("transactionDate").asText());

        return new TransactionDTO(id, amount, status, date);
    }
}
```
