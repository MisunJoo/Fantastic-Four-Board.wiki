
- Java 게시판은 category_id가 1이다.
- Spring 게시판은 category_id가 2이다.

## Article

```mysql
INSERT INTO article(title, name, regdate, category_id) 
VALUES('접근 제어자, private한 생성자, 추상클래스・static 메소드를 활용한 객체 생성 ', 'lol789', now(), 1);

INSERT INTO article(title, name, regdate, category_id) 
VALUES('Map 인터페이스 ', 'jcjboard321', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('Java I/O ', 'mama80', now(), 1);

INSERT INTO article(title, name, regdate, category_id) 
VALUES ('java 8 람다식이란? ', 'fafa90', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('JVM Internal ', 'siyoon', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('Java Reference와 GC ', 'siyoon', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('Java HashMap은 어떻게 동작하는가?', 'dpudpu', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('HashMap과 HashTable ', 'misunjoo', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('Java에서 외부 프로세스를 실행할 때', 'dpudpu', now(), 1);

INSERT INTO article(title, name, regdate, category_id)
VALUES ('Java 정규식 표현(Regular Expression)에 대해 ', 'jeremy', now(), 1);
```

## Content

```mysql
INSERT INTO content(article_id, content)
VALUES('11','.java 파일 —> `javac .java`를 통해 .class파일 (byte 코드; 중간코드) 생성 —> JVM을 통해 실행(Interpreting)
javac: Compiler (JDK) java: JVM (JRE) **Interpreting**: 중간코드를 각 하드웨어에 따른 기계어로 번역');

INSERT INTO content(article_id, content)
VALUES('12','`Map<K, V>`key-value pair key는 unique한 값. implementing class: HashMap 등HashMap에서 추가하는 메소드에는 hashCode()가 포함.');

INSERT INTO content(article_id, content)
VALUES('13','- **System.out**: 표준출력
  out은 PrintStream 타입. 화면에 출력, 항상 open되어 있다(항상 켜져있다).
- **System.err**: 표준에러출력
- **System.in**: 표준입력
  키보드로 입력.');

INSERT INTO content(article_id, content)
VALUES('14','람다식(Lambda expression)은 
간단히 말해서 메서드를 하나의 식(expression)으로 표현한 것이다. 메서드를 람다식으로 
표현하면 메서드의 이름과 반환값이 없어지므로, 람다식을 익명 함수(anonymous function)이라고도 한다.');

INSERT INTO content(article_id, content)
VALUES('15','원래 WORA{Write Once Run Anywhere를} 구현하기 위해 
물리적인 머신과 별개의 가상 머신을 기반으로 동작하도록 설계되었다.');

INSERT INTO content(article_id, content)
VALUES('16','1. 힙(heap) 내의 객체 중에서 가비지(garbage)를 찾아낸다.
2. 찾아낸 가비지를 처리해서 힙의 메모리를 회수한다.'); 

INSERT INTO content(article_id, content)
VALUES('17','HashMap은 Java Collections Framework에 속한 구현체 클래스입니다.
 Java Collections Framework는 1998년 12월에 발표한 Java 2에서 정식으로 선보였습니다.
  Map 인터페이스 자체는 Java 5에서 Generic이 적용된 것 외에 처음 선보인 이후 변화가 없지만, 
  HashMap 구현체는 성능을 향상시키기 위해 지속적으로 변화해 왔습니다.');

INSERT INTO content(article_id, content)
VALUES('18','HashMap과 HashTable을 정의한다면, 
키에 대한 해시 값을 사용하여 값을 저장하고 조회하며, 
키-값 쌍의 개수에 따라 동적으로 크기가 증가하는 associate array라고 할 수 있다. 
이 associate array를 지칭하는 다른 용어가 있는데, 대표적으로 Map, Dictionary, Symbol Table 등이다.'); 

INSERT INTO content(article_id, content)
VALUES('19','많은 사용자 요청을 처리하는 Tomcat 같은 Java 웹 애플리케이션 
서버에서는 힙 메모리도 크게 설정된 경우가 많다. 이런 서버에서 직접 외부 프로세스를 
실행할 때 위의 문제가 해결되지 않는 JDK 버전을 쓰고 있다면 일시적으로 요청되는 메모리의 양이 
시스템의 수용 능력을 넘어갈 수도 있다.');


INSERT INTO content(article_id, content)
VALUES('20','- 텍스트 처리 작업에 매우 유용합니다.
- 데이터 검증(주민번호, 휴대폰 번호등등)에 사용되기도 합니다.');
```