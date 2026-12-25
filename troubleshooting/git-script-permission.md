# Git에서 스크립트 실행 권한 유지하기

## 문제

EC2 인스턴스에서 배포 스크립트를 실행하려는데 권한이 644라 바로 실행할 수 없었다. 같은 폴더의 다른 스크립트는 755였다.

서버에서 `chmod`로 권한을 바꿔도 `git pull`을 하고 나면 다시 644로 돌아갔다.

## 원인

처음 커밋할 때 로컬 파일에 실행 권한이 없었다. Git은 파일의 실행 권한도 함께 저장하므로, 저장소에는 644로 올라가 있었다.

```bash
git ls-tree HEAD script.sh   # 100644면 실행 권한이 없다
```

서버에서 바꾼 권한은 저장소에 없는 변경이다. 그래서 Git이 파일을 새로 쓰면 저장소에 있는 권한으로 돌아간다. 시험해 보니 pull을 한다고 항상 돌아가지는 않았다.

| 서버에서 한 일 | 권한 |
|---|---|
| 다른 파일만 바뀐 pull | 755 그대로 |
| `core.fileMode=false`이고 스크립트가 바뀐 pull | 644로 돌아감 |
| `core.fileMode=true`이고 스크립트가 바뀐 pull | 로컬 변경이 있다며 pull이 멈춤 |
| `git reset --hard` | 644로 돌아감 |

당시 서버가 어떤 경우였는지는 기록해 두지 않았다.

## 해결

서버가 아니라 로컬에서 권한을 바꾸고 커밋한다.

```bash
chmod +x script.sh
git add script.sh
git commit -m "Make script.sh executable"
git push

git ls-tree HEAD script.sh   # 100755
```

`chmod`를 했는데도 Git이 변경을 알아채지 못하면 `core.fileMode`가 `false`인지 확인한다. 이때는 `git add` 대신 Git에 저장할 권한을 직접 지정한다.

```bash
git config core.fileMode
git update-index --chmod=+x script.sh
```

## 배운 점

- Git은 파일 권한의 변경도 추적한다. 저장하는 것은 실행할 수 있는지 여부다.
- 권한 추적은 `core.fileMode`로 켜고 끌 수 있다.

## 참고

- [git update-index 문서](https://git-scm.com/docs/git-update-index)
- [Git 설정 문서의 core.fileMode](https://git-scm.com/docs/git-config#Documentation/git-config.txt-corefileMode)
- [GIT 스크립트 실행권한 설정하기](https://nounique.github.io/development/git-execution-permission/)
