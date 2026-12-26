# DAY8 리눅스 Level 1~2 풀이

### 시작하기 전에
<img src="../.github/assets/image copy 7.png" width="300" style="margin-left: 30px;border-radius: 12px;" />

먼저 해커스쿨 리눅스 서버를 엽니다.  

### Level 1
<img src="../.github/assets/image copy 8.png" width="300" style="margin-left: 30px;border-radius: 12px;" />

Xshell로 서버에 접속한 뒤, `level1` 계정과 [비밀번호](./pswd1.txt)를 입력합니다.  

접속한 후 힌트에 나온 특수 권한을 찾습니다.  

`find / -perm -4000 2>/dev/null`  

위 명령어를 실행하면 출력 중에 `/bin/ExecuteMe`가 나타납니다.  

여기서 다음 명령어를 실행합니다.  

`/bin/ExecuteMe`  

<img src="../.github/assets/image copy 9.png" width="300" style="margin-left: 30px;border-radius: 12px;" />

실행된 프로그램에서 Level 2 권한의 셸을 연 후, 다음 명령어를 입력합니다.  

`/bin/sh`  

이후 `my-pass`를 입력하면 Level 2 계정의 비밀번호를 확인할 수 있습니다.  

### Level 2
Xshell로 서버에 접속한 뒤, `level2` 계정과 [비밀번호](./pswd1.txt)를 입력합니다.  

접속한 후 Level 3 권한으로 실행할 수 있는 파일을 찾습니다.  

`find / -user level3 -perm -4000 2>/dev/null`  

이전에 사용한 명령어와의 차이는 검색 대상을 `level3` 소유자로 제한했다는 점입니다.  

이후 다음 명령어를 입력하여 에디터로 진입합니다.  

`/usr/bin/editor`  

에디터 내부에서 `Esc`를 누르고 `:!sh`를 입력합니다. 그러면 Level 3 권한의 셸이 실행됩니다.  

마지막으로 `my-pass`를 입력하면 Level 3 계정의 비밀번호를 확인할 수 있습니다.  

## 부록: 핵심 명령어

`find / -perm -4000 2>/dev/null`  
전체 파일 시스템에서 SetUID가 설정된 실행 파일을 찾는 명령어입니다.  
`2>/dev/null`은 권한이 없어서 발생하는 오류를 화면에 표시하지 않도록 하는 부분입니다.  

`/bin/ExecuteMe`  
SetUID 권한을 이용해 상위 권한의 셸을 실행할 수 있는 프로그램입니다.  

`/bin/sh`  
현재 권한을 가진 셸을 실행합니다.  

`find / -user level3 -perm -4000 2>/dev/null`  
소유자가 `level3`인 SetUID 실행 파일을 찾는 명령어입니다.  

`/usr/bin/editor`  
에디터를 실행하는 명령어입니다.  

`Esc` 후 `:!sh`  
에디터를 종료하지 않고 에디터 내부에서 셸을 실행하는 방법입니다.  

`my-pass`  
현재 권한으로 다음 레벨의 비밀번호를 확인하는 명령어입니다.  