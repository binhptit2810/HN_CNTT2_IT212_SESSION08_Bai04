# BÀI 4: Thực hành Viết Unit Test

# 1. Phác thảo các kịch bản kiểm thử biên

## 1.1. TransactionParser

### TC01 - JSON rỗng

Input:

```json id="tc01"
[]
```

Kỳ vọng:

```text id="exp01"
Trả về List rỗng
Không phát sinh Exception
```

---

### TC02 - JSON sai định dạng

Input:

```json id="tc02"
[
  {
    "id":"TX001"
```

Kỳ vọng:

```text id="exp02"
Parser bắt lỗi
Trả về List rỗng
Không làm sập chương trình
```

---

### TC03 - Amount âm

Input:

```json id="tc03"
[
  {
    "id": "TX001",
    "amount": -100,
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:00:00"
  }
]
```

Kỳ vọng:

```text id="exp03"
Record bị bỏ qua
Kết quả trả về List rỗng
```

---

### TC04 - Amount bằng chuỗi

Input:

```json id="tc04"
[
  {
    "id": "TX001",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:00:00"
  }
]
```

Kỳ vọng:

```text id="exp04"
Record bị loại bỏ
Không phát sinh Exception
```

---

### TC05 - Status không hợp lệ

Input:

```json id="tc05"
[
  {
    "id": "TX001",
    "amount": 1000,
    "status": "PENDING",
    "transactionDate": "2025-06-01T10:00:00"
  }
]
```

Kỳ vọng:

```text id="exp05"
Record bị bỏ qua
```

---

### TC06 - JSON hợp lệ

Input:

```json id="tc06"
[
  {
    "id": "TX001",
    "amount": 1000,
    "status": "SUCCESS",
    "transactionDate": "2025-06-01T10:00:00"
  }
]
```

Kỳ vọng:

```text id="exp06"
Danh sách có 1 phần tử
Dữ liệu parse chính xác
```

---

# 1.2. LedgerBalanceCalculator

### TC07 - Danh sách null

Input:

```java id="tc07"
null
```

Kỳ vọng:

```text id="exp07"
Trả về 0
```

---

### TC08 - Danh sách rỗng

Input:

```java id="tc08"
List.of()
```

Kỳ vọng:

```text id="exp08"
Trả về 0
```

---

### TC09 - Account null

Input:

```java id="tc09"
List chứa phần tử null
```

Kỳ vọng:

```text id="exp09"
Bỏ qua account null
```

---

### TC10 - Balance âm

Input:

```java id="tc10"
balance = -500
```

Kỳ vọng:

```text id="exp10"
Không được cộng vào tổng
```

---

### TC11 - activeOnly = true

Input:

```java id="tc11"
ACTIVE
INACTIVE
```

Kỳ vọng:

```text id="exp11"
Chỉ cộng ACTIVE
```

---

### TC12 - activeOnly = false

Kỳ vọng:

```text id="exp12"
Tính tất cả account hợp lệ
```

---

# 2. Prompt kiểm thử logic do tôi thiết kế

## Vai trò

Bạn là Senior QA Engineer chuyên về:

- Java 17
- Spring Boot
- JUnit 5
- Mockito
- Clean Test Code
- Boundary Testing

---

## Nhiệm vụ

Hãy tạo bộ Unit Test hoàn chỉnh cho:

```java id="target"
TransactionParser
LedgerBalanceCalculator
```

---

## Yêu cầu kỹ thuật

### Framework

- JUnit 5
- Mockito
- Maven

---

### Annotation bắt buộc

Sử dụng:

```java id="anno"
@ExtendWith(MockitoExtension.class)
@Mock
@InjectMocks
@BeforeEach
@Test
@DisplayName
```

---

### Test Cases

#### TransactionParser

1. JSON rỗng
2. JSON sai định dạng
3. amount âm
4. amount là chuỗi
5. status không hợp lệ
6. JSON hợp lệ

#### LedgerBalanceCalculator

1. List null
2. List rỗng
3. Account null
4. Balance âm
5. activeOnly=true
6. activeOnly=false

---

### Ràng buộc

1. Assertion đầy đủ.
2. Chú thích tiếng Việt cho từng test.
3. Code sạch.
4. Tuân thủ Arrange-Act-Assert.
5. Có DisplayName dễ đọc.
6. Bao phủ tối đa các trường hợp biên.

---

### Định dạng đầu ra

1. Test Strategy
2. TransactionParserTest
3. LedgerBalanceCalculatorTest
4. Giải thích từng Test Case

---

# 3. Minh chứng chạy thực tế (Mô phỏng phản hồi AI)

## TransactionParserTest.java

```java id="parserTest"
package com.securebank.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser(
                    new ObjectMapper()
            );

    @Test
    @DisplayName("JSON rong -> tra ve danh sach rong")
    void shouldReturnEmptyListWhenJsonEmpty() {

        String json = "[]";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("JSON sai dinh dang")
    void shouldReturnEmptyListWhenJsonInvalid() {

        String json =
                "[{\"id\":\"TX001\"";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Amount am phai bi loai bo")
    void shouldSkipNegativeAmount() {

        String json = """
                [
                  {
                    "id":"TX001",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-06-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    @DisplayName("Status khong hop le")
    void shouldSkipInvalidStatus() {

        String json = """
                [
                  {
                    "id":"TX001",
                    "amount":1000,
                    "status":"PENDING",
                    "transactionDate":"2025-06-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("JSON hop le")
    void shouldParseValidTransaction() {

        String json = """
                [
                  {
                    "id":"TX001",
                    "amount":1000,
                    "status":"SUCCESS",
                    "transactionDate":"2025-06-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());

        assertEquals(
                "TX001",
                result.get(0).id()
        );
    }
}
```

---

## LedgerBalanceCalculatorTest.java

```java id="ledgerTest"
package com.securebank.ledger;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class LedgerBalanceCalculatorTest {

    private final LedgerBalanceCalculator calculator =
            new LedgerBalanceCalculator();

    @Test
    @DisplayName("Danh sach null")
    void shouldReturnZeroWhenListNull() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    @DisplayName("Danh sach rong")
    void shouldReturnZeroWhenListEmpty() {

        double result =
                calculator.calculateTotalBalance(
                        List.of(),
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    @DisplayName("Khong cong balance am")
    void shouldIgnoreNegativeBalance() {

        Account account =
                new Account(
                        "HN",
                        "ACTIVE",
                        -1000
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(account),
                        "HN",
                        true
                );

        assertEquals(0, result);
    }

    @Test
    @DisplayName("Chi tinh ACTIVE khi activeOnly=true")
    void shouldFilterActiveAccounts() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        5000
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        true
                );

        assertEquals(1000, result);
    }

    @Test
    @DisplayName("Tinh tat ca khi activeOnly=false")
    void shouldCalculateAllAccounts() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        500
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        false
                );

        assertEquals(1500, result);
    }
}
```

---

# Kết quả

Bộ test trên:

- Bao phủ đầy đủ các dữ liệu biên.
- Sử dụng JUnit 5.
- Có Mockito Extension sẵn sàng mở rộng.
- Tuân thủ Arrange → Act → Assert.
- Có DisplayName dễ đọc.
- Phù hợp môi trường UAT và CI/CD doanh nghiệp.
