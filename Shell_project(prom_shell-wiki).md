## Make my own shell

### How to use
1. Makefile 이 컴파일을 해준다. proj_shell directory 에서 terminal 에 **make** 를 입력한다.
2. bin directory에 실행가능한 파일 **shell**이 만들어 질것이다.
3. terminal 에 **./shell** 을 입력하여 **shell** 파일을 실행한다.
4. 프로그램을 실행 할 때 터미널 명령어가 적혀있는 파일을 인자로 준다면, batch mode 로 실행될 것이다.
5. 인자를 주지 않는다면, interactive mode 로 실행될 것이다
6. Interactive mode 를 종료하고 싶다면, quit, Quit, Ctrl+D 중 하나를 입력하면 된다.


### Implementation
##### Interactive Mode
1. 첫번째로, stdin으로부터 **fgets()** 함수를 사용하여 입력을 받아온다. fgets()는 enter를 눌러 \n이 입력될때 까지 입력을 받아온다. 한 줄의 입력 길이는 고정되어 있지 않고, 유동적이기 때문에, **malloc, realloc** 함수를 사용하여 입력 string 의 길이를 유동적으로 받을 수 있게 한다. (GetInput() 으로 구현)
2. fgets() 함수로 받은 입력 string의 마지막에는 \n 이 포함되어 있기 때문에 차후에 string을 사용하는데 불편함을 준다. 따라서 string 마지막의 \n을 제거해준다. (SetInput()으로 구현)
3. \n 까지 제거된 입력 string은 **;** 으로 커맨드들이 구분되어 있고, 각 커맨드 들은 띄어쓰기(space)로 옵션과 구분되어 있다. **;** 를 기준으로 string 을 parsing 하는것은 잠시후에 알아보고, **;** 을 기준으로 parsing 된 커맨드와 옵션들을  **space 기준으로 parsing** 하기 위해 **strtok()** 함수를 사용하여, string 의 배열 로 커맨드와 옵션들을 저장한다. command[0]: 커맨드, command[1~] : 옵션들. 마지막에는 NULL을 넣어주어 execvp()함수의 인자로 바로 사용 할 수 있도록 설정한다. (ParseCommand() 함수)
4. 쉘의 목표는 결국 입력된 프로그램을 실행시켜주는것이다. 결국 다른 프로그램을 실행시켜야 하므로 새로운 프로세스를 만들어 주어야 한다. 새로운 프로세스를 만들기 위해 **fork()** 함수로 자식 프로세스를 생성한다. 여러개의 프로그램을 동시에 실행하기 위해 **strtok()** 함수를 사용하여 **;**를 기준으로 parsing한 커맨드가 있을때 까지 루프를 돌며 자식 프로세스를 생성한다. 자식 프로세스가 정상적으로 생성되면, 커맨드와 옵션을 space 기준으로 parsing 하고, **execvp()**함수에 인자로 주어 새로운 프로그램을 실행한다. 자식 프로세서의 프로그램들이 실행되는 동안 쉘은 **wait()**함수를 사용하여 대기하고, 자식 프로세서가 모두 종료되면 다시 사용자의 입력을 기다린다. (ForkExecWait() 함수)


##### Batch Mode
batch mode와 interactive mode 는 거의 유사 하다. 쉘을 시작할 때 파일의 이름이 인자로 주어진다면, 쉘은 interactive mode에서 stdin에서 입력을 받았던것 대신 주어진 파일에서 입력을 받는다.
그 후 입력을 parsing 하는것이나 fork, exec, wait 하는 방식은 interactive mode와 동일하다. 파일 내용의 한 줄의 커맨드들을 모두 동작시키면, 다음 줄의 input 을 받아와 실행시키는 방식으로 반복한다.


### Ideas, confusing things
1. 입력되는 input 의 길이가 정해지지 않아 input을 받는 문자열의 길이를 정해 놓을 수 없었다. 그러므로 reallocation 을 사용하여 받는 문자열의 길이가 부족 할 때마다 늘리는 방식으로 구현 하였다.
2. wait() 함수를 사용 할 때 여러개의 자식 프로세스를 모두 기다리는 방법을 생각하는데 어려움이 있었다. [구글 검색](https://www.joinc.co.kr/w/man/2/wait)을 통해 wait 함수에 대해 다시 알아보던 중 기다리는 자식프로세스가 더이상 존재하지 않을 경우 에러가 생긴다는 점에서 아이디어를 얻었다.
3. Interactive mode에서 quit 커맨드를 입력 받았을 때 종료시키는 방법은 자식 프로세서가 종료될 때 wait 함수가 제공하는 status 를 이용해 처리 하였다.
