# java BigDecimal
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
```java
private boolean validateBigDecimal(BigDecimal num, int precision, int scale) {
	if (num == null)
		return true;
	String value = num.toString();
	if (value.length() == 0)
		return true;
	if (precision <= 0)
		precision = 1;
	if (scale < 0)
		scale = 0;
	String expression;
	if (scale > 0)
		expression = "\\d{0," + (precision - scale) + "}(\\.\\d{0," + scale + "})?";
	else
		expression = "\\d{0," + precision + "}\\.?";
	Pattern pattern = Pattern.compile(expression);
	Matcher matcher = pattern.matcher(value);
	return matcher.matches();
}
```
