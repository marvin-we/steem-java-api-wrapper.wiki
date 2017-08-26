This article describes how to enable logging for SteemJ and projects based on SteemJ.


```XML
<dependency>
	<groupId>ch.qos.logback</groupId>
	<artifactId>logback-classic</artifactId>
	<version>${logback.version}</version>
</dependency>
```

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="INFO">
	<Appenders>
		<Console name="Console" target="SYSTEM_OUT">
			<PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n" />
		</Console>
	</Appenders>
	<Loggers>
		<Logger name="eu.bittrade.libs.steemj" level="WARN">
			<AppenderRef ref="Console" />
		</Logger>
		<Logger name="my.project" level="DEBUG">
			<AppenderRef ref="Console" />
		</Logger>
		<Root level="ERROR" />
	</Loggers>
</Configuration>
```