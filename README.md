# TIL

백엔드 개발을 하며 막혔던 문제와 새로 배운 것을 적습니다.
2019년에 시작했고, 다시 읽을 만한 글만 골라 고쳐 두었습니다.

## 트러블슈팅

- [배포할 때 이전 프로세스의 로그가 사라지지 않게 하기](troubleshooting/keep-logs-across-deploys.md): 로그 파일을 `cp` 대신 `mv`로 옮긴 이유
- [HikariCP가 maxLifetime을 줄이라고 경고하는 이유](troubleshooting/hikaricp-shorter-maxlifetime.md): DB의 `wait_timeout`과 커넥션 수명 맞추기
- [Git에서 스크립트 실행 권한 유지하기](troubleshooting/git-script-permission.md): 서버에서 바꾼 권한이 `git pull` 뒤 644로 돌아간 이유

## 팁

- [soft delete에서 활성 행만 유일하게 유지하기](tips/postgresql-partial-index-soft-delete.md): PostgreSQL 부분 유일 인덱스
- [포트를 쓰는 서버만 종료하기](tips/kill-process-by-port.md): 접속한 클라이언트는 그대로 두는 `lsof` 옵션

---

제가 겪고 배운 내용을 AI와 함께 정리합니다. 처음 올린 다섯 편은 예전에 쓴 글을 2026년에 고친 것입니다.

예전 책 노트와 짧은 메모는 [archive-2026 태그](https://github.com/102092/TIL/tree/archive-2026)에 있습니다. 다시 확인하지 않아 틀린 내용이 있을 수 있습니다.
