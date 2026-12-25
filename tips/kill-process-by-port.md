# 포트를 쓰는 서버만 종료하기

8080 포트에서 연결을 기다리는 프로세스를 확인한다.

```sh
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

확인한 프로세스를 종료한다.

```sh
kill $(lsof -t -iTCP:8080 -sTCP:LISTEN)
```

`-sTCP:LISTEN`을 빼고 `lsof -t -i:8080`만 쓰면 그 포트에 접속한 클라이언트의 PID도 함께 나온다. 서버와 클라이언트를 하나씩 띄워 시험하니 둘 다 나왔고, `-sTCP:LISTEN`을 붙이면 서버만 나왔다.

해당하는 프로세스가 없으면 `kill`에 넘길 PID가 없어서 사용법 오류가 난다.
