category 샘플
==
    INSERT INTO category(category_name)
    VALUES('자바');

    INSERT INTO category(category_name)
    VALUES('스프링');


----------------------------------



article 샘플
==================================

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring 쉽게 시작하기', 'mama80' , now(), 2);_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring 쉽게 시작하기', 'java-admin' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring 쉽게 시작하기', 'java-admin' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring Framework 기본 개념', 'fafa90' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES(' Spring〃스프링 장점 (1) DI <property/constructor> 정리', 'fafa90' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('세 가지 DI 컨테이너로 향하는 저녁 산책', 'fafa90' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('간단한예제, 의존과 스프링DI', 'mama80' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('  Spring AOP (개념, 용어, 원리, 포인트컷 표현식, JoinPoint API)', 'mama80' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring 레퍼런스 8장 스프링의 관점 지향 프로그래밍 ', 'mama80' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring 레퍼런스 13장 JDBC를 사용한 데이터 접근 'dpudpu' , now(), 2);`_

_`INSERT INTO article(title, name, regdate, category_id)`_
_`VALUES('Spring JDBC  ', 'dpudpu' , now(), 2);`_

---------------------------------------------------------------



content 샘플
==========================


_`INSERT INTO content(article_id, content)`_
_`VALUES(1, '시작하기 전에..`_
_`먼저 위 용어들이 각각 무엇인지 알아봅시다.`_
_`<h1>Spring</h1>`_
_`자바로 만들어진 웹 어플리케이션 프레임워크입니다. 안정적이고 높은 성능이 장점입니다.`_
_`Tomcat`_
_`jsp와 자바 서블릿을 실행할 수 있는 환경을 제공하는 웹 서버입니다.`_
_`MyBatis`_
_`SQL을 맵핑하여 사용할 수 있도록 해주는 프레임워크입니다. iBatis에서 파생됐습니다.`_
_`Jade`_
_`원래는 nodejs에서 사용되는 템플릿 엔진입니다. HTML과 달리 닫는 태그가 없고 jsp에는 없는 템플릿 상속을 지원합니다.');`_



_`INSERT INTO content(article_id, content)`_
_`VALUES(2,  'Spring Framework 소개`_

_`스프링 프레임워크는 어떤 플랫폼에서도 종합적인 프로그래밍과 자바 기반의 현대 엔터프라이즈 어플리케이션의 Configuration Model을 제공한다. 스프링의 핵심요소는 어플리케이션 단위의 인프라를 제공한다는 것입니다. 스프링은 기업용 어플리케이션의 plumbing에 초점을 맞추고 있습니다. 그래서 개발팀은 특정 배포 환경에서 불필요한 시도없이 어플리케이션의 비지니스 로직에 초점을 맞출 수 있습니다.`_

_`Spring Framework 정의`_

_`자바(JAVA) 플랫폼을 위한 오픈소스(Open Source) 어플리케이션 프레임워크`_
_`자바 엔터프라이즈 개발을 편하게 해주는 오픈 소스 경량급 애플리케이션 프레임워크`_
_`자바 개발을 위한 프레임워크로 종속 객체를 생성해주고, 조립해주는 도구`_
_`POJO(Plain Old Java Object) BEAN CONTAINNER`_
_`Spring Framework 특징`_

_`크기와 부하의 측면에서 경량`_
_`제어 역행(IoC)를 통하여 어플리케이션의 느슨한 결합을 도모`_
_`관점지향(AOP) 프로그래밍을 위한 풍부한 지원을 함.`_
_`어플리케이션 객체의 생명주기와 설정을 포함하고 관리한다는 점에서 일종의 컨테이너라고 할 수 있음.`_
_`간단한 컴포넌트로 복잡한 어플리케이션을 구성하고 설정할 수 있음.`_
_`스프링의 주요 컴포넌트(springframework 참조)`_

_`아래의 용어에 대한 설명은 별도의 장에서 세부적으로 진행하도록 하겠습니다.`_

_`Plain Object Java  Object : 기본적으로 사용자가 만들어낸 객체를 의미함. 스프링은 사용자가 만들 객체들에 대해서도 라이프사이클 관리를 위임해서 수행하며, 이들의 조합으로 어플리케이션을 만들 수 있음.`_
_`AOP : 관점지향형 프로그램으로 사용자들이 트랜젝션 처리/로깅/예외 처리들의 로직을 공통으로 처리할 수 있는 기능을 지원함. 해당 기능을 잘 사용하면 비지니스로직와 기타 공통모듈이 섞이는 것을 방지하여 비지니스 로직에 집중할 수 있도록 합니다.`_
_`PSA(Portable Service Abstraction) : 스프링은 다른 여러 모듈을 사용함에 있어서 별도의 추상화 레이어를 제공합니다. 예를 들어 JPA를 사용할 때에서 Spring JPA를 사용하여 추상화 하므로 실제 구현에 있어서 Hibernate를 사용하든 EclipseLink를 사용하든 사용자는 이 모듈의 의존 없이 프로그램에 집중할 수 있습니다.');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES( 3,  '스프링 프레임워크에서 DI는 아래 URL에 정말 자세하게 잘 나와있다.`_

_`아래 URL부터 10개의 강의를 보면 DI에 대해서 어느정도 충분한 이해가 가능할 것이다.`_

_`http://expert0226.tistory.com/189`_

_`(이 포스팅은 아래 강의를 개인적인 목적으로 정리한 것이기 때문에 집약적이다. 가능하면 아래 URL의 강의를 보기 바란다.)`_







_`DI . Dependcy Injection 의존성 주입. DI를 들어가기 전에, 의존성이라는 말부터 한번 보자`_

_`출처: `_

_`http://limmmee.tistory.com/14`_

 _`[심플하게 개발]');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES( 4,  '`_

_`**저번글에서 스프링 프레임워크의 MVC 모델을 그림으로 정리해보면서 왜 사용하는지 필요성을 느끼게 됬는데요.** **이번 포스팅에서** **스프링의 장점을 알아보려 했다가 방대한 양을 느끼고, 전부 정리할 시간적 여유가 없어 게시판 만들기 프로젝트에 필요한 DI 와 AOP에 대해서만 살펴보도록 하겠습니다.** `_



_`**스프링을 공부하면서 알게된 DI가 도대체 무엇인지..** **Dependency Injection의 약자라고 하지만, 한글로 번역한 의존성 주입이라는 말만 들어도 이해하기 정말 어렵네요. 평소에 거의 듣지 못하는 단어라 생소하기만 합니다.**`_



_`**그래서 글의 순서를 (1) 프로그래밍에서 의존성이 무엇인지 알아보고, (2) 스프링에서 DI 기능, (3) DI 설정방법에 대해 정리하도록 방향을 잡았습니다.**`_

_`출처: `_

_`https://hunit.tistory.com/186`_

 _`[Ara Blog]`_

_`');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES(5 ,  '애플리케이션 코드를 작성할 때, 특정기능이 필요하면 라이브러리를 호출하여 사용하곤 합니다. 프로그램의 흐름을 제어하는 주체가 애플리케이션 코드인 셈이지요. 하지만 프레임워크(Framework) 기반의 개발에서는 프레임워크 자신이 흐름을 제어하는 주체가 되어, 필요할 때마다 애플리케이션 코드를 호출하여 사용합니다.`_

_`프레임워크에서 이 제어권을 가지는 것이 바로 컨테이너(Container)입니다. 객체에 대한 제어권이 개발자로부터 컨테이너에게 넘어가면서 객체의 생성부터 생명주기 관리까지의 모든 것을 컨테이너가 도맡아서 하게됩니다. 이를 일반적인 제어권의 흐름이 바뀌었다고 하여 IoC(Inversion of Control : 제어의 역전)라고 부릅니다.`_

_`## 1. DI(Dependency Injection)이해하기`_

_`여기서 좀 더 자세히 들어가 DI라는 개념을 살펴봅니다. DI는 클래스 사이의 의존관계를 빈 설정 정보를 바탕으로 컨테이너가 자동적으로 연결해주는 것을 말합니다. 개발자들은 제어를 담당할 필요없이 빈 설정 파일에 의존관계가 필요하다는 정보만 추가해주면 됩니다. 그러면 오브젝트 레퍼런스를 외부(Container)로부터 주입 받아서, 실행 시에 동적으로 의존관계가 생성됩니다. 결국 컨테이너가 흐름의 주체가 되어서 애플리케이션 코드에 의존관계를 주입해주는 것입니다.`_

_`이해를 돕기 위해 DI가 적용되지 않은 코드와 적용된 코드를 비교해 보겠습니다.`_

_`**IoC/DI가 적용되지 않은 경우**');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES(6 ,  '※ 스프링프로젝트 (2)를 통해 생성한 프로젝트에 작업함.`_

_`**Greeter.java**                         콘솔에 간단한 메세지를 출력하는 자바 클래스`_
_`**applicationContext.xml**       스프링 설정 파일`_
_`**Main.java**                              main( ) 메서드를 통해 스프링과 Greeter를 실행하는 자바 클래스`_



_`**Greeter.java**`_

_`src/main/java/kr.co.mysite/Greeter.java 생성`_

_`**[출처]** [간단한예제, 의존과 스프링DI](http://blog.naver.com/danmi765/220688226309)|**작성자** [danmi765](');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES(7 ,  'AOP란?`_

_`Aspect Oriented Programming : 관점 지향 프로그래밍 을 의미한다.`_

_`특정 기능이 있는 클래스 안에는 본질적인(핵심적인) 처리만 기술을 하고, 본질적이지 않은(추가 기능, 부가 기능) 을 따로 기술을 하는 기술이다.`_

_`구체적으로는 로그 출력이나, 예외 처리 등 공통화할 수 있는 처리를 Aspect라는 하나의 단위로 모아서 어떤 객체가 원래 해야 할 일만 기술할 수 있도록 만드는 기술이다.`_

_`AOP 개념에 대한 내용은 이 분의 글을 보길 바란다. 정리가 매우 잘 되어 있다. - <http://isstory83.tistory.com/90> `_

_`AOP는 XML에 등록하는 방법과 AOP 소스 코드에 애노테이션을 이용하는 방법 두 가지가 있다.`_

_`servlet-context.xml 파일에 <aop:aspectj-autoproxy/> 코드를 작성한다.`_

_`여기서 xsd xmlns:aop="http://www.springframework.org/schema/aop" 이 내용이 필요하다.`_

_`스프링에 경우 namespace tab에서 체크 박스를 클릭하면 된다.`_

_`출처: `_

_`http://devofhwb.tistory.com/13`_

 _`[이든의 생활코딩]## 1. AOP란?`_

_`Aspect Oriented Programming 의 약자로 관점지향 프로그래밍이라고 부른다. IoC가 낮은 결합도와 관련된 것이라면 AOP 는 높은 응집도와 관련되어 있다.`_

_`서비스들의 비즈니스 메소드들은 복잡한 코드로 구성되어있는데, 그 중 핵심 로직은 얼마안되고 대부분은 트랜잭션, 로깅 처리, 인증과 관련된 코드들이 있을 수 있다. 이럴 때 비핵심이지만 꼭 필요하고, 공통화할 수 있는 부분을 따로 빼서(횡단 분리) 관리하는 것이다.`_

_`![img](https://t1.daumcdn.net/cfile/tistory/99F837505B31C8AE2F)`_

_`## 2. AOP 용어`_

_`- 조인포인트(Joinpoint) : 클라이언트가 호출하는 모든 비즈니스 메소드, 조인포인트 중에서 포인트컷되기 때문에 포인트컷의 후보로 생각할 수 있다.`_

_`- 포인트컷(Pointcut) : 특정 조건에 의해 필터링된 조인포인트, 수많은 조인포인트 중에 특정 메소드에서만 횡단 공통기능을 수행시키기 위해서 사용한다.`_

  _`- 표현식 : 리턴타입 패키지경로 클래스명 메소드명(매개변수)`_

_`- 어드바이스(Advice) : 횡단 관심에 해당하는 공통 기능의 코드, 독립된 클래스의 메소드로 작성한다.`_

  _`- 어드바이스의 동작 시점`_

    _`| 동작시점        | 설명                                                   |`_
    _`| --------------- | ------------------------------------------------------ |`_
    _`| Before          | 메소드 실행 전에 동작                                  |`_
    _`| After           | 메소드 실행 후에 동작                                  |`_
    _`| After-returning | 메소드가 정상적으로 실행된 후에 동작                   |`_
    _`| After-throwing  | 예외가 발생한 후에 동작                                |`_
    _`| Around          | 메소드 호출 이전, 이후, 예외발생 등 모든 시점에서 동작 |`_

_`- 위빙(Weaving) : 포인트컷으로 지정한 핵심 관심 메소드가 호출될 때, 어드바이스에 해당하는 횡단 관심 메소드가 삽입되는 과정을 의미한다. 이를 통해 비즈니스 메소드를 수정하지 않고도 횡단 관심에 해당하는 기능을 추가하거나 변경이 가능해진다.`_

_`- 애스팩트(Aspect) : 포인트컷과 어드바이스의 결합이다. 어떤 포인트컷 메소드에 대해 어떤 어드바이스 메소드를 실행할지 결정한다.`_

_`## 3. AOP 원리`_

_`작성중..');`_




_`INSERT INTO content(article_id, content)`_
_`VALUES(8 ,  '이 문서는 개인적인 목적이나 배포하기 위해서 복사할 수 있다. 출력물이든 디지털 문서든 각 복사본에 어떤 비용도 청구할 수 없고 모든 복사본에는 이 카피라이트 문구가 있어야 한다. `_



_`\8. 스프링의 관점 지향 프로그래밍`_

_`8.1 소개`_

_`관점지향 프로그래밍(AOP, Aspect-Oriented Programming)은 프로그램 구조를 다른 방식으로 생각하게 함으로써 객체지향 프로그래밍(OOP, Object-Oriented Programming)을 보완한다. OOP에서 모듈화의 핵심단위는 클래스이지만 AOP에서 모듈화의 핵심단위는 관점(aspect)이다. 관점은 다양한 타입과 객체에 걸친 트랙잭션 관리같은 관심(concern)을 모듈화할 수 있게 한다. (AOP 문서에서는 이러한 관심을 종종 crosscutting 관심이라고 부른다.)`_

_`스프링의 핵심 컴포넌트중 하나는 AOP 프레임워크이다. 스프링 IoC 컨테이너가 AOP에 의존하지 않기 때문에(즉 필요하지 않으면 AOP를 사용하지 않아도 된다.) AOP는 아주 기능이 많은 미들웨어 솔루션을 제공해서 스프링 IoC를 보완한다.`_

_`스프링 프레임워크에서 사용한 AOP는...`_

_`- ... EJB의 선언적인 서비스의 대체제같은 선언적인 엔터프라이즈 서비스를 제공한다. 이러한 엔터프라이즈 서비스 중에서 가장 중요한 것은 선언적인 트랜잭션 관리이다.`_
_`- ... 사용자가 OOP의 사용을 AOP로 보충하는 커스텀 관점을 구현하도록 해준다.`_

_`선언적인 제너릭 서비스나 풀링(pooling)같은 미리 패키징된 다른 선언적인 미들웨어 서비스에만 관심이 있다면 스프링 AOP를 직접 사용할 필요다 없고 이번 장의 대부분을 건너뛰어도 된다.`_

_`------`_



_`Spring Boot - AOP`_

_`AOP는 Aspect Orient Programming 관점 지향 프로그래밍으로, 기능을 비지니스 로직과 공통 모듈로 구분한 후에 필요한 시점에 비지니스 로직에 삽입하여 실행되게끔 도와준다.');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES(9 , '이 문서는 개인적인 목적이나 배포하기 위해서 복사할 수 있다. 출력물이든 디지털 문서든 각 복사본에 어떤 비용도 청구할 수 없고 모든 복사본에는 이 카피라이트 문구가 있어야 한다.`_

_`\13. JDBC를 사용한 데이터 접근`_

_`13.1 스프링 JDBC 소개`_

_`스프링 프레임워크의 JDBC 추상화가 제공하는 가치는 다음 표에 나온 나와있는 일련의 동작에 가장 잘 나와있다고 할 수 있다. 다음 표는 스프링이 어떤 동작을 처리하고 어플리케이션은 어떤 동작에 책임을 지는지 보여준다.`_

_`Table 13.1. 스프링 JDBC - 누가 무엇을 하는가?`_

 

_`| 동작                                                     | 스프링 | 어플리케이션 개발자 |`_
_`| -------------------------------------------------------- | ------ | ------------------- |`_
_`| 연결 파라미터 정의.                                      |        | X                   |`_
_`| 연결 오픈.                                               | X      |                     |`_
_`| SQL 문 지정.                                             |        | X                   |`_
_`| 파라미터 선언과 파라미터 값 제공                         |        | X                   |`_
_`| 스테이트먼트(statement) 준비와 실행.                     | X      |                     |`_
_`| (존재한다면)결과를 반복하는 루프 설정                    | X      |                     |`_
_`| 각 이터레이션에 대한 작업 수행.                          |        | X                   |`_
_`| 모든 예외 처리.                                          | X      |                     |`_
_`| 트랜잭션 제어.                                           | X      |                     |`_
_`| 연결, 스테이트먼트(statement), 리절트셋(resultset) 닫기. | X      |                     |`_

_`개발하기 지루한 JDBC의 API의 모든 저수준 세부사항을 스프링 프레임워크가 처리한다.`_

_`');`_

_`INSERT INTO content(article_id, content)`_
_`VALUES(10 , 'If you have a few years of experience in the Java ecosystem, and youre interested in sharing that experience with the community (and getting paid for your work of course), have a look at the ["Write for U Cheers. Eugen');`_