## 스프링 MVC 구조
![springmvxsimple](https://user-images.githubusercontent.com/31842965/48123625-bb11c380-e2bd-11e8-9623-8a4bcbb65ed0.png)
스프링은 많은 컨트롤러를 관리하기 위해 DispatcherServlet이라는 프론트 컨트롤러를 제공한다.<br><br>

## 스프링 MVC 등장인물
DispatcherServlet가 주인공이며 DispatcherServlet 중심으로 이야기가 펼쳐진다.<br>
* DispatcherServlet : 요청을 받아 컨트롤러에게 보내고 처리된 결과를 뷰로 전달해준다.<br>
* HandlerMapping : DispatcherServlet의 동료1. 요청 URL에 해당하는 컨트롤러를 찾아준다.
* Controller : DispatcherServlet의 부하. 요청을 처리하는 비즈니스 로직이 있으며 결과를<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
ModelAndView 객체에 잘 정리해서 DispatcherServlet에 보낸다.
* ViewResolver : DispatcherServlet의 동료2.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ModelAndView에 담긴 뷰 이름은 논리적인데 이걸 실제 jsp이름으로 바꿔준다.
<br><br>

## 스프링 MVC 과정
![springmvc](https://user-images.githubusercontent.com/31842965/48132399-bf96a600-e2d6-11e8-99ce-d34721877ebe.png)
* 스프링 컨테이너 생성 과정

  / Root 스프링 컨테이너의 생성 과정

>1. 서블릿 컨테이너는 web.xml의 리스너에 등록된 ContextLoaderListener 객체를 생성한다.
>2. ContextLoaderListener 객체는 src/main/resources/applicationContext.xml을 로딩시켜 Root 스프링 컨테이너를 구동한다.
>3. Root 스프링 컨테이너는 Service 구현 클래스나 DAO같은 비즈니스 객체를 생성한다. <br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/ 자식 스프링 컨테이너의 생성 과정

>1. 클라이언트로부터 요청이 들어온다.
>2. 컨테이너는 요청 URL을 파악하고 해당 서블릿 객체를 생성한다.
>3. 그 객체가 DispatcherServlet이라면 객체는 WEB-INF/config/presentation-layer.xml을 로딩시켜 자식 스프링 컨테이너를 구동한다.
>4. 자식 스프링 컨테이너는 컨트롤러 객체와 HandlerMapping, ViewResolver 객체를 생성한다.<br><br>

* 동작 과정
>1. DispatcherServlet은 클라이언트한테 요청 URL을 받는다.
>2. HandlerMapping 객체에 URL을 보낸다.
>3. HandlerMapping은 URL로 검색해서 나온 컨트롤러 객체를 DispatcherServlet에 보낸다.
>4. DispatcherServlet은 받은 컨트롤러 객체를 실행시킨다.
>5. 컨트롤러는 해당 메서드를 실행시키고 결과를 보낸다.
>6. DispatcherServlet은 ModelAndView 객체에서 뷰 정보를 얻어내고 해당 뷰를 실행시킨다.
>7. 뷰는 클라이언트에게 응답을 보낸다.

## 스프링 MVC 설정
* XML 설정
```xml
// web.xml
<!-- DispatcherServlet 등록 -->
<servlet>
    <servlet-name>action</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
</servlet>
<servlet-mapping>
    <servlet-name>action</servlet-name>
    <url-pattern>*.do</url-pattern>
</servlet-mapping>
```

```xml
// presentation-layer.xml
<!-- Handlermapping 등록 -->
<bean class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <props>
            <prop key="/login.do">login</prop>
        </props>
    </property>
</bean>
<!-- Controller 등록 -->
<bean id="login" class="com.springbook.view.user.login.LoginController"/>
<!-- ViewResolver 등록 -->
<bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/board/"/>
    <property name="suffix" value=".jsp"/>
</bean>
```

```java
// LoingController.java
public class LoginController implements Controller {
    @Override
    public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) {
        ...
    }
}
```

* 어노테이션 설정

>@Controller : 컨트롤러 클래스에 적용. 이때는 POJO 형태로 인터페이스 구현하지 않는다.<br>
>@RequestMapping : HandlerMapping 대체. 각 URL에 해당하는 컨트롤러 메서드에 적용<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
같은 URL은 http 메서드 종류에 따라 각각 다른 메서드를 지정할 수도 있다.<br>
>@ModelAttribute : 커맨드 객체의 이름을 설정한다.<br>
(커맨드 객체 : 컨트롤러 메서드의 인자로 받는 VO객체. 컨테이너가 알아서 VO 객체를 생성하고 입력값을 셋팅해서 넘겨준다)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
>@ModelAttribute이 설정된 메서드는 @RequestMapping 메서드보다 먼저<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
호출되므로 모델에 미리 데이터를 저장하고 @RequestMapping 메서드를<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
거쳐서 View에서 사용할 수 있다.<br>
```java
// LoingController.java
@Controller
public class LoginController {
    @RequestMapping(value="/login.do", method=RequestMethod.GET)
    public String loginView(@ModelAttribute("user") UserVO vo) {
        // 로그인 화면
    }

    @RequestMapping(value="/login.do", method=RequestMethod.POST)
    public String login(UserVO vo, UserDAO dao) {
        // 로그인 후 인증 처리
    }
}
```

```jsp
// login.jsp
<input type="text" name="id" value="${user.id}"/>
```

>@RequestParam : requsest 객체에서 커맨드 객체(VO)에 해당하지 않는 파라미터를<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
뽑아낼 때 사용한다.<br>
>@SessionAttributes : 모델에 저장되는 데이터를 세션에도 자동 저장시킨다.

```java
// BoardController.java
@Controller
@SessionAttributes("board")
public class BoardController {
    @RequestMapping("/getBoardList.do")
    public String getBoardList(
        @RequestParam(value="searchCondition", defaultValue="TITLE", required=false) 
        String condition, BoardDAO dao, Model model) {
        model.addAttribute("board", dao.getBoard(vo));
        ...
    }
}
```
