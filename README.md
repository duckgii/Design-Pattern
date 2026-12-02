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

## 실행

전략 패턴 폴더에는 Makefile이 있습니다. AddressSanitizer(`-fsanitize=address`)를 켜고 빌드해 메모리 오류를 함께 확인합니다.

```bash
cd "1. 전략 패턴"
make
./a.out
```

다른 폴더는 소스를 직접 컴파일합니다.

```bash
cd "2. 옵저버 패턴"
c++ *.cpp -o a.out && ./a.out
```

## 폴더 구조

```
.
├── 1. 전략 패턴/          Duck, FlyBehavior, QuackBehavior, main.cpp, Makefile
├── 2. 옵저버 패턴/        WeatherData, CurrentDataDisplay, interface.hpp, main.cpp
├── 3. 데코레이터 패턴/    Beverage, main.cpp
├── 4. 팩토리 패턴/ ~ 11. 프록시 패턴/    내용 요약.md
└── README.md
```
