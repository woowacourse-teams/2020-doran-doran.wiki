Logging이란, 서비스 동작의 상태를 파악하기 위해 로그를 작성하는 것을 말한다. 
 
우리 팀은 **Logback**을 이용하여 로그 파일을 콘솔에 출력 및 저장하도록 하였다.

- Logback을 사용하기 위해서는 lombok 라이브러리가 필요하다.

우리는 이미 Lombok을 dependency에 추가하였으므로 이 부분은 건너뛰었다.

- `/src.main.resources.logback-spring.xml` 파일을 작성한다

파일의 내용은 다음과 같다.

```xml
<?xml version="1.0" encoding="UTF-8"?>

<configuration>

  <timestamp key="BY_DATE" datePattern="yyyy-MM-dd"/> <!--날짜 형식-->
  <property name="LOG_PARENT_PATH" value="./log"/> <!--로그가 저장되는 위치를 지정한다-->
  <property name="LOG_CHILD_INFO" value="info"/>
  <property name="LOG_CHILD_WARN" value="warn"/>
  <property name="LOG_CHILD_ERROR" value="error"/>
  <property name="LOG_BACKUP" value="./log/backup"/>
  <property name="MAX_HISTORY" value="30"/> <!--로그를 얼마동안 보관할 것인지 지정한다(30일)-->
  <property name="LOG_PATTERN" 
    value="[%d{yyyy-MM-dd HH:mm:ss}:%-3relative] %green([%thread]) %highlight(%-5level) %C.%M :%msg%n"/>
	<!--로그 패턴이 어떻게 나올 지 지정해주는 부분이다-->

  **<springProfile name="!prod">**
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>${LOG_PATTERN}
        </pattern>
      </encoder>
    </appender>

    <root level="INFO"> <!--로그의 레벨을 지정해준다-->
      <appender-ref ref="CONSOLE"/>
    </root>

  </springProfile>

  **<springProfile name="prod">**
    <appender name="FILE-INFO" class="ch.qos.logback.core.rolling.RollingFileAppender">
      <file>${LOG_PARENT_PATH}/${LOG_CHILD_INFO}/info-${BY_DATE}.log</file>
      <filter class="ch.qos.logback.classic.filter.LevelFilter">
        <level>INFO</level>
        <onMatch>ACCEPT</onMatch>
        <onMismatch>DENY</onMismatch>
      </filter>
      <encoder>
        <pattern>${LOG_PATTERN}</pattern>
      </encoder>
      <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>${LOG_BACKUP}/${LOG_CHILD_INFO}/info-%d{yyyy-MM-dd}.zip</fileNamePattern>
        <maxHistory>${MAX_HISTORY}</maxHistory>
      </rollingPolicy>
    </appender>

    <appender name="FILE-WARN" class="ch.qos.logback.core.rolling.RollingFileAppender">
      <file>${LOG_PARENT_PATH}/${LOG_CHILD_WARN}/warn-${BY_DATE}.log</file>
      <filter class="ch.qos.logback.classic.filter.LevelFilter">
        <level>WARN</level>
        <onMatch>ACCEPT</onMatch>
        <onMismatch>DENY</onMismatch>
      </filter>
      <encoder>
        <pattern>${LOG_PATTERN}</pattern>
      </encoder>
      <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>${LOG_BACKUP}/${LOG_CHILD_WARN}/warn-%d{yyyy-MM-dd}.zip</fileNamePattern>
        <maxHistory>${MAX_HISTORY}</maxHistory>
      </rollingPolicy>
    </appender>

    <appender name="FILE-ERROR" class="ch.qos.logback.core.rolling.RollingFileAppender">
      <file>${LOG_PARENT_PATH}/${LOG_CHILD_ERROR}/error-${BY_DATE}.log</file>
      <filter class="ch.qos.logback.classic.filter.LevelFilter">
        <level>ERROR</level>
        <onMatch>ACCEPT</onMatch>
        <onMismatch>DENY</onMismatch>
      </filter>
      <encoder>
        <pattern>${LOG_PATTERN}</pattern>
      </encoder>
      <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>${LOG_BACKUP}/${LOG_CHILD_ERROR}/error-%d{yyyy-MM-dd}.zip</fileNamePattern>
        <maxHistory>${MAX_HISTORY}</maxHistory>
      </rollingPolicy>
    </appender>

    <root level="INFO"> <!--로그의 레벨을 지정해준다-->
      <appender-ref ref="FILE-INFO"/>
      <appender-ref ref="FILE-WARN"/>
      <appender-ref ref="FILE-ERROR"/>
    </root>

  </springProfile>

</configuration>
```

