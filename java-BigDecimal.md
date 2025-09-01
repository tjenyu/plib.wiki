# java BigDecimal
驗證BigDecimal的整數及小數位數
```java
import java.math.BigDecimal;
public class BigDecimalValidator {
public static boolean validateBigDecimal(BigDecimal num, int precision, int scale) {
	if (num == null) {
		return false;
	}
	String value = num.stripTrailingZeros().toPlainString();
	int integerLength = value.indexOf(".");
	int decimalLength = value.length() - integerLength - 1;
	return integerLength <= precision && decimalLength <= scale;
}
public static void main(String[] args) {
	// 測試範例
	BigDecimal num = new BigDecimal("123.45");
	int precision = 3;
	int scale = 2;
	boolean isValid = validateBigDecimal(num, precision, scale);
	System.out.println(isValid); // 輸出結果: true
	}
}
```

