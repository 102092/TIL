# 배포할 때 이전 프로세스의 로그가 사라지지 않게 하기

## 문제

한 번에 하나만 실행하던 Tomcat 프로세스를 여러 개 실행할 수 있게 바꿨다. 그런데 로그 파일은 그대로 하나였다.

배포 스크립트는 로그를 복사해 두고 새 프로세스를 실행했다. 아래는 그 흐름을 보여 주는 예시다. 글을 고치면서 날짜 형식과 로그 출력 부분을 바로잡았다.

```bash
ts=$(date +%Y%m%d-%H%M%S)
cp /hello-spring/spring.log "/logs/spring-$ts.log"
nohup java -jar /hello-spring/target/hello-spring.jar > /hello-spring/spring.log 2>&1 &
```

A 프로세스가 실행 중일 때 B를 배포하면, 그 뒤에 A가 남기는 로그를 제대로 볼 수 없게 될 수 있었다.

## 원인

- `cp`로 만든 사본에는 복사한 순간까지의 로그만 있다.
- A는 복사한 뒤에도 원래 `spring.log`에 계속 쓴다.
- B를 실행할 때 `>`가 같은 `spring.log`를 비운다. 복사한 뒤 비우기 전까지 A가 쓴 로그는 사라진다.
- 그다음부터 A는 쓰던 위치에, B는 파일 처음부터 쓴다. 두 로그가 한 파일에 섞이고, 위치가 겹치면 서로 덮어쓴다.

## 해결

`cp`를 `mv`로 바꾼다.

```bash
ts=$(date +%Y%m%d-%H%M%S)
mv /hello-spring/spring.log "/logs/spring-$ts.log"
nohup java -jar /hello-spring/target/hello-spring.jar > /hello-spring/spring.log 2>&1 &
```

같은 파일시스템 안에서 `mv`는 파일 이름만 바꾼다. 실행 중인 A는 이름이 아니라 이미 열어 둔 파일에 쓰므로, A의 로그는 옮긴 파일에 이어서 쌓인다. B는 새로 만든 `spring.log`에 쓴다.

글을 고치면서 macOS에서 두 프로세스가 로그를 쓰는 동안 파일을 복사하거나 옮겨 보았다.

| 방법 | 보관한 파일에 남은 A의 로그 | 새 `spring.log` |
|---|---|---|
| `cp` | 복사한 순간까지 | A와 B의 로그가 섞이거나 덮어써짐. 로그 양과 속도에 따라 달라짐 |
| `mv` | 전부 | B의 로그만 |

## 주의할 점

`/logs`가 다른 파일시스템이면 `mv`는 복사한 뒤 원본을 지운다. 그러면 옮긴 뒤에 A가 쓰는 로그가 사라진다. `df /hello-spring /logs`에서 두 경로의 파일시스템이 같은지 먼저 확인한다.

## 참고

- [rename(2) - Linux manual page](https://man7.org/linux/man-pages/man2/rename.2.html): 이름을 바꿔도 이미 연 파일은 영향을 받지 않는다
- [Run a java program in backend - Stack Overflow](https://stackoverflow.com/questions/9323690/run-a-java-program-in-backend)
- [How to Move Files and Directories in Linux - Linuxize](https://linuxize.com/post/how-to-move-files-in-linux-with-mv-command/)
