# Bài 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

### Mã nguồn gốc

```java
public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;

        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}
```

## 1.1 Tên biến không rõ nghĩa

Các tên biến:

```text
calc
list
a
total
```

không thể hiện rõ mục đích nghiệp vụ.

Ví dụ:

```java
public double calc(...)
```

người đọc không biết:

```text
calc cái gì?

Tính doanh thu?

Tính dư nợ?

Tính số dư?
```

Theo Clean Code nên đổi thành:

```java
calculateBranchBalance(...)
```

## 1.2 If-Else lồng nhau quá sâu

Độ sâu lồng nhau:

```text
if(list)

 └─ if(account)

      └─ if(branch)

           └─ if(activeOnly)

                └─ if(status)

                     └─ if(balance)
```

Đây là dấu hiệu:

```text
Arrow Code
```

làm:

* Khó đọc
* Khó debug
* Khó bảo trì

## 1.3 Thiếu Guard Clauses

Thay vì:

```java
if (list != null) {
   ...
}
```

nên:

```java
if (accounts == null) {
    return 0;
}
```

để giảm độ lồng nhau.

## 1.4 Hardcode giá trị nghiệp vụ

```java
"ACTIVE"
```

được hardcode trực tiếp.

Điều này gây:

```text
Khó thay đổi

Dễ typo

Khó tái sử dụng
```

## 1.5 Không sử dụng Stream API

Code đang dùng:

```java
for (...)
```

và nhiều điều kiện lọc.

Java 17 hỗ trợ:

```java
Stream API
```

giúp:

* Ngắn gọn hơn
* Dễ đọc hơn
* Dễ maintain hơn

## 1.6 Không có Logging

Không có:

```java
log.info()

log.warn()

log.error()
```

Khi tính sai số dư:

```text
Không biết đã xử lý bao nhiêu tài khoản

Không biết tổng tiền là bao nhiêu
```

## 1.7 Không phù hợp Spring Boot

Nếu service này chạy trong Spring Boot:

```java
@Transactional(readOnly = true)
```

nên được bổ sung để tối ưu transaction.

# 2. Prompt Vòng 1 - Robustness & Clean Code

## Prompt

> Hãy đóng vai trò là Senior Java Developer.
> Refactor class LedgerBalanceCalculator theo chuẩn Clean Code.
> Yêu cầu:
> 1. Loại bỏ cấu trúc if-else lồng nhau sâu bằng Guard Clauses hoặc Return Early.
> 2. Đổi tên:
>
> ```text
> calc -> calculateBranchBalance
> list -> accounts
> a -> account
> total -> totalBalance
> ```
>
> 3. Không thay đổi nghiệp vụ.
> 4. Giữ Java 17.
>
> Trả về mã nguồn Java hoàn chỉnh và giải thích ngắn gọn.

# 3. Prompt Vòng 2 - Maintainability & OOP

## Prompt

> Tiếp tục cải tiến mã nguồn ở vòng trước.
>
> Yêu cầu:
>
> 1. Sử dụng Java 17 Stream API.
> 2. Tối ưu các điều kiện filter.
> 3. Giảm số dòng code.
> 4. Nếu class hoạt động trong Spring Boot:
>
> ```java
> @Transactional(readOnly = true)
> ```
>
> phải được thêm vào class hoặc method phù hợp.
>
> 5. Không thay đổi kết quả tính toán.
>
> Trả về phiên bản tối ưu hoàn chỉnh.

# 4. Prompt Vòng 3 - Logging & Context Tuning

## Prompt

> Tiếp tục tối ưu phiên bản hiện tại.
> Yêu cầu:
> 1. Tích hợp Lombok:
>
> ```java
> @Slf4j
> ```
>
> 2. Log ở cấp độ INFO:
> * Branch đang xử lý.
> * Số lượng account được duyệt.
> * Tổng số dư tính được.
> 3. Không log dữ liệu nhạy cảm.
> 4. Trả về mã nguồn Production-ready.
>
> Kèm giải thích tại sao logging này hữu ích trong môi trường ngân hàng

# 5. Minh chứng chạy thực tế (Log Chat cuối cùng)

## User

Hãy thực hiện vòng 3 và sinh mã nguồn hoàn chỉnh.

## AI

### LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {
    private static final String ACTIVE_STATUS = "ACTIVE";

    public double calculateBranchBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts found for branch={}", branch);
            return 0;
        }

        long totalAccountsScanned =
                accounts.stream()
                        .filter(account -> account != null)
                        .count();

        double totalBalance =
                accounts.stream()
                        .filter(account -> account != null)
                        .filter(account -> branch.equals(account.getBranch()))
                        .filter(account -> account.getBalance() > 0)
                        .filter(account -> !activeOnly || ACTIVE_STATUS.equals(account.getStatus()))
                        .mapToDouble(Account::getBalance)
                        .sum();

        log.info(
                "Branch={}, scannedAccounts={}, totalBalance={}",
                branch,
                totalAccountsScanned,
                totalBalance
        );
        return totalBalance;
    }
}
```

## Giải thích

### Guard Clauses

Thay:

```java
if(list != null) {
   ...
}
```

bằng:

```java
if(accounts == null || accounts.isEmpty()) {
    return 0;
}
```

giúp giảm nesting

### Stream API

Thay:

```java
for(...)
```

bằng:

```java
stream()

filter()

mapToDouble()

sum()
```

giúp:

```text
Code ngắn hơn

Dễ đọc hơn

Dễ bảo trì hơn
```

### Transactional Read Only

```java
@Transactional(readOnly = true)
```

giúp:

```text
Tối ưu transaction

Giảm chi phí quản lý persistence context
```

### Logging

Log:

```java
log.info(...)
```

cho biết:

```text
Chi nhánh nào đang được xử lý

Bao nhiêu tài khoản đã được duyệt

Tổng số dư cuối cùng
```

Điều này rất hữu ích trong môi trường ngân hàng khi:

* Điều tra chênh lệch số dư.
* Audit hệ thống.
* Theo dõi hiệu năng xử lý.

# 6. Kết luận

Sau 3 vòng Refinement:

### Vòng 1

```text
Guard Clauses

Meaningful Naming

Clean Code
```

### Vòng 2

```text
Java 17 Stream API

@Transactional(readOnly = true)

Maintainability
```

### Vòng 3

```text
@Slf4j

Production Logging

Context-specific Tuning
```

Kết quả cuối cùng là một phiên bản:

* Dễ đọc hơn.
* Dễ mở rộng hơn.
* Chuẩn Spring Boot.
* Có khả năng audit và theo dõi vận hành.
* Phù hợp triển khai trong môi trường ngân hàng doanh nghiệp.
