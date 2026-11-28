# DAY7 실전 리버싱  
### 시작하기 전에...  
선생님께 .exe실행 파일을 전송받았습니다.  
이 실행피일 이름은 **sum.exe**이고 터미널창 안속에서 N갋을 입력받고 1부터 n까지의 모든 숫자를 더한 갋을 아레와 같은 형식으로 윈도우 API를 사용해 알림창을 띄웁니다.

<img src="../.github/assets/image copy.png" width="600" style="margin-left: 30px;border-radius: 12px;" />

<img src="../.github/assets/image copy 2.png" width="100" style="margin-left: 30px;border-radius: 12px;" />

## 접근  
우선 메인 소스코드 실행 주소로 EIP를 이동 합니다.  
F9을 3번 누르니 `00401790`으로 이동되었습니다.  
여기서 제가 정말 어려웠습니다. 개인적으로 지금까지의 과제는 메인 실행장소만 잘 찾으면 문제는 없지만 그 메인 실행 장소를 찾는게 정말 힘들었습니다.  
접근을 좀 더 쉽게 하기위해 메시지 박스가 어디서 형성이 되는지 알고싶어서 창 우클릭 후 다음을 찾기를 누르고 현제 모듈,모듈간 호출을 눌러 검색창을 열었습니다.

<img src="../.github/assets/image copy 3.png" width="600" style="margin-left: 30px;border-radius: 12px;" />

그리고 여기서 검색창에 `MessageBox`라고 입력을 했는데 그 이유는 윈도우 알림창을 띄우는 어셉블리 코드에 MessageBox라는 글자가 들어가기 떄문입니다.

<img src="../.github/assets/image copy 5.png" width="600" style="margin-left: 30px;border-radius: 12px;" />

그리고 결국 메시지 박스가 뜨는 지점을 찾아내었습니다.  
`00401662 | A1 68424100              | mov eax,dword ptr ds:[<MessageBoxA>]    |`  
그러면 추론 상 메인 소스코드가 그보다 위에 있을 확률이 높아집니다.

<img src="../.github/assets/image copy 6.png" width="600" style="margin-left: 30px;border-radius: 12px;" />  

이 화면에서 수십분을 멍하니 보고있다가 이상한 주석을 보았습니다.  
`004015AF | C70424 44004100          | mov dword ptr ss:[esp],sum.410044       | [esp]:RtlIsCurrentThreadAttachExempt+1259, 410044:"Enter N: "  `
여기서 Enter N:이라는 점에 집중했는데 이 부분은 아까 터미널에서 입력을 받을떄 보이던 글자였습니다.  
이 뜻은 저 문구를 지금 로딩함으로 써 그 아레줄이 메인 소스코드가 되는 확률이 있습니다.  
실제로 스텍에 이렇개 들어간 모습을 확인했습니다.  
`0065FEB0  00410044  sum."Enter N: "`  
또한 멘 마지막 실행 단계에서 eax에 `"1..3 = 6`이 담기는 모습을 확인 되었습니다.  
`0065FEB4  0065FEC0  "1..3 = 6"`  
그리고 저 화면에서 변수처럼 보이는게 없어서 dword를 검색해보다, 변수를 스텍에 저장한다는 사실을 알고 이 코드도 스텍에 변수를 저장한다는 사실을 확인했습니다.  
그레서 스텍에 담기는 모습을 확인하려고 실행을 하면 개속 터미널 창이 DBG진행을 방해하여 개속 결과만 출력이 되었습니다. 
### 결과  
이 구간과 변수가 스텍에 있다는 정보룰 확할 수 있었습니다,. 
```asm
004015AF | C70424 44004100          | mov dword ptr ss:[esp],sum.410044       | 410044:"Enter N: "
004015B6 | E8 61FFFFFF              | call sum.40151C                         |
004015BB | C70424 01000000          | mov dword ptr ss:[esp],1                |
004015C2 | A1 74F04000              | mov eax,dword ptr ds:[40F074]           | eax:"1..5 = 15", 0040F074:"伋@"
004015C7 | FFD0                     | call eax                                |
004015C9 | 890424                   | mov dword ptr ss:[esp],eax              |
004015CC | E8 F7CF0000              | call <JMP.&fflush>                      |
004015D1 | 8D45 E8                  | lea eax,dword ptr ss:[ebp-18]           |
004015D4 | 894424 04                | mov dword ptr ss:[esp+4],eax            | [esp+04]:"1..5 = 15"
004015D8 | C70424 4E004100          | mov dword ptr ss:[esp],sum.41004E       | 41004E:"%d"
004015DF | E8 FCFEFFFF              | call sum.4014E0                         |
004015E4 | 83F8 01                  | cmp eax,1                               | eax:"1..5 = 15"
004015E7 | 74 07                    | je sum.4015F0                           |
004015E9 | C745 E8 00000000         | mov dword ptr ss:[ebp-18],0             |
004015F0 | C745 F4 00000000         | mov dword ptr ss:[ebp-C],0              |
004015F7 | C745 F0 01000000         | mov dword ptr ss:[ebp-10],1             |
004015FE | EB 1B                    | jmp sum.40161B                          |
00401600 | FF75 F0                  | push dword ptr ss:[ebp-10]              |
00401603 | FF75 F4                  | push dword ptr ss:[ebp-C]               |
00401606 | E8 7AFFFFFF              | call sum.401585                         |
0040160B | 83C4 08                  | add esp,8                               |
0040160E | 8945 EC                  | mov dword ptr ss:[ebp-14],eax           |
00401611 | 8B45 EC                  | mov eax,dword ptr ss:[ebp-14]           |
00401614 | 8945 F4                  | mov dword ptr ss:[ebp-C],eax            |
00401617 | 8345 F0 01               | add dword ptr ss:[ebp-10],1             |
0040161B | 8B45 E8                  | mov eax,dword ptr ss:[ebp-18]           |
0040161E | 3945 F0                  | cmp dword ptr ss:[ebp-10],eax           |
00401621 | 7E DD                    | jle sum.401600                          |
00401623 | 8B45 E8                  | mov eax,dword ptr ss:[ebp-18]           |
00401626 | 8B55 F4                  | mov edx,dword ptr ss:[ebp-C]            |
00401629 | 895424 0C                | mov dword ptr ss:[esp+C],edx            |
0040162D | 894424 08                | mov dword ptr ss:[esp+8],eax            | [esp+08]:"Result"
00401631 | C74424 04 51004100       | mov dword ptr ss:[esp+4],sum.410051     | [esp+04]:"1..5 = 15", 410051:"1..%d = %d"
00401639 | 8D45 A8                  | lea eax,dword ptr ss:[ebp-58]           |
0040163C | 890424                   | mov dword ptr ss:[esp],eax              |
0040163F | E8 14FFFFFF              | call sum.401558                         |
00401644 | C74424 0C 00000000       | mov dword ptr ss:[esp+C],0              |
0040164C | C74424 08 5C004100       | mov dword ptr ss:[esp+8],sum.41005C     | [esp+08]:"Result", 41005C:"Result"
00401654 | 8D45 A8                  | lea eax,dword ptr ss:[ebp-58]           |
00401657 | 894424 04                | mov dword ptr ss:[esp+4],eax            | [esp+04]:"1..5 = 15"
0040165B | C70424 00000000          | mov dword ptr ss:[esp],0                |
00401662 | A1 68424100              | mov eax,dword ptr ds:[<MessageBoxA>]    | eax:"1..5 = 15"  
```

<img src="../DAY7/files/image.png" width="700" style="margin-left: 30px;border-radius: 12px;" />

