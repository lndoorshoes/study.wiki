# 명령의 구분
- 외부 명령: /usr/bin/find와 같이 시스템 디렉토리에 위치한 명령들임
- shell builtins: shell에 builtin 돼서 제공되는 명령들로 실행을 위해 새로 프로세스를 만들지 않아도 됨, 효율적, shell 내부 상태 조회 변경 가능
- shell keywords: compound commands 작성 시 사용됨 (!, [[ ]])
- shell function: 사용자가 원하는 함수를 만들어 사용
- aliases: 위 소개한 명령들을 alias하여 사용할 수 있다

## 명령 중복 시
- 다음 명령이 우선순위가 높은 명령부터 차례로 표시해줌
$ type -a kill 
- 명령을 찾는 우선순위는 alias, keyword, function, builtin, 외부 명령 순
- 위의 우선순위를 따르고 싶지 않을 때
  - command: 외부 명령 및 builtin 명령 실행
  - builtin: builtin 명령 실행을 위해
  - enable: builtin 명령을 disable해 외부 명령을 실행
  - alias나 keyword disable: 이름 앞에 \문자 붙이기, quote 하기(' ', " ")

## Command line 개념
- 고민: 파이프나 redirection 을 사용하게 되면 자체 명령에 적용해야 하는지 아니면 child 명령에 적용해야 하는지?

> $ find -name '*.c' -exec grep ABC {} > {}.out \;
$ find -name '*.c' -exec sh -c 'grep ABC "{}" > "{}".out' \;

> $ sudo echo 0 > /proc/sys/kernel/yama/ptrace_scope
$ sudo sh -c 'echo 0 > /proc/sys/kernel/yama/ptrace_scope' // sudo 명령에 의해 echo 명령과 > 가 root 권한으로 실행되려면


## Help 문서 보기
1. command --help
2. man command
3. info command

# Bourne Shell Builtins
- Shell 내부에 builtin 되어서 제공되는 명령들
- 외부에 파일로 존재하지 않으므로 sudo, env, 또는 find 의 -exec 등으로 실행할 수 없고 shell 환경에서만 사용할 수 있습니다

- . filename [argument]
  - AA.sh 파일 내용 중에 . BB.sh 라인이 있다면 해당 라인이 위치한 곳에 BB.sh 파일을 읽어들인 후 실행하는 것과 같다.
  - 인수를 주지 않을 경우 AA.sh 실행 시 사용된 인수가 동일하게 적용된다

- : 
  - 아무일도 하지 않는 명령 (항상 true, 0 return)
- break
  - 반복 중단, 명령 종료 시 return 0
- cd, continue, eval, exec, exit, export, getopts, hash, pwd, readonly...


# read
- stdin 로부터 라인을 읽어들여서 IFS 값에 따라 라인을 분리한 다음 지정한 [name ...] 에 할당합니다.
- name 값을 주지 않으면 읽어들인 라인은 REPLY 변수에 할당됩니다.
- 라인 앞 뒤 공백은 제거 됩니다. 라인의 앞, 뒤 공백을 유지하려면 IFS 값을 null 로 설정합니다.

## options
- r (raw read) : 읽어 들이는 값에서 \ 문자를 이용한 escape 을 disable 합니다.
- d delim : 라인 구분자를 의미하며 기본적으로 newline 입니다.
- a array : 단어를 분리해서 array 에 입력합니다.
- p prompt : 사용자에게 값을 입력받을 때 prompt 를 설정할 수 있습니다.
- e : 사용자에게 값을 입력받을 때 readline 을 사용하므로 에디팅 관련 단축키를 사용할 수 있습니다.
- i text : -e 옵션과 같이 사용하며, 초기 입력값을 설정할 수 있습니다.
- s : 사용자에게 값을 입력받을때 타입 한 값을 화면에 표시하지 않습니다.
- n nchars : nchars 만큼 문자를 읽어 들입니다. 중간에 라인 구분자를 만나면 중단합니다.
- N nchars : 라인 구분자를 상관하지 않고 무조건 nchars 만큼 읽어 들입니다.
- t timeout : 사용자에게 입력을 받을 때 timeout 값을 설정할 수 있습니다.

## 종료 상태값
- 0이 아닌 값 리턴하는 경우
  - read times out ( 이때는 128 이상의 값을 리턴합니다. )
  - 변수에 값을 할당할 때 오류 발생
  - -u 옵션에 사용된 유효하지 않은 FD
  - end-of-file 상태를 만났을 때
- 파일 마지막 라인에 newline 이 없으면 value 값은 정상적으로 설정되는데도 종료 상태 값은 1 이 될 수 있습니다.

