# Exception 처리를 해야 하는 경우
* Exception은 에러 발생의 경우에 따라서 다른 처리 방식을 둬야 하거나 치명적인 오류로 인해 시스템이 abort되는 현상을 막기 위한 경우에 해당 예외를 핸들링한다.
**가장 좋은 방식은 Exception이 발생하지 않도록 개발을 하는 것이다.**

# Exception과 Error
![Exception의 흐름](http://www.nextree.co.kr/content/images/2016/09/Exception-Class.png)
_출처 : [http://www.nextree.co.kr/p3239/](NEXTree)_

## Exception
* Exception은 Throwable 클래스를 상속받고 있으며 개발자가 구현하는 로직에서 발생하는 예외상황이다. 따라서 Error와는 다르게 어떤 상황에서 예외상황이 발생하는가에 대한 것을 개발자가 예측하고 미리 대비할 수 있다. Exception에는 Checked Exception과 Unchekced Exception의 두가지 종류로 나뉘게 된다.

### Unchecked Exception
![Check와 Uncheck](http://www.nextree.co.kr/content/images/2016/09/exception-table.png)
_출처 : [http://www.nextree.co.kr/p3239](NEXTree)_

* Uncheck Exception은 RuntimeException을 상속받고 있는 클래스로 check와 Uncheck를 구분하는 척도이며 명시적인 처리를 강제하지 않기 때문에 개발자가 try-catch로 해당 코드 블락을 감싸주지 않아도 문제가 없다. 
대표적인 예가 NullPointerException과 IllegalArgumentException이다. 

* 왜 RuntimeException은 Check를 하지 않아도 무방한 것일까? 
RuntimeException이 발생하는 조건을 그 이유로써 설명할 수 있다. RuntimeException은 특정한 상황에서 반드시 발생하는 것이 아니며 개발자가 미리 예측하면 충분히 방지할 수 있는 실행 시점에서 발생하는 논리적인 예외상황이기 때문에 굳이 try-catch를 이용해서 해당 코드 블락을 감싸주어야 할 필요가 없다. 
'위에서도 이야기 했지만 Best는 예외가 발생하지 않도록 개발하는 것이다.'

### Checked Exception

* Checked Exception은 컴파일 단계에서 명확하게 Exception의 체크가 가능한 것을 말하며 이는 반드시 try-catch문을 이용해서 해당 코드 블락을 감싸주거나 throws를 통해서 상위로 예외를 던져주어야 한다. 이는 개발자의 부주의함 때문에 발생하는 부분말고도 시스템적으로 어쩔 수 없이 생기는 예외 상황이 있다. 예를 들면 네트워크 장애를 통해서 발생되는 TimeoutException과 같은 것들인데 이런 경우에는 반드시 시스템이 정상적으로 동작할 수 있도록 하기 위해서 plan-b를 만들어서 대처해야만 한다.

## 예외처리의 방식

1. 예외 복구 방식
* 이는 예외가 발생한 경우에 해당 예외 상황을 벗어나서 시스템을 정상범위 안에서 동작할 수 있도록 처리하는 방식이다. 그 대표적인 예가 바로 위에서 설명한 TimeoutException과 같은 경우인데 보통 네트워크를 통해서 통신을 해야 하는 비지니스 로직은 네트워크 상태가 불안하다고 해서 바로 Exception을 발생시키지 않고 정해진 재도전 횟수를 가지고 예외가 발생할때 연결을 재시도하게 된다.\n


