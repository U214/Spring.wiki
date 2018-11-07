## IoC(Inversion of Control - 제어의 역전)
일반적인 흐름은 내가 만든 코드가 외부 라이브러리를 호출하겠지만<br>
IoC의 흐름은 거꾸로 외부 라이브러리가 내 코드를 제어하는 것이다.<br><br>
IoC는 라이브러리와 프레임워크를 떠올리면 이해하기 쉽다.<br>
라이브러리는 내가 직접 라이브러리를 호출하지만 프레임워크는 프레임워크가 내 코드를 호출한다.<br>
사실상 프레임워크가 IoC인 것이다.<br><br>

## IoC 컨테이너
내가 아니라 컨테이너가 직접 객체의 생성과 의존성을 관리해준다.<br>
(스프링 컨테이너, 서블릿 컨테이너, EJB 컨테이너 등)<br>
<br>

## 스프링 컨테이너 종류
BeanFactory : IoC 기능을 정의하는 가장 기본적인 컨테이너. 지연 로딩 방식<br>
└ ApplicationContext : BeanFactory가 제공하는 것에 AOP, 트랜잭션 관리, 다국어 처리등<br> 
&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;다양한 기능을 제공. 즉시 로딩 방식<br>
&nbsp;&nbsp;&nbsp;├ GenericXmlApplicationContext : 사용자가 직접 생성하는 컨테이너<br>
&nbsp;&nbsp;&nbsp;└ XmlWebApplicationContext : 웹기반 스프링 애플리케이션 개발용<br>
<br>

## 스프링에서 지원하는 IoC
- Dependency Lookup (DL) : 컨테이너에 생성되어있는 객체를 검색해서 가져오는 방법<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(코드 수정 필요)<br>
```java
AbstractApplicationContext factory = new GenericXmlApplicationContext("applicationContext.xml"); 
TV tv = (TV)factory.getBean("tv");
```
- **Dependency Injection (DI)** : 컨테이너가 설정 파일에 등록된 정보를 바탕으로 객체간의<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;의존 관계를 처리해주는 방법<br><br>
/ 생성자 인젝션

```java
// SamsungTV.java
public class SamsungTV implements TV {   
    private Speaker speaker;

    public SamsungTV(Speaker speaker) {  
        this.speaker = speaker;
    }
}
```
```xml
// applicationContext.xml
<bean id="tv" class="my.SamsungTV">
    <constructor-arg ref="sony"/>
</bean>
<bean id="sony" class="my.SonySpeaker"/>
```
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/ 세터 인젝션   
   
```java
// SamsungTV.java
public class SamsungTV implements TV {   
    private Speaker speaker;

    public SamsungTV() { }

    public void setSpeaker(Speaker speaker) {  
        this.speaker = speaker;
    }
}
```
```xml
// applicationContext.xml
<bean id="sony" class="my.SonySpeaker"/>
<!-- 방법1 -->
<bean id="tv" class="my.SamsungTV">
    <property name="speaker" ref="sony"/>
</bean>
<!-- 방법2(p 네임스페이스 사용) -->
<bean id="tv" class="my.SamsungTV" p:speaker-ref="sony"/>
```

## 어노테이션 설정
과도한 XML 설정은 내용이 방대해서 부담스럽다.<br>
변경될 여지가 있는 객체는 XML, 그렇지 않은 것은 어노테이션으로 설정하는게 좋다.<br>
* @Component("id") : 빈 설정
* @Autowired : 의존해야되는 객체 설정
* @Service : 비즈니스 로직을 처리하는 Service 클래스
* @Repository : DAO 클래스
* @Controller : 컨트롤러 클래스
