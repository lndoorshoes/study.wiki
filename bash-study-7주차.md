## Keyword Commands
- 주로 compound commmands 작성 시 사용
- ! 키워드는 명령 앞에 두어 종료 상태 값을 반전 시킬 수 있습니다.
  - "키워드 명령이 실패했을 때"라는 조건을 걸때 유용해보인다

### time
- 명령을 실행하는데 걸린 시간 표시
- { }, ( ) 그룹일 때는 모든 명령 포함
- TIMEFORMAT 환경변수를 이용해 출력 포멧 변경 가능
- 모드
  - real: 시계로 잰 것과 같다, I/O를 위해 wait, sleep한 시간 포함
  - user: user 모드에서 사용한 cpu 시간 (sleep x)
  - sys: kernel 모드에서 사용한 cpu 시간

### coproc
- 두 프로세스간 양방향 통신 지원
- command의 stdin, stdout 파이프를 통해 shell의 FD와 연결

## Compound Commands
- shell 에서는 if, case, for, while 문도 마지막에 실행된 명령의 종료 상태 값이 반환되기 때문에 하나의 command 처럼 사용될 수 있습니다
- 일반 command와 같이 파이프, redirection을 붙일 수도 있다

### 명령 구성법
1. 한줄에 하나씩
2. ;메타 문자를 사용해서 한줄에 여러 명령을
3. 파이프를 이용해 여러 명령을 순차적으로 실행 command1 | command 2
4. &&, || 를 이용한 조건부 실행
5. 명령 grouping { }, ( )
6. shell keyword를 이용한 복합 명령 구성 (조건문, 반복)


### 명령어들
구분 | 구성
-- | --
if 문 | if ... fi
case 문 | case ... esac
select 문 | select ... done
while 문 | while ... done
until 문 | until ... done
for 문 | for ... done

### 종료 상태값
- 테스트를 통과하여 진입하지 못했을 때 종료 상태값은 모두 0임
- 진입에 성공했을 때는 마지막에 실행된 명령의 종료 상태값이 사용됨
- break의 종료 상태값은 0

### 조건문
#### if
- if, elif, else, fi, then 키워드를 사용, ! 를 사용해 NOT 연산

#### case
- case, in , esac 키워드를 사용
- pattern)의 종료 문자로 ;; 사용, |를 구분자로 하여 pattern에 여러개의 값을 사용할 수 있다
- *)은 모든 매칭을 뜻하므로 default로 사용되곤 함
- 종료 문자들
  - ;& 는 다음 패턴이 매칭 되던 말던 상관없이 무조건 실행
  - ;;& 는 매칭이 되는 다음 패턴을 찾아 실행

#### select
- select, in, do, done 키워드 사용
- PS3 변수는 프롬프트 설정에 사용
- REPLY 변수는 입력한 값 저장
- select는 반복해서 입력을 받으므로 break 종료 필수

### 반복문
- shell 에서의 loop 는 10,000 번 head 프로세스가 생성돼야 한다. (사용에 유의)
  - awk 단일 프로세스 에서의 loop와의 수행 시간 비교를 해보면 큰 차이가 남을 알 수 있다  
#### while
- while, do, done 키워드 사용
- 명령이 정상 종료인한 계속 반복

#### until
- until, do, done 키워드 사용
- 테스트되는 명령이 오류일 때 계속 반복 (while ! ... 과 같다)

#### for
- for, in, do, done 키워드 사용
- in words 의 words 만큼 반복
- 프로그래밍 언어처럼 사용할 수도 있다

#### break, continue
- 반복문은 중첩 시, 명령 인수로 숫자를 추가하면 상위 반복문에 적용 시킬 수 있다!

## Special commands
### (( ))
- 산술 연산을 위한 명령으로 스트링은 다루지 않고, 숫자만 다룹니다
- 변수 이름에 $ 문자를 붙이지 않아도 됩니다
- subshell이 아닌 shell에서 실행됨
- var++, --var, a ? b : c 를 모두 사용할 수 있습니다
- 여기서는 참 거짓 판단도 0이 거짓이고 그외 숫자가 참이다.

### let
- 산술연산을 위한 명령어
- 한줄에 여러개 산술식 사용 가능
- quotes를 이용하면 공백 사용 가능

### [[ ]]
- [ 명령의 확장 버전, string pattern matching과 regex 매칭 기능 제공
- 자체 &&, || 연산자를 제공함, [ 에서 사용되는 -a(and), -o(or)은 사용 불가
- BASH_REMATCH =~ regex 매칭시에 소괄호를 이용해 캡처를 할 수 있다
  - 전체 매칭은 $BASH_REMATCH[0]
  - 첫번째 ( ) 매칭은 $BASH_REMATCH[1]에 저장

```bashaaaaa
#!/bin/bash

string=$1 
regex=$2
if [[ $string =~ $regex ]]; then
    echo "$string matches"
    for (( i = 0; i < ${#BASH_REMATCH[@]}; i++ )); do
        echo "  capture[$i]: ${BASH_REMATCH[i]}"
    done
else
    echo "$string does not match"
fi

############  실행 결과  #############

$ ./test.sh aabbxcc 'a(b{2,3})([xyz])c'
aabbxcc matches
  capture[0]: abbxc
  capture[1]: bb
  capture[2]: x
```