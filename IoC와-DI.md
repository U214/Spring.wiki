## IoC(Inversion of Control - 제어의 역전)
일반적인 흐름은 내가 만든 코드가 외부 라이브러리를 호출하겠지만<br>
IoC의 흐름은 거꾸로 외부 라이브러리가 내 코드를 제어하는 것이다.<br><br>
IoC는 라이브러리와 프레임워크를 떠올리면 이해하기 쉽다.<br>
라이브러리는 내가 직접 라이브러리를 호출하지만 프레임워크는 프레임워크가 내 코드를 호출한다.<br>
사실상 프레임워크가 IoC인 것이다.<br><br>

## 스프링이 지원하는 IoC
* Dependency Lookup (DL) : 컨테이너에 생성되어있는 객체를 검색해서 가져오는 방법<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(코드 수정 필요)
* **Dependency Injection (DI)** : 컨테이너가 설정 파일에 등록된 정보를 바탕으로 객체간의<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;의존 관계를 처리해주는 방법(생성자 인젝션, 세터 인젝션)

