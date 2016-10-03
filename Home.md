Welcome to the Homework wiki!

첫번째 과제에 대한 프로그램 구조 설명입니다.
------------------------------------------------------------------------------------------------------------------------
교수님께서 설명해주신 MVC로 구조를 만들어서 프로그램이 돌아가게끔 만들어 줍니다.
동영상에 나오듯이 lombok을 이용하면 getter와 setter에 대한 메소드를 직접 만들지 않아도 됩니다.
코드를 실행시키기 위해서 Model, View, Controller를 만들어 줍니다.
* Model속성에 Customer servlet을 만들어 줍니다.
Customer servlet에는 데이터를 받기 위해서 
public이 아닌 private으로 String 타입을 받아줍니다.
* View속성에는 jsp파일로 error.jsp와 help.jsp, help.jsp, loginfail.jsp, loginform.jsp, registerform.jsp, registersuccess.jsp
success.jsp을 만들어 줍니다.
loginfail은 잘못 로그인을 했을 때 나오게 해주는 역할을 합니다.
help는 도움말 역할입니다.
loginform은 로그인을 할 때 아이디와 패스워드를 입력하게 해주는 창을 띄워줍니다.
registerform은 회원가입을 하는 창을 띄워줍니다.
registerform에는 성별을 구별하게끔 만들어 주는데 이 때 checkbox를 input type으로 받으면 여러개의 선택이 가능하기 때문에
radio로 input type을 받으면 두 개의 선택지중 하나를 선택할 수 있습니다.
registersuccess는 회원가입이 성공했을 때의 창을 띄워줍니다.
success는 로그인이 성공을 했을 때 회원가입을 할 때의 개인정보를 보여줍니다.
* Controller속성에는 DoLogin, DoRegister, Home servlet이 있습니다.
DoLogin과 DoRegister은 get 메소드를 이용해서 사용자가 입력하는 데이터를 받습니다.
Home은 로그인을 선택하거나, 회원가입을 선택할 수 있는 창을 띄워줍니다.
--------------------------------------------------------------------------------------------------------------------------