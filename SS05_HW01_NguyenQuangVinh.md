Đáp án lựa chọn: B

Phương án B là lựa chọn tối ưu nhất vì nó áp dụng đầy đủ tư duy Chain-of-Thought (CoT), đồng thời đáp ứng các nguyên tắc thiết kế Prompt hiệu quả để xử lý một bài toán nghiệp vụ tài chính có độ chính xác cao.

1. Phân tích theo nguyên tắc Chain-of-Thought (CoT)
   Tại sao bài toán này cần CoT?

Bài toán tính thuế TNCN không phải là bài toán cộng trừ đơn giản.

AI phải thực hiện nhiều bước phụ thuộc nhau:

Bước 1: Tính bảo hiểm
Bảo hiểm = Tổng thu nhập × 10.5%
Bước 2: Tính giảm trừ gia cảnh
Giảm trừ bản thân = 11.000.000

Giảm trừ người phụ thuộc
= số người phụ thuộc × 4.400.000
Bước 3: Tính thu nhập tính thuế
Thu nhập tính thuế
=
Tổng thu nhập
-
Bảo hiểm
-
Giảm trừ bản thân
-
Giảm trừ người phụ thuộc
Bước 4: Áp dụng biểu thuế lũy tiến từng phần

Ví dụ:

Thu nhập tính thuế = 20 triệu

Không phải:
20 triệu × 20%

Mà là:

5 triệu đầu × 5%
5 triệu tiếp × 10%
8 triệu tiếp × 15%
2 triệu còn lại × 20%
Bước 5: Cộng tổng thuế

Do có nhiều bước nên nếu prompt không ép AI suy luận tuần tự thì rất dễ:

tính sai ranh giới bậc
tính nhầm thuế toàn phần
bỏ sót giảm trừ
làm tròn sai
2. Phân tích theo cấu trúc 5 thành phần của Prompt
1. Role (Vai trò)

Phương án B:

Hãy đóng vai trò là Java Developer chuyên nghiệp
kiêm chuyên gia tài chính

=> AI hiểu rõ:

nghiệp vụ thuế
lập trình Java

Trong khi A và C không cung cấp đủ ngữ cảnh.

2. Task (Nhiệm vụ)

B mô tả rất rõ:

Viết class Java tính thuế TNCN lũy tiến

AI biết chính xác đầu ra cần gì.

3. Context (Ngữ cảnh)

B cung cấp:

Java 17
BigDecimal

Các bậc thuế:
5%
10%
15%
20%
25%
30%
35%

Đây là thông tin cực kỳ quan trọng.

Nếu không có:

AI có thể:

dùng double
dùng float
dùng biểu thuế khác
4. Constraints (Ràng buộc)

B quy định:

Sử dụng BigDecimal

Điều này rất quan trọng.

Ví dụ:

0.1 + 0.2

với double:

0.30000000000000004

Trong hệ thống lương là không chấp nhận được.

5. Output Format

B yêu cầu:

1. Phân tích
2. Công thức
3. Dry-run
4. Sinh code

=> AI bị buộc phải suy luận trước khi code.

Đây chính là bản chất của Chain-of-Thought.

3. Vì sao loại Phương án A?

Prompt A:

Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất.

Quá ngắn.

Không có:

biểu thuế cụ thể
quy định giảm trừ
kiểu dữ liệu
ví dụ kiểm thử
quy trình suy luận
Nguy cơ

AI có thể:

Trường hợp 1

Dùng double

double tax;

gây sai số tiền tệ.

Trường hợp 2

Tính sai kiểu thuế

Sai:

tax = income * 20%;

Đúng:

5M × 5%
5M × 10%
...
Trường hợp 3

Không xử lý ranh giới

Ví dụ:

5.000.000

AI có thể nhầm:

<= 5 triệu

và

< 5 triệu
4. Vì sao loại Phương án C?

Prompt C:

Dùng Stream API song song để tính cực nhanh

Đây là tối ưu sai hướng.

Bài toán thuế không cần Parallel Stream

Ví dụ:

7 bậc thuế

chỉ có:

7 phép tính

Không có lợi ích gì khi:

parallelStream()
Nguy cơ

Parallel Stream có thể:

khó debug
phức tạp
giảm tính minh bạch

Trong tài chính:

Đúng > Nhanh
Thiếu nghiệp vụ

Prompt C không nói:

giảm trừ bản thân
giảm trừ người phụ thuộc
bảo hiểm
BigDecimal

Nên AI dễ viết sai.

Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal SELF_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    private static final BigDecimal[] LIMITS = {
            new BigDecimal("5000000"),
            new BigDecimal("10000000"),
            new BigDecimal("18000000"),
            new BigDecimal("32000000"),
            new BigDecimal("52000000"),
            new BigDecimal("80000000")
    };

    private static final BigDecimal[] RATES = {
            new BigDecimal("0.05"),
            new BigDecimal("0.10"),
            new BigDecimal("0.15"),
            new BigDecimal("0.20"),
            new BigDecimal("0.25"),
            new BigDecimal("0.30"),
            new BigDecimal("0.35")
    };

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int dependents,
            boolean hasInsurance) {

        BigDecimal insurance = BigDecimal.ZERO;

        if (hasInsurance) {
            insurance = grossIncome.multiply(INSURANCE_RATE);
        }

        BigDecimal dependentDeduction =
                DEPENDENT_DEDUCTION.multiply(
                        BigDecimal.valueOf(dependents));

        BigDecimal taxableIncome =
                grossIncome
                        .subtract(insurance)
                        .subtract(SELF_DEDUCTION)
                        .subtract(dependentDeduction);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        return calculateProgressiveTax(taxableIncome);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal taxableIncome) {

        BigDecimal tax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        for (int i = 0; i < LIMITS.length; i++) {

            if (taxableIncome.compareTo(LIMITS[i]) > 0) {

                BigDecimal taxablePart =
                        LIMITS[i].subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(RATES[i]));

                previousLimit = LIMITS[i];

            } else {

                BigDecimal taxablePart =
                        taxableIncome.subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(RATES[i]));

                return tax.setScale(0, RoundingMode.HALF_UP);
            }
        }

        BigDecimal remaining =
                taxableIncome.subtract(LIMITS[LIMITS.length - 1]);

        tax = tax.add(
                remaining.multiply(
                        RATES[RATES.length - 1]
                ));

        return tax.setScale(0, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {

        BigDecimal income =
                new BigDecimal("30000000");

        BigDecimal tax =
                calculateTax(
                        income,
                        1,
                        false
                );

        System.out.println(
                "Thuế phải nộp: "
                        + tax.toPlainString()
                        + " VND"
        );
    }
}
```