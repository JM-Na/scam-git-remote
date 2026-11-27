# Git 커밋 연습

[hello.txt](hello.txt)의 변경 이력을 따라가며 커밋 두 개의 차이를 확인할 수 있는 저장소입니다. 프로젝트 루트에서 다음 명령을 실행하면 파일의 첫 버전과 다음 수정 내용을 순서대로 볼 수 있습니다.

```sh
git log --reverse --oneline -- hello.txt
git diff e2dc33b 47b8497 -- hello.txt
```
