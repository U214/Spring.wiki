## AOP(Aspect-Oriented Programming - 관점지향프로그래밍)
>횡단 관심 : 메서드마다 공통으로 등장하는 부가적인 코드(ex 로그)<br>
>핵심 관심 : 핵심 비즈니스 로직<br>

이 두 관심을 각각 분리하는게 AOP다.<br><br>
실제로 구현하는 메서드에는 실질적인 로직으로만 이루어지므로<br>코드가 간결해지고 응집도가 높아진다.<br><br>

![aop](https://user-images.githubusercontent.com/31842965/48055657-7588c400-e1f3-11e8-9acd-273a5c00cfba.png)

* JointPoint : 일반적인 비즈니스 메서드
* Pointcut : JointPoint 중에서 공통 기능이 필요한 것들(필터링된 JointPoint)
* Advice : 공통 기능 메서드
* Weaving : Pointcut 메서드가 호출될 때 Advice가 삽입되는 과정
* Aspect : AOP의 핵심으로 어떤 Pointcut에 어떤 Advice를 삽입할지 결정한다.  
<br><br>
## 어드바이스의 동작 시점
* Before : 비즈니스 로직 실행 전
* After : 비즈니스 로직 실행 후
* After Returning : 비즈니스 로직이 성공적으로 리턴될 때
* After Throwing : 비즈니스 로직이 실행 중에 예외가 발생했을 때
* Around : 비즈니스 로직 전후 둘다
<br><br>
## 스프링 AOP 설정
* XML 설정
```xml
// applicationContext.xml
<!-- 어드바이스 객체 -->
<bean id="log" class="com.springbook.biz.common.LogAdvice"/>
<!-- AOP 설정 부분 -->
<aop:config>
    <!-- 포인트컷 지정 -->
    <aop:pointcut id="getPointcut" expression="execution(* com.springbook.biz..*Impl.get*(..))"/>
    <!-- 애스팩트 설정 -->
    <aop:aspect ref="log">
        <!-- 이때 method는 어드바이스 객체의 메서드 -->
        <aop:before pointcut-ref="getPointcut" method="printLog"/>
    </aop:aspect>
</aop:config>
```
<br>
* 어노테이션 설정

```xml
// applicationContext.xml
<aop:aspectj-autoproxy></aop:aspectj-autoproxy>
```

```java
// LodAdvice.java
@Service
@Aspect
public class LogAdvice() {
    // 포인트컷
    @Pointcut("execution(* com.springbook.biz..*Impl.get*(..))")
    public void getPointcut(){ }

    // 어드바이스
    @Before("getPointcut()")
    public void printLog() {
        System.out.println("log");
    }
}
```
