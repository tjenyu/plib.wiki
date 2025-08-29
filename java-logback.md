每月切檔並壓縮成 zip，保留 5 年 (60 個月)
```java
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <appender name="AUDIT" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>/var/log/myapp/audit.log</file>
    <append>true</append>
    <prudent>false</prudent>

    <encoder>
      <!-- 稽核常用較完整格式，可依需求調整 -->
      <pattern>%date{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
      <charset>UTF-8</charset>
    </encoder>

    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <fileNamePattern>/var/log/myapp/audit.%d{yyyy-MM}.log.zip</fileNamePattern>
      <!-- 保留 60 個週期 = 60 個月 = 5 年 -->
      <maxHistory>60</maxHistory>

      <!-- 可選：限制總封存大小，超過會刪舊（視需求調整，例如 50GB） -->
      <totalSizeCap>2GB</totalSizeCap> 

    </rollingPolicy>
  </appender>

  <logger name="com.mycompany.audit" level="INFO" additivity="false">
    <appender-ref ref="AUDIT" />
  </logger>

  <root level="INFO">
    <!-- <appender-ref ref="AUDIT"/> -->
  </root>

</configuration>
```