전체적으로 공통적인 내용에 대해 먼저 얘기해보겠다.

### A. Logback은 로깅 이벤트 작성 작업을 appender라는 구성 요소에 위임한다.

이러한 appender은 class 설정을 통해 log가 어디에 출력될 지 결정한다. [참고](http://logback.qos.ch/manual/appenders.html)  
종류가 여러가지 있는데, 이해를 돕기 위해 세 가지만 간단하게 소개한다.  
	a) `ch.qos.logback.core.ConsoleAppender` : 로그 내용을 **콘솔**에 찍는다.  
	b) `ch.qos.logback.core.FileAppender` : 로그 내용을 **파일**에 찍는다.  
	c) `ch.qos.logback.core.rolling.RollingFileAppender` : FileAppender을 상속받음으로써, 파일에 찍는 것은 같지만 특정 조건이 충족되면 파일을 roll 해서 저장한다  


### B. 로깅에는 레벨이 존재한다.

**TRACE < DEBUG < INFO < WARN < ERROR**

출력 레벨을 설정해주면 그 이상의 레벨이 포함된다.

예를 들어 WARN 레벨에서 로깅을 하겠다고 한다면 WARN, ERROR 이 두 가지가 포함된다.

------

### 로직은 크게 두 가지 부분으로 나뉜다.

springProfile의 name이

- `prod` 일 때에는 `RollingFileAppender`을 이용해 로그를 파일로 저장하도록 한다.
- `!prod` 일 때에는 `ConsoleAppender`을 이용해 로그를 콘솔에 출력하도록 한다.

1. 배포 서버에 올라가면 `<springProfile name="prod">`  을 타게 된다

   ec2의 서비스용 서버에 올라간 shell script `init_server.sh`를 확인해보자.

   → 빌드하여 jar file을 만들어내는 스크립트에 `-Dspring.profiles.active=prod` 을 더해줬다

   빌드할 때 `profile`을 `prod`로 설정해주는 부분이다.

   ```bash
   nohup java -jar -Dspring.profiles.active=prod /home/ubuntu/deploy/doran/doran-doran-0.0.1-SNAPSHOT.jar &
   ```

   ec2의 `init_server.sh` 의 위치:

   ![](https://user-images.githubusercontent.com/43027225/88757449-09a57680-d1a1-11ea-9ec1-894575d956c1.png)

   

   `prod` 모드일 때, 즉 실제 배포된 서비스에서 사용될 때에는 파일에 저장하는 로깅을 하며,

   레벨은 INFO로 설정하여 INFO, WARN, ERROR 을 출력하도록 한다.

   `<property name="LOG_PARENT_PATH" value="./log"/>` 로 인하여

   log 파일이 저장된 폴더는 서비스 서버 내 `doran` 디렉토리와 같은 레벨에 저장된다.

2. `local`과 같이 `prod`가 아닌 곳에서 돌리게 되면  `<springProfile name="!prod">`  을 타게 된다

   이 역시 레벨을 INFO로 설정하여 콘솔에 INFO, WARN, ERROR 을 출력하도록 한다

   만약 `prod` 상황을 로컬에서 테스트 해보고 싶다면

   ```bash
   #/src.resources.application.properties 파일에 작성
   spring.profiles.active=prod
   ```

   이 부분을 추가하여 로컬에서도 `prod` 환경에서처럼 실행해볼 수 있다.



[참고한 비밥의 블로그](https://javabom.tistory.com/68?category=835784)