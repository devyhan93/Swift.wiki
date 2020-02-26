# 1.스위프트(Swift)

## 1.1.네이밍 룰(Naming Rule)
함수(function), 메서드(method), 변수(variable), 상수(constant)는 소문자로 시작하는 낙타표기법(Camel case)인 Lower Camel Case를사용한다
```
someVariableName
```
클래스(class), 구조체(struct), 열거형(enum), 익스텐션과(extension) 같은 타입(type)은 대문자로 시작하는 낙타표기법(Camel case)인 Upper Camel Case를 사용한다
```
erson, Point, Week
```
Swift는 대소문자를 구분한다

## 1.2.콘솔로그(Console Log)
스위프트에서 콘솔로그를 남기기 위한 방법은 print()와 dump()라는 함수를 제공
* print()는 단순이 문자열을 출력하는 함수
* dump()는 인스턴스의 자세한 요소(description property)까지 출력

## 1.3.문자열 보간법(String interpolation)
