## 컨트롤러, 뷰, 모델 정의
* 컨트롤러 : 비즈니스 로직
* 뷰 : 사용자가 보는 화면을 제공하며 마크업을 사용한다. 
* 모델 : DB와 연동하면서 DB에서 얻어온 데이터가 저장된다.
    - DTO(Data Transfer Object) : 레이어 간에 데이터를 전달하는 객체<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;데이터를 하나 하나 주고 받으면 비용이 많이 드므로 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;필요한 데이터를 한번에 전달하기 위해 사용한다. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Map이나 VO형태로 쓰인다.
    - DAO(Data Access Object) : 직접 DB랑 연동해서 데이터에 접근하는 객체<br><br>


## Model 1 구조
![model1](https://user-images.githubusercontent.com/31842965/48104370-95ad9700-e276-11e8-96ba-e3399e5bc968.png)
JSP에 자바 코드(컨트롤러)와 마크업 코드(뷰)가 뒤섞여있어 복잡해지지만 구조가 단순해서 단순한 프로젝트 개발에 적합하다.<br><br>


## Model 2 구조
![model2](https://user-images.githubusercontent.com/31842965/48104374-99411e00-e276-11e8-8f9b-727f2c7511e3.png)
모델1에서 JSP의 자바코드를 서블릿으로 분리시키면 모델2 구조가 된다.<br>
비즈니스 로직과 뷰가 분리되므로 보기 편하고 개발할때 분업하기 쉬워졌다.<br>
그런데 컨트롤러 하나가 모든 요청을 처리하게 되면 코드가 복잡해진다.<br> 