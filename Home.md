# Swift

## 1.1.코드 주석
대부분의 다른 프로그래밍 언어와 마찬가지로 [스위프트(Swift)](Swift_info)를 사용하면 comment 라고하는 코드를 사용하여 코드를 문서화 할 수 있습니다 . 이를 통해 코드와 함께 직접 텍스트를 작성할 수 있으며 [컴파일러(compiler)](Compiler)에서는이를 무시합니다.

주석을 작성하는 첫 번째 방법은 다음과 같습니다.
```
// 이것은 주석입니다. 실행되지 않습니다.
```
이것은 한 줄 주석 입니다. 단락을 작성할 수 있도록 다음과 같이 쌓을 수 있습니다.
```
// 이것은 또한 주석입니다. 
// 여러 줄 이상.
```
그러나 여러 줄에 걸쳐 주석을 작성하는 더 좋은 방법이 있습니다.
```
/ * 이것은 또한 주석입니다.
   많은 이상 ...
   많은...
   많은 줄. * /
```
이것은 여러 줄 주석 입니다. 시작은로 표시되고 `/*`끝은로 표시됩니다 `*/`. 

* Lower Camel Case : function, method, variable, constant<br/>
ex) some variableName

* Upper Camel Case : type(class, struct, enum, extension ...<br/>
ex) Person, Point, Week

* Swift는 대소문자를 구분한다
