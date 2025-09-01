補全IPv6?
```java
import java.math.BigInteger;
import java.net.InetAddress;
import java.net.UnknownHostException;
public class Test {
	public static void main(String[] args) {
		String a = ":::::";
		//String b = "::1.1.1.1";
		try {
			BigInteger ip1 = new BigInteger(1,InetAddress.getByName(a).getAddress());
			System.out.println(ip1);
		} catch (UnknownHostException e) {
			e.printStackTrace();
		}
	}
}
```
``` xml
<dependency>
<groupId>io.netty</groupId>
<artifactId>netty-all</artifactId>
<version>4.1.25.Final</version>
</dependency>
```
