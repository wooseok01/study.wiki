# 커맨드 객체
커맨드 객체란 클라이언트가 보내주는 파라미터가 자동으로 담겨서 반환되는 객체를 말한다. 이는 자동 객체 변환이라는 말로도 이해할 수 있는데 MVC에서 가장 큰 핵심 기술 중에 하나라고도 이야기 할 수 있다.

## 그러면 커맨드 객체는 어떻게 동작하는 걸까?
그 동작 구조를 알기 위해서는 @ModelAttribute와 @RequestMappging 이라는 두개의 어노테이션에 대해서 알 필요가 있다.
### @RequestMapping
* @RequestMapping 어노테이션은 클라이언트가 보내는 request요청에 담겨진 key=value 구조에서 특정한 key에 해당하는 value를 바로 가져오기 위한 용도로 쓰인다. 예전에 servlet에서 request.getParameter("~") 와 같은 기능을 한다고 생각할 수 있다.

### @ModelAttribute
* @ModelAttribute는 조금 복잡하다. 필자가 이해한 것을 기준으로 설명을 하도록 하겠다.(틀릴 가능성도 있다..) 이 어노테이션이 붙은 객체(model)는 클라이언트가 보낸 여러개의 데이터중에서 객체의 멤버로 자동으로 할당을 해주는 역할을 한다. 이렇게 클라이언트가 보내는 파라미터가 직접 객체와 연결되어 마지막에는 파라미터의 값이 모두 할당된 객체를 리턴하기 방식 자체가 커맨드 패턴이기 때문에 우리는 커맨드 오브젝트라는 이름으로도 잘 알고 있는 것이다.

* 그러면 커맨드 오브젝트 == @ModelAttribute인가? 조금 다르다고 생각한다. Spring을 사용해서 Controller 작업을 조금이라도 개발해본 적이 있는 사람이라면 아래와 같은 코드의 내용은 쉽게 찾아볼 수 있을 것이다.

<pre><code>
    @RequestMapping("/login")
    public String userLogin(User user, Model model){
        if( userService.login(user) ) {
            return "user-main";
        }
        return "home";
    }
</code></pre>

* 위의 코드는 사용자가 로그인이 성공하면 main으로 가고 그렇지 않은 경우에 다시 home으로 리다이렉팅하는 내용의 코드이다. 위의 코드 내용에서 @ModelAttribute라는 어노테이션은 어디에서도 찾아볼 수 없다. 하지만 위의 내용에서 user라는 모델의 멤버와 동일한 이름으로 클라이언트가 request에 내용을 담아서 보내주게 되면 우리는 클라이언트가 보내준 내용이 user안에 담겨서 Controller에 들어오는 신기한 상황을 확인할 수 있다. 그러면 @ModelAttribute라는 어노테이션이 자동으로 생략이 가능한가보다! 라고 생각할 수 있는데 정확하게 이야기 하자면 이는 Spring-mvc가 제공하고 있는 데이터 바인딩 기술로 인해서 user객체 안에 해당 내용이 담기는 과정이다. 물론 @ModelAttribute를 user객체 앞에 붙여도 동일한 효과를 보는 것은 맞다. 하지만 저런 데이터 바인딩 기술이 @ModelAttribute라고 보기에는 어렵다는 것이 필자가 공부하면서 내린 결론이다.

* spring-mvc의 데이터 바인딩 기술은 위의 예시에서 User객체를 예로 들어 설명하면 해당 url로 요청이 들어오게 되면 Spring-mvc는 기본적으로 User라는 객체의 default생성자를 호출해서 객체 인스턴스를 만들고 request에서 들어온 파라미터와 User안의 멤버 변수들과의 이름을 매칭하고 매칭되는 파라미터를 setter 함수를 이용해서 1:1로 맵핑하고 최종적으로 user라는 객체를 반환하게 되는 것이다.

### 그러면 커맨드 객체는 Null일 수 있을까?
* 공부하기 전에 필자는 Controller에서 커맨드 객체를 사용하고 있었음에도 불구하고 커맨드 객체가 null일 수 있다고 굳게 믿었다. 결론부터 말하면 default생성자가 private로 막혀있거나 다른 사용자 생성자를 만들고 default 생성자를 만들지 않은 경우 자바는 자동으로 default 생성자를 만들어주지 않기 때문에 Exception을 발생할 수는 있을지 모르지만 Controller를 통해서는 null값이 들어올 수 없다고 결론을 내렸다.
