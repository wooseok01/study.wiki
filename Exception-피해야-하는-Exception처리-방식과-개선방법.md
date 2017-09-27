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

