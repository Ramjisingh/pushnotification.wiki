Welcome to the pushnotification wiki!

This guide demonstrates how to customize the JSON layout using a template in Log4j2 with Spring Boot.

## 🧩 Prerequisites

```text
1. Java 8 or higher 
2. Maven or Gradle
3. Spring Boot
```

## ⚙️ Dependencies

Add the following dependencies to your pom.xml if you are using Maven:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-layout-template-json</artifactId>
</dependency>
```

## 📝 Configuration

Create a **_log4j2-spring.xml_** file in the **_src/main/resources_** directory with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="info" name="Collection_Service_JSONLoggingConfig">
    <Properties>
        <Property name="LOG_DIR">/logs</Property>
    </Properties>
    <Appenders>
        <RollingFile
                name="JSONLogFileAppender"
                fileName="${LOG_DIR}/mwi.collection.service.log"
                filePattern="${LOG_DIR}/pushnotification.service.%d{dd-MMM}.log.gz"
                ignoreExceptions="false">
            <JsonTemplateLayout eventTemplateUri="classpath:MwiEcsLayout.json">
                <EventTemplateAdditionalField key="cloud.project.name" value ="${spring:info.application.name}" />
            </JsonTemplateLayout>
            <Policies>
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB" />
                <TimeBasedTriggeringPolicy />
            </Policies>
            <DefaultRolloverStrategy max="5" />
        </RollingFile>
        <Console name="ConsoleJSONAppender" target="SYSTEM_OUT" follow="true">
            <JsonTemplateLayout eventTemplateUri="classpath:MwiEcsLayout.json">
                <EventTemplateAdditionalField key="cloud.project.name" value ="${spring:info.application.name}" />
            </JsonTemplateLayout>
        </Console>
    </Appenders>
    <Loggers>
        <Logger name="com.example.pushnotification" level="info" additivity="false">
            <AppenderRef ref="ConsoleJSONAppender" />
            <AppenderRef ref="JSONLogFileAppender"/>
        </Logger>
        <Root level="info">
            <AppenderRef ref="ConsoleJSONAppender"/>
            <AppenderRef ref="JSONLogFileAppender"/>
        </Root>
    </Loggers>
</Configuration>
```

Next, create a ***MwiEcsLayout.json*** file in the **_src/main/resources_** directory with your custom JSON template. Here is an example:

```json
{
  "@timestamp": {
    "$resolver": "timestamp",
    "pattern": {
      "format": "yyyy-MM-dd'T'HH:mm:ss.SSS'Z'",
      "timeZone": "UTC"
    }
  },
  "ecs.version": "1.2.0",
  "eai": "3541247",
  "host.hostname": "${hostName}",
  "log.level": {
    "$resolver": "level",
    "field": "name"
  },
  "message": {
    "$resolver": "message"
  },
  "process.thread.name": {
    "$resolver": "thread",
    "field": "name"
  },
  "process.pid": {
    "$resolver": "thread",
    "field": "id"
  },
  "log.logger": {
    "$resolver": "logger",
    "field": "name"
  },
  "trace.id": {
    "$resolver": "mdc",
    "key": "traceId"
  },
  "span.id": {
    "$resolver": "mdc",
    "key": "spanId"
  },
  "tags": {
    "$resolver": "ndc"
  },
  "error.type": {
    "$resolver": "exception",
    "field": "className"
  },
  "error.message": {
    "$resolver": "exception",
    "field": "message"
  },
  "error.stack_trace": {
    "$resolver": "exception",
    "field": "stackTrace",
    "stackTrace": {
      "stringified": true
    }
  }
}
```

## ▶️ Running the Application

Run your Spring Boot application using your preferred method (e.g., mvn spring-boot:run or ./gradlew bootRun). You should see customized JSON formatted logs in the console or log file location.

## 📊 Sample example

```json
{"@timestamp":"2025-02-27T12:55:05.771Z","ecs.version":"1.2.0","eai":"3541247","log.level":"INFO","message":"Test Message","process.thread.name":"http-nio-8080-exec-3","process.pid":35,"log.logger":"com.example.pushnotification.controller.PushNotifictionController","spanId":"ed765d50c6bec0ea","traceId":"67c060a9c6923c63ed765d50c6bec0ea","cloud.project.name":"Pushnotification Service"}
```

> [!IMPORTANT]
> To gain performance advantage we need enable garbage-free logging as mentioned in below links:
> 1. [Garbage-free Logging](https://logging.apache.org/log4j/2.x/manual/garbagefree.html)
> 2. [Performance](https://logging.apache.org/log4j/2.x/manual/performance.html)
> 3. [Java JSON Logs](https://www.baeldung.com/java-log-json-output)
