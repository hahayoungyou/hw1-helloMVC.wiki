Welcome to the hw1-helloMVC wiki!
웹서버 프로그래밍 과제

 hw1-helloMVC 를 수정하여, registerform,DoRegister, registersuccess를 추가하였다.

registerform 에서는 <form action="/hw1-helloMVC/doRegister" method="post"> 을 이용하여 post를 이용하여 DoRegister servlet에서 데이터를 처리하도록 만들었고

DoRegister에서는 Customer customer = new Customer(id, password, name, gender, email);를 이용하여 객체를 생성하고  customerservice 에 있는 addcustomer method를 이용하여(service.addCustomer(customer)) id와 password와 같은 정보가 저장된 customer 객체 를 저장하고(이미 같은 아이디가 있거나 정보가 null값이 있는 경우 객체저장및 회원가입 실패, registerfail), registerSuccess로 정보를 보내서 html로 나타나게 한다.
