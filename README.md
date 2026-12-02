<div align="center">

# Design Pattern

**『헤드 퍼스트 디자인 패턴』을 읽으며 예제를 C++로 옮기고 패턴별로 정리한 노트**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Make](https://img.shields.io/badge/Makefile-6D00CC?style=flat-square&logo=gnu&logoColor=white)
![AddressSanitizer](https://img.shields.io/badge/-fsanitize=address-555555?style=flat-square)

</div>

## 소개

2024년 9월에 『헤드 퍼스트 디자인 패턴』을 읽으며 공부한 내용입니다. 책의 예제는 Java라서 42서울에서 쓰던 C++로 직접 옮겨 짰습니다. 각 폴더의 `내용 요약.md`에는 책의 배경 상황, 작동 원리, 정의, 디자인 원칙을 정리했습니다.

## 패턴별 정리

| 장 | 패턴 | 예제 | 상태 |
|:--:|:--|:--|:--|
| 1 | 전략 패턴 | `Duck`이 나는 행동(`FlyBehavior`)과 우는 행동(`QuackBehavior`)을 객체로 받아 위임 | 코드 + 정리 |
| 2 | 옵저버 패턴 | `WeatherData`(Subject)가 값이 바뀌면 등록된 디스플레이(Observer)에 `update()`로 알림 | 코드 + 정리 |
| 3 | 데코레이터 패턴 | `Espresso`, `HouseBlend` 같은 음료를 `Soy`, `Mocha`, `Whip`으로 감싸며 설명과 가격을 더함 | 코드 + 정리 |
| 4 | 팩토리 패턴 | 지역별 `PizzaStore` 서브클래스가 피자 객체 생성을 맡는 팩토리 메서드 | 정리 |
| 5 ~ 10 | 싱글턴, 커맨드, 어댑터·퍼사드, 템플릿 메소드, 반복자·컴포지트, 상태 | | 폴더만 만들어 둠 |
| 11 | 프록시 패턴 | 뽑기 기계 상태를 원격으로 확인하는 원격 프록시 | 정리 중 |

## 기억해 둘 원칙

책에서 나온 객체지향 원칙 중 이 저장소에 정리한 것들입니다.

- 바뀌는 부분은 캡슐화한다.
- 상속보다는 구성을 활용한다.
- 구현보다는 인터페이스에 맞춰서 프로그래밍한다.
- 클래스는 확장에는 열려 있고 변경에는 닫혀 있어야 한다. (OCP)
- 추상화된 것에 의존하고 구상 클래스에 의존하지 않는다. (의존성 뒤집기 원칙)

## 실행 가이드

코드가 있는 1~3장 예제를 실제로 빌드하고 실행한 화면입니다. macOS(Apple clang 21)에서 찍었습니다.

### 준비물

| 항목 | 설치 방법 | 확인 명령 |
|:--|:--|:--|
| C++ 컴파일러, make | macOS: `xcode-select --install`<br/>Ubuntu: `sudo apt install build-essential` | `c++ --version` |
| Git | macOS는 위 명령에 포함<br/>Ubuntu: `sudo apt install git` | `git --version` |

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/Design-Pattern.git
cd Design-Pattern && ls
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Design-Pattern/00-clone.png" width="720" alt="1단계: 저장소 받기">

장별 폴더가 보이면 성공입니다. 폴더 이름에 공백과 한글이 있어서 `cd`할 때는 따옴표로 감쌉니다.

### 2단계. 전략 패턴 (Makefile 있음)

```bash
cd "1. 전략 패턴"
make
./a.out
make fclean
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Design-Pattern/01-strategy.png" width="720" alt="2단계: 전략 패턴 실행">

`MallardDuck`이 꽥 소리를 내고 날다가, 실행 중에 `setFlyBehavior`로 나는 방식을 로켓 추진으로 바꿉니다. 빌드할 때 `-fsanitize=address`가 붙어 있어 메모리 오류가 있으면 실행 중에 바로 알려 줍니다. `make fclean`은 빌드 결과물을 지웁니다.

### 3단계. 옵저버 패턴

이 폴더에는 Makefile이 없어서 소스를 직접 컴파일합니다.

```bash
cd "../2. 옵저버 패턴"
c++ *.cpp -o observer
./observer
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Design-Pattern/02-observer.png" width="720" alt="3단계: 옵저버 패턴 실행">

`WeatherData`에 측정값(80, 65, 30.4)을 넣으면 등록된 `CurrentDataDisplay`가 알림을 받아 온도와 습도를 출력합니다.

### 4단계. 데코레이터 패턴

`main.cpp`가 끝날 때 `leaks a.out`을 불러 메모리 누수를 검사하므로, 실행 파일 이름을 꼭 `a.out`으로 만듭니다.

```bash
cd "../3. 데코레이터 패턴"
c++ *.cpp -o a.out
./a.out
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Design-Pattern/03-decorator.png" width="720" alt="4단계: 데코레이터 패턴 실행">

`Espresso`와, `HouseBlend`를 두유, 모카, 휘핑크림으로 차례로 감싼 음료의 설명과 가격이 나옵니다. 그 아래는 macOS `leaks` 도구의 보고서이고, 마지막 줄 `0 leaks for 0 total leaked bytes`가 누수가 없다는 뜻입니다.

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| macOS에서 `xcode-select: error: No developer tools were found` | 컴파일러가 설치되지 않은 상태입니다. `xcode-select --install`을 실행하고 설치가 끝난 뒤 다시 시도합니다. |
| 옵저버, 데코레이터 예제를 `-Wall -Wextra -Werror`로 컴파일하면 멈춤 | 옵저버는 쓰지 않는 매개변수(`unused parameter`), 데코레이터는 가상 소멸자가 없는 클래스를 `delete`하는 부분이 경고로 잡혀 오류가 됩니다. 위 명령처럼 경고 옵션 없이 컴파일하면 실행됩니다. |
| 데코레이터 예제 끝에 `leaks cannot find any existing process ... like 'a.out'` | 실행 파일 이름을 `a.out`이 아닌 다른 이름으로 만들면 나옵니다. `-o a.out`으로 다시 빌드합니다. |

## 폴더 구조

```
.
├── 1. 전략 패턴/          Duck, FlyBehavior, QuackBehavior, main.cpp, Makefile
├── 2. 옵저버 패턴/        WeatherData, CurrentDataDisplay, interface.hpp, main.cpp
├── 3. 데코레이터 패턴/    Beverage, main.cpp
├── 4. 팩토리 패턴/ ~ 11. 프록시 패턴/    내용 요약.md
└── README.md
```
