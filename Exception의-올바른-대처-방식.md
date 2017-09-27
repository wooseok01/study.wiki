# Exception 처리를 해야 하는 경우
* Exception은 에러 발생의 경우에 따라서 다른 처리 방식을 둬야 하거나 치명적인 오류로 인해 시스템이 abort되는 현상을 막기 위한 경우에 해당 예외를 핸들링한다.
**가장 좋은 방식은 Exception이 발생하지 않도록 개발을 하는 것이다.**

# Exception과 Error
![Exception의 흐름](http://www.nextree.co.kr/content/images/2016/09/Exception-Class.png)
_출처 : [http://www.nextree.co.kr/p3239/](NEXTree)_

## Error
* 어플리케이션 레벨의 문제가 아닌 시스템에서 비정상적인 상황이 발생했을 경우에 나타나는 예외 상황으로써 어플리케이션 레벨에서 잡아도 대처할 수 있는 방법이 없기 때문에 개발자가 개발 단계에서 plan-B를 생각할 수 없다.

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
<pre><code>
int maxretry = MAX_RETRY;  
while(maxretry -- > 0) {  
    try {
        // 예외가 발생할 가능성이 있는 시도
        return; // 작업성공시 리턴
    }
    catch (SomeException e) {
        // 로그 출력. 정해진 시간만큼 대기
    } 
    finally {
        // 리소스 반납 및 정리 작업
    }
}
throw new RetryFailedException(); // 최대 재시도 횟수를 넘기면 직접 예외 발생 
</code></pre>

* 이는 예외가 발생한 경우에 해당 예외 상황을 벗어나서 시스템을 정상범위 안에서 동작할 수 있도록 처리하는 방식이다. 그 대표적인 예가 바로 위에서 설명한 TimeoutException과 같은 경우인데 보통 네트워크를 통해서 통신을 해야 하는 비지니스 로직은 네트워크 상태가 불안하다고 해서 바로 Exception을 발생시키지 않고 정해진 재도전 횟수를 가지고 예외가 발생할때 연결을 재시도하게 된다.

### 예외처리 회피 방식
<pre><code>
public void add() throws SQLException {  
    ... // 구현 로직
}
</code></pre>

* 예외처리 회피는 예외가 발생하거나 발생할 수 있는 부분에서 try-catch를 이용해서 Exception을 다루지 않고 외부에서 따로 다루기 위해서 Exception을 밖으로 보내버리는 방식이다. 위를 예로 들면 SQLException이 발생하는 구간은 add()이지만 SQLException에 대한 처리는 add를 호출하는 쪽에서 처리하게끔 하겠다! 라는 의미이다. 따라서 add에서 SQLException이 발생하게 되면 add은 더이상 코드를 수행하지 않고 바로 밖으로 나가버리게 된다.

* 주의해야 하는 점은 무의미한 throws를 지.양! 해야 한다는 것이다. 대부분의 개발자들이 Checked Exception을 try-catch로 감싸주는 것이 귀찮다는 이유로 명확한 Exception을 던져주지 않고 최상위 Exception 클래스를 throws하는 경우가 있는데 이는 매우 안좋은 방식이다. 

### 예외의 전환 방식
<pre><code>
int maxretry = MAX_RETRY;  
while(maxretry -- > 0) {  
    try {
        // 예외가 발생할 가능성이 있는 시도
        return; // 작업성공시 리턴
    }
    catch (TimeoutException e) {
        throw new CustomException("다른 Exception으로 전환");
        // 로그 출력. 정해진 시간만큼 대기
    } 
    finally {
        // 리소스 반납 및 정리 작업
    }
}
</code></pre>

* 예외 전환 방식은 위에서 본 방식처럼 발생한 Exception이 아닌 다른 Exception으로 바꿔서 throw를 하는 경우이다. 위의 예시와는 다르지만 가장 대표적인 예가 데이터베이스에 insert 하는 과정에서 중복 키를 확인하는 부분과 insert sql자체의 문제를 구분하는 경우인데 이는 모두 SQLException을 뱉는다. 그러면 개발자는 에러의 내용만 보고 그 상황을 명확하게 인지할 수 없다는 단점 때문에 대부분의 개발자들이 SQLException을 상속받은 특정한 Exception에 발생한 Exception의 타입을 명확하게 적어주는 경우가 많다. 

## Transaction과 Exception
* Spring을 사용하는 사람이라면 Service 로직에서 @Transactional 어노테이션을 붙여본적이 있을것이다.
기본적으로 Transactional을 통해서 Rollback이 가능한 Exception은 Unchecked-Exception 즉 RuntimeException을 상속받고 있는 Exception의 경우이다. 왜 Checked-exception은 rollback을 시켜주지 않는걸까?

* 기본적으로 Checked-Exception의 개념은 특정한 에러가 발생해서 이는 반드시 해결을 해야만 하는경우이다. 예를 들면 파일이 없는데 해당 파일을 읽고자 한다거나 해당 경로가 없는데 해당 경로에 파일을 쓰려고 한다면 이는 분명히 에러를 해결해 주어야 하는 경우이다. 따라서 Transaction에서도 Checked-Exception의 경우에는 해당 예외를 밖으로 뱉어서 개발자가 이에 빨리 대처할 수 있도록 하는 것에 초점을 맞추고 있기 때문에 rollback을 시키지 않는다. 

* 만약에 checked-exception이 발생하는 경우에도 rollback을 시키고 싶다고 한다면 해당 Checked-Exception을 Unchecked-Exception으로 전환해서 throw를 해주는 것도 좋은 방법이 될 수 있다. 

참고 
1. [NEXTree](http://www.nextree.co.kr/p3239/)
2. 토비의 스프링 3.1 vol1 스프링의 이해와 원리 4장 예외