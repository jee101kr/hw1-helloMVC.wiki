Welcome to the hw1-helloMVC wiki!

Servlet 웹 애플리케이션 과제

웹 프레임 워크1(O반)
1592075 지서우

새롭게 추가된 파일은 총 3개가 있습니다.
1. registerForm.jsp 
- 기존의 loginForm.jsp 파일을 참고해 id, password, name, gender, email을 받는 폼을 만들어주고, 이에 대한 action을 doRegister로 줍니다.
** 성별 부분은 input type을 radio로 주어서 선택할 수 있게끔 합니다.

2. DoRegister.java
- 기존의 DoLogin.java 파일을 이용하지만, registerForm에서 받아온 다섯가지의 정보들을 새 Customer 객체를 만들어 그 객체에 모두 저장하고, CustomerService 클래스의 addCustomer함수를 이용해 회원정보를 저장해 줍니다. 추가적으로, 저장 후의 페이지를 registerSuccess.jsp 로 설정해주고, registerSuccess.jsp에서 회원정보들을 출력해 줄 수 있게 request.setAttribute를 사용합니다.

3. registerSuccess.jsp
- DoRegister.java에서 받아온 회원정보들을 출력해주고, home page로 돌아갈 수 있는 url을 표시해줍니다.