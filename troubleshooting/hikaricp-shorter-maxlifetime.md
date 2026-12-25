# HikariCP가 maxLifetime을 줄이라고 경고하는 이유

## 문제

MySQL 5.7과 HikariCP 3.4.5를 쓰는 애플리케이션에서 이런 경고가 났다.

```text
HikariPool-1 - Failed to validate connection com.mysql.jdbc.JDBC4Connection (No operations allowed after connection closed.). Possibly consider using a shorter maxLifetime value.
```

풀이 커넥션을 빌려주기 전에 살아 있는지 검사했는데, 그 커넥션이 이미 닫혀 있었다는 뜻이다.

## 원인

DB의 `wait_timeout`보다 HikariCP의 `maxLifetime`이 길었다. 당시 두 값은 기록해 두지 않았다.

- `wait_timeout`: MySQL이 아무 일도 하지 않는 커넥션을 끊기까지 기다리는 시간
- `maxLifetime`: HikariCP가 커넥션 하나를 풀에 두는 최대 시간

`maxLifetime`이 더 길면 풀이 커넥션을 바꾸기 전에 MySQL이 먼저 끊을 수 있다. 풀은 그 사실을 모르고 있다가 커넥션을 빌려줄 때 알게 된다. 이때 HikariCP는 경고를 남기고 그 커넥션을 버린 뒤 다른 커넥션을 찾는다.

기본값은 `maxLifetime`이 30분, `wait_timeout`이 8시간이라 이 조건에 해당하지 않는다. 같은 경고를 봤다면 실제 값부터 확인한다.

```sql
SHOW GLOBAL VARIABLES LIKE 'wait_timeout';
```

이미 맺은 커넥션의 값은 이와 다를 수 있다. 애플리케이션이 쓰는 커넥션에서 `SHOW SESSION VARIABLES LIKE 'wait_timeout'`도 확인한다.

## 경고가 나는 코드

HikariCP 3.4.5의 `PoolBase.isConnectionAlive`에서 필요한 부분만 옮겼다.

```java
try {
   try {
      setNetworkTimeout(connection, validationTimeout);
      // ...
      if (isUseJdbc4Validation) {
         return connection.isValid(validationSeconds);
      }
      // ...
   }
   finally {
      setNetworkTimeout(connection, networkTimeout);
      // ...
   }
   return true;
}
catch (Exception e) {
   // ...
   logger.warn("{} - Failed to validate connection {} ({}). Possibly consider using a shorter maxLifetime value.",
               poolName, connection, e.getMessage());
   return false;
}
```

당시에는 첫 번째 `setNetworkTimeout`이나, 발췌에서 뺀 `createStatement`에서 예외가 났다고 짐작했다. 글을 고치면서 HikariCP와 MySQL Connector/J의 소스를 읽어 보니 `finally`에서 났을 가능성이 크다. 당시 드라이버 버전은 기록하지 않아 5.1.49를 기준으로 봤고, 실제 MySQL에서 재현하지는 않았다.

1. `isValid()`가 MySQL에 ping을 보내고 실패한다.
2. 드라이버는 커넥션을 닫고, 예외 없이 `false`를 돌려준다.
3. `finally`의 `setNetworkTimeout`이 닫힌 커넥션을 쓰려다 `No operations allowed after connection closed.` 예외를 던진다.
4. 바깥쪽 `catch`가 이 예외를 잡아 경고를 남긴다.

## 해결

`maxLifetime`을 `wait_timeout`보다 5초 짧게 설정했다. 그러면 MySQL이 끊기 전에 풀이 먼저 커넥션을 바꾼다.

HikariCP 문서는 `maxLifetime`을 DB나 네트워크 장비의 제한 시간보다 몇 초 짧게 두라고 권한다. 5초는 [참고한 글](https://pkgonan.github.io/2018/04/HikariCP-test-while-idle)의 값을 따랐다.

## 참고

- [HikariCP 설정 문서](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)
- [HikariCP 3.4.5 PoolBase.java](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-3.4.5/src/main/java/com/zaxxer/hikari/pool/PoolBase.java)
- [MySQL Connector/J 5.1.49 JDBC4Connection.java](https://github.com/mysql/mysql-connector-j/blob/5.1.49/src/com/mysql/jdbc/JDBC4Connection.java)
- [MySQL wait_timeout](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_wait_timeout)
- [HikariCP는 test-while-idle과 같은 커넥션 갱신 기능이 없을까?](https://pkgonan.github.io/2018/04/HikariCP-test-while-idle)
- [HikariCP Failed to Validate Connection Warning 이야기](https://jaehun2841.github.io/2020/01/08/2020-01-08-hikari-pool-validate-connection/)
