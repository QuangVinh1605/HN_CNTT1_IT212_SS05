1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
   Mã nguồn ban đầu của AccountService chứa những lỗ hổng cực kỳ nguy hiểm, có thể làm sập hệ thống hoặc gây thất thoát tài sản nghiêm trọng:

Vấn đề Transaction (Tính nguyên tử - Atomicity): Hàm này hoàn toàn thiếu annotation @Transactional. Nếu dòng code accountRepository.save(from); chạy thành công (trừ tiền tài khoản A), nhưng hệ thống bị sập hoặc mất kết nối database ngay trước khi kịp chạy accountRepository.save(to); (cộng tiền tài khoản B), số tiền chuyển sẽ "bốc hơi" khỏi hệ thống. Điều này vi phạm nghiêm trọng tính ACID của cơ sở dữ liệu.

Thiếu Validation dữ liệu đầu vào: * Hàm không kiểm tra số tiền amount. Nếu amount <= 0, tài khoản gửi sẽ được cộng thêm tiền và tài khoản nhận lại bị trừ tiền (bị lợi dụng để hack tiền).

Không kiểm tra số dư (balance) của tài khoản gửi xem có đủ để thực hiện giao dịch hay không, dẫn đến rủi ro tài khoản bị âm tiền bất hợp pháp.

Bắt Exception và xử lý Null kém: Sử dụng .orElse(null) khiến biến from và to có nguy cơ bị null. Khi gọi from.getBalance(), hệ thống chắc chắn sẽ ném ra lỗi NullPointerException (NPE), gây crash ứng dụng mà không có thông báo lỗi tường minh cho client.

Thiếu Logging chuyên nghiệp: Hệ thống hoàn toàn "mù" thông tin khi chạy. Khi xảy ra lỗi hoặc khi giao dịch thành công, không có bất kỳ dòng log nào ghi lại mã tài khoản, số tiền hay log vết lỗi để phục vụ việc kiểm toán (Audit) và điều tra (Debug).

2. Chuỗi Prompt cải tiến đầu ra (3 vòng liên tiếp)
   💬 Vòng 1: Robustness (Nâng cao tính bền vững)
   "Bạn là một Senior Java Developer. Hãy cải tiến hàm transfer trong lớp AccountService dưới đây bằng cách tập trung vào tính Robustness. Hãy thêm bước kiểm tra xem tài khoản fromAccountId và toAccountId có tồn tại không; nếu không, hãy ném ra AccountNotFoundException. Đồng thời, kiểm tra nếu số tiền amount <= 0 hoặc số dư của tài khoản gửi không đủ, hãy ném ra InsufficientBalanceException hoặc InvalidAmountException. Hãy định nghĩa nhanh các Custom Exception này bằng cách kế thừa RuntimeException."

💬 Vòng 2: Maintainability & Clean Code (Dễ bảo trì)
"Tiếp tục cải tiến đoạn code ở Vòng 1. Hãy tích hợp framework Spring Boot bằng cách thêm @Transactional vào phương thức để đảm bảo tính toàn vẹn dữ liệu (ACID), tự động rollback nếu xảy ra bất kỳ exception nào. Sử dụng Lombok (@RequiredArgsConstructor) để inject repository thay vì khai báo thủ công, và tích hợp @Slf4j để log thông tin rõ ràng trước và sau khi thực hiện giao dịch, cũng như log lỗi chi tiết khi có exception xảy ra."

💬 Vòng 3: Context-specific Tuning (Tối ưu ngữ cảnh & Viết Test)
"Đây là vòng cuối cùng. Hãy chỉnh sửa kiểu trả về của hàm transfer từ void thành một đối tượng TransactionResult chứa các thông tin: success (boolean), message (String), và transactionId (String). Sau đó, hãy viết một lớp kiểm thử JUnit 5 (AccountServiceTest) sử dụng Mockito để test riêng trường hợp: Chuyển tiền thất bại do tài khoản gửi không đủ số dư, đảm bảo hệ thống ném ra đúng exception và rollback."

Dưới đây là lời giải hoàn chỉnh cho bài tập về nhà theo đúng cấu trúc và các yêu cầu đầu ra được đưa ra trong đề bài:

1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
   Mã nguồn ban đầu của AccountService chứa những lỗ hổng cực kỳ nguy hiểm, có thể làm sập hệ thống hoặc gây thất thoát tài sản nghiêm trọng:

Vấn đề Transaction (Tính nguyên tử - Atomicity): Hàm này hoàn toàn thiếu annotation @Transactional. Nếu dòng code accountRepository.save(from); chạy thành công (trừ tiền tài khoản A), nhưng hệ thống bị sập hoặc mất kết nối database ngay trước khi kịp chạy accountRepository.save(to); (cộng tiền tài khoản B), số tiền chuyển sẽ "bốc hơi" khỏi hệ thống. Điều này vi phạm nghiêm trọng tính ACID của cơ sở dữ liệu.

Thiếu Validation dữ liệu đầu vào: * Hàm không kiểm tra số tiền amount. Nếu amount <= 0, tài khoản gửi sẽ được cộng thêm tiền và tài khoản nhận lại bị trừ tiền (bị lợi dụng để hack tiền).

Không kiểm tra số dư (balance) của tài khoản gửi xem có đủ để thực hiện giao dịch hay không, dẫn đến rủi ro tài khoản bị âm tiền bất hợp pháp.

Bắt Exception và xử lý Null kém: Sử dụng .orElse(null) khiến biến from và to có nguy cơ bị null. Khi gọi from.getBalance(), hệ thống chắc chắn sẽ ném ra lỗi NullPointerException (NPE), gây crash ứng dụng mà không có thông báo lỗi tường minh cho client.

Thiếu Logging chuyên nghiệp: Hệ thống hoàn toàn "mù" thông tin khi chạy. Khi xảy ra lỗi hoặc khi giao dịch thành công, không có bất kỳ dòng log nào ghi lại mã tài khoản, số tiền hay log vết lỗi để phục vụ việc kiểm toán (Audit) và điều tra (Debug).

2. Chuỗi Prompt cải tiến đầu ra (3 vòng liên tiếp)
   💬 Vòng 1: Robustness (Nâng cao tính bền vững)
   "Bạn là một Senior Java Developer. Hãy cải tiến hàm transfer trong lớp AccountService dưới đây bằng cách tập trung vào tính Robustness. Hãy thêm bước kiểm tra xem tài khoản fromAccountId và toAccountId có tồn tại không; nếu không, hãy ném ra AccountNotFoundException. Đồng thời, kiểm tra nếu số tiền amount <= 0 hoặc số dư của tài khoản gửi không đủ, hãy ném ra InsufficientBalanceException hoặc InvalidAmountException. Hãy định nghĩa nhanh các Custom Exception này bằng cách kế thừa RuntimeException."

💬 Vòng 2: Maintainability & Clean Code (Dễ bảo trì)
"Tiếp tục cải tiến đoạn code ở Vòng 1. Hãy tích hợp framework Spring Boot bằng cách thêm @Transactional vào phương thức để đảm bảo tính toàn vẹn dữ liệu (ACID), tự động rollback nếu xảy ra bất kỳ exception nào. Sử dụng Lombok (@RequiredArgsConstructor) để inject repository thay vì khai báo thủ công, và tích hợp @Slf4j để log thông tin rõ ràng trước và sau khi thực hiện giao dịch, cũng như log lỗi chi tiết khi có exception xảy ra."

💬 Vòng 3: Context-specific Tuning (Tối ưu ngữ cảnh & Viết Test)
"Đây là vòng cuối cùng. Hãy chỉnh sửa kiểu trả về của hàm transfer từ void thành một đối tượng TransactionResult chứa các thông tin: success (boolean), message (String), và transactionId (String). Sau đó, hãy viết một lớp kiểm thử JUnit 5 (AccountServiceTest) sử dụng Mockito để test riêng trường hợp: Chuyển tiền thất bại do tài khoản gửi không đủ số dư, đảm bảo hệ thống ném ra đúng exception và rollback."

3. Mã nguồn Java và JUnit Test đã tối ưu (Môi trường Spring Boot):
```java
package com.example.bank.exception;

public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) { super(message); }
}

public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(String message) { super(message); }
}

public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) { super(message); }
}
```
```java
package com.example.bank.dto;

import lombok.Builder;
import lombok.Getter;

@Getter
@Builder
public class TransactionResult {
    private boolean success;
    private String message;
    private String transactionId;
}
```
```java
package com.example.bank.service;

import com.example.bank.dto.TransactionResult;
import com.example.bank.entity.Account;
import com.example.bank.exception.AccountNotFoundException;
import com.example.bank.exception.InsufficientBalanceException;
import com.example.bank.exception.InvalidAmountException;
import com.example.bank.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    /**
     * Thực hiện chuyển tiền bất đồng bộ/đồng bộ an toàn giữa hai tài khoản
     */
    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TxID: {}] Bắt đầu giao dịch chuyển tiền từ Account {} sang Account {} với số tiền: {}", 
                txId, fromAccountId, toAccountId, amount);

        // 1. Validation số tiền giao dịch
        if (amount <= 0) {
            log.error("[TxID: {}] Giao dịch thất bại: Số tiền không hợp lệ ({})", txId, amount);
            throw new InvalidAmountException("Số tiền chuyển phải lớn hơn 0");
        }

        // 2. Kiểm tra sự tồn tại của tài khoản
        Account fromAccount = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.error("[TxID: {}] Không tìm thấy tài khoản gửi ID: {}", txId, fromAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản gửi");
                });

        Account toAccount = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.error("[TxID: {}] Không tìm thấy tài khoản nhận ID: {}", txId, toAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản nhận");
                });

        // 3. Kiểm tra số dư tài khoản nguồn
        if (fromAccount.getBalance() < amount) {
            log.error("[TxID: {}] Tài khoản {} không đủ số dư. Hiện tại: {}, Yêu cầu trừ: {}", 
                    txId, fromAccountId, fromAccount.getBalance(), amount);
            throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch");
        }

        // 4. Thực hiện trừ/cộng tiền an toàn
        fromAccount.setBalance(fromAccount.getBalance() - amount);
        toAccount.setBalance(toAccount.getBalance() + amount);

        // Cập nhật vào cơ sở dữ liệu
        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);

        log.info("[TxID: {}] Giao dịch thành công hoàn toàn.", txId);

        return TransactionResult.builder()
                .success(true)
                .message("Chuyển tiền thành công")
                .transactionId(txId)
                .build();
    }
}
```
```java 
package com.example.bank.service;

import com.example.bank.entity.Account;
import com.example.bank.exception.InsufficientBalanceException;
import com.example.bank.repository.AccountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account fromAccount;
    private Account toAccount;

    @BeforeEach
    void setUp() {
        fromAccount = new Account();
        fromAccount.setId(1L);
        fromAccount.setBalance(500.0); // Số dư chỉ có 500

        toAccount = new Account();
        toAccount.setId(2L);
        toAccount.setBalance(200.0);
    }

    @Test
    @DisplayName("Ném lỗi InsufficientBalanceException khi tài khoản gửi không đủ số dư")
    void transfer_ShouldThrowInsufficientBalanceException_WhenBalanceIsLessThanAmount() {
        // Given (Giả lập môi trường dữ liệu)
        Long fromId = 1L;
        Long toId = 2L;
        double transferAmount = 1000.0; // Yêu cầu chuyển 1000 (Lớn hơn 500)

        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        // When & Then (Thực thi và kiểm tra kết quả)
        assertThrows(InsufficientBalanceException.class, () -> {
            accountService.transfer(fromId, toId, transferAmount);
        });

        // Xác minh không có hàm save nào được gọi nhằm chứng minh tính toàn vẹn (Rollback dữ liệu)
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```