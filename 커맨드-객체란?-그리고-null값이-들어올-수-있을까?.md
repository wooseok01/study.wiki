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