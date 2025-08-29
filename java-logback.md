每月切檔並壓縮成 zip，保留 5 年 (60 個月)
```java
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="60 seconds" debug="false">
	<property name="logback.appname" value="admin"/>
	<property name="logback.logdir" value="/ap/ap_log/admin"/>
	<property name="logback.logfile" value="${logback.appname}.${logback.now}"/>
	<conversionRule conversionWord="clr" converterClass="org.springframework.boot.logging.logback.ColorConverter" />
	<conversionRule conversionWord="wEx" converterClass="org.springframework.boot.logging.logback.ExtendedWhitespaceThrowableProxyConverter" />
  
  <appender name="console" class="ch.qos.logback.core.ConsoleAppender">
      <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <!--过滤 Error 匹配到就禁止 没有匹配到就允许-->
            <level>ERROR</level>
            <onMatch>DENY</onMatch>
            <onMismatch>ACCEPT</onMismatch>
        </filter>
      <encoder>
        <pattern>%clr(%d{${LOG_DATEFORMAT_PATTERN:-yyyy-MM-dd HH:mm:ss.SSS}}){faint} %clr(${LOG_LEVEL_PATTERN:-%5p}) %clr(${PID:- }){magenta} %clr(---){faint} %clr([%15.15t]){faint} %clr(%-40.40logger{39}){cyan} %clr(:){faint} %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}</pattern>
      </encoder>
  </appender>	

  <appender name="AUDIT" class="ch.qos.logback.core.rolling.RollingFileAppender">
		<file>${logback.logdir}/${logback.appname}.audit.log</file>
		<append>true</append>
		<prudent>false</prudent>

		<encoder>
			<pattern>%date{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
			<charset>UTF-8</charset>
		</encoder>

		<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
			<fileNamePattern>${logback.logdir}/${logback.appname}.%d{yyyy-MM}.log.zip</fileNamePattern>
			<maxHistory>60</maxHistory>

			<!-- 可選：限制總封存大小，超過會刪舊（視需求調整，例如 50GB） -->
			<totalSizeCap>2GB</totalSizeCap> 

		</rollingPolicy>
	</appender>
  
  <appender name="fileLog" class="ch.qos.logback.core.FileAppender">
	    <filter class="ch.qos.logback.classic.filter.LevelFilter">
	        <level>ERROR</level>
	        <onMatch>DENY</onMatch>
	        <onMismatch>ACCEPT</onMismatch>
	    </filter>
	    <file>${logback.logdir}/${logback.logfile}.info.log</file>
	    <encoder>
	        <charset>UTF-8</charset>
	        <pattern>%d [%thread] %-5level %logger{36} %line - %msg%n</pattern>
	    </encoder>
	</appender>
	
	<appender name="fileErrorLog" class="ch.qos.logback.core.FileAppender">
	    <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
	        <level>Error</level>
	    </filter>
	    <file>${logback.logdir}/${logback.logfile}.error.log</file>
	    <encoder>
	        <charset>UTF-8</charset>
	        <pattern>%d [%thread] %-5level %logger{36} %line - %msg%n</pattern>
	    </encoder>
	</appender>

  <logger name="com.sys" level="DEBUG" additivity="false">
		<appender-ref ref="sysfileLog" />
		<appender-ref ref="sysfileErrorLog" />
	</logger>
	<logger name="com.audit" level="INFO" additivity="false">
		<appender-ref ref="AUDIT" />
	</logger>

	<root level="INFO">
		<appender-ref ref="console"/>
	</root>

</configuration>
```

保留30日
```xml
<appender name="auditFileLog" class="ch.qos.logback.core.rolling.RollingFileAppender">
	<file>${logback.logdir}/${logback.appname}.audit.log</file>
	<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
		<fileNamePattern>${logback.logdir}/${logback.appname}.audit.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
		<maxHistory>30</maxHistory>
	</rollingPolicy>
</appender>
```