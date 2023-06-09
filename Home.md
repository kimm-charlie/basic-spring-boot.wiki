# 1단원 (기본적인 내용 정리)


## RDB, RDBMS

**RDB(Relational Database)**는 관계형 데이터 베이스를 말하며 행과 열로 이루어진 테이블로 관리한다. 

**RDBMS(Relatioal Database Management System)**은 관계형 데이터베이스를 관리하는 소프트웨어 시스템을 의미하며 예로 MySQL,Oracle 등이 있다. 



## NoSQL

**NoSQL(Not Only SQL)**은 관계형 데이터베이스의 제약을 벗어나 데이터를 저장하고 조회하는 다양한 방법을 제공하는 데이터 베이스 시스템을 말한다.

데이터를 비정형화 된 방식으로 저장하며, 따라서 빅데이터와 실시간 웹 애플리케이션 등과 같은 데이터의 성격이 빠르게 변하고, 대량의 데이터를 처리해야 하는 환경에서 유용하다. 



## 라이브러리, 프레임워크

**라이브러리**란 애플리케이션 개발에 필요한 기능인 클래스, 함수 등을 모아 놓은 코드의 모음을 말한다. 

- 재사용 가능한 기능들을 모듈화한 코드의 집합으로, 개발자가 필요에 따라 선택적으로 사용이 가능하다. 

**프레임워크**란 애플리케이션을 개발할 때 전체적인 구조를 잡기위해 사용하며, 정해진 틀에서 개발을 하게하여 개발 효율을 높일수 있다는 장점이 있다. 

- 제어의 역전이 적용되어 있어야 프레임워크다. - 토비의 스프링 





# 2단원(스프링이란)



## JAR

> JAR 파일이 정확히 뭔지?

스프링 부트를 통해 실행가능한 **JAR**형태로 애플리케이션을 패키징 할수 있다. 

이 JAR 안에는 애플리케이션 코드 뿐만 아니라 애플리케이션을 실행하는데 필요한 모든 라이브러리들, 그리고 내장된 서블릿 컨테이너 등도 함께 포함하고 있다. 

따라서 JAR파일만 있으면 `java -jar` 명령어를 통해  애플리케이션을 실행할수 있으므로 애플리케이션 자체의 배포와 실행이 매우 간단해 진다. 



## DI

> Ioc와 DI

**DI(Dependency Injection)**: 객체 간의 의존성을 외부에서 주입하여 객체 생성과 관리를 개발자가 직접하지 않고, 주로 외부 프레임워크 또는 컨테이너 에서 관리한다. 

DI는 스프링의 핵심 개념중 하나이다. 

spring은 springContainer안에서 bean을 관리한다. 이때 등록된 bean을 `@Autowired`를 통해 주입받은후 사용할수있다.

Spring에서 Singleton 스코프는 각 빈 정의에 대해 단일 인스턴스를 생성하고, 이 인스턴스를 컨테이너 내에서 공유한다. 즉 spring은 bean을 singleton으로 관리한다. 



## AOP

**AOP(Aspect Oriented Programming)**은 프로그래밍에 대한 관점을 핵심 관점과 부가 관점으로 나누어 프로그램을 구조화 하는 방법이다. 



핵심 관점은 애플리케이션의 주요 비즈니스 로직에 해당하며, 부가 관점은 보안, 로깅, 트랜잭션 관리 등과 같은 여러 가지 부가적인 기능을 나타낸다.

 AOP는 이러한 부가 관점을 분리하여 별도의 모듈로 관리하고, 이를 애플리케이션의 핵심 관점과 합성하여 전체 프로그램을 구성하는 방식이다.



## PSA

> PSA 라는게 적용되는 사례는 ex) WAS를 tomcat에서 jetty로 바꿔도 아무런 영향이 없는게 PSA를 적용한 사례인듯?
>
> WAS는 조금 다른 느낌이고 (tomcat -> jetty)
>
> 이는 다양한 기술과 라이브러리를 일관된 방식으로 사용할 수 있게 하는 표준화된 추상화 계층을 제공하는 것을 의미합니다. 예를 들어, JDBC, JPA, Hibernate 등 다양한 데이터 액세스 기술을 스프링의 일관된 프로그래밍 모델로 사용할 수 있게 해주는 것이 바로 PSA입니다.

**PSA(Portable Service Abstraction)**: Spring 프레임워크에서 제공하는 서비스 추상화 레이어 이다. 

즉 결론적으로 서비스 프로바이더에 대한 종속성을 최소화 하여, 애플리케이션의 유연성과 이식성을 향상시킨다. 



## @SpringBootApplication

`@SpringBootApplication` : 자바의 main같은 역활을 하게 해준다. 

run 메서드를 통해 애플리케이션을 실행한다. 



![image-20230527162255958](https://raw.githubusercontent.com/CDBchan/Typora-img/main/img/image-20230527162255958.png)

`@SpringBootConfiguration` : 스프링 부트 관련 설정을 나타내는 annotation이다. 

`@EnableAutoConfiguration` : 스프링 부트에서 자동 구성을 활성화 한다. 스프링 부트의 메타 파일을 읽고 정의된 설정들을 자동으로 구성하는 역활을 한다. 

spring.factories에 클래스들이 모두 @EnableAutoConfiguration을 사용할때 자동으로 설정이 된다. 

❗️filter에 대해서 알아보자. 



## final

> p61 > final을 왜 사용할까?

참조값을 변경하지 못하게 하는거다. 즉 재할당을 못하게 하는 것 이다. 



# 3단원 (스프링 부트 구조)



## build.gradle, settings.gradle

1. **build.gradle**: 이 파일은 개별 프로젝트(또는 서브프로젝트)의 빌드 설정을 정의합니다. 이 파일에는 프로젝트의 종속성, 플러그인, 작업 및 그 외에 프로젝트의 빌드 및 실행과 관련된 모든 설정이 포함됩니다. `build.gradle` 파일은 프로젝트의 루트 디렉토리에 위치하거나, 멀티 모듈 프로젝트의 경우 각 서브프로젝트의 디렉토리에 위치합니다.

   

2. **settings.gradle**: 이 파일은 멀티프로젝트 빌드에서 프로젝트 계층 구조를 정의합니다. 즉, 어떤 프로젝트가 있으며, 이들이 어떻게 관련되어 있는지를 정의합니다. `settings.gradle` 파일은 루트 프로젝트 디렉토리에 하나만 존재해야 합니다.



## jpa를 이용한 Entity

```java
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Entity
public class Member {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "id", updatable = false)
	private Long id;

	@Column(name = "name", nullable = false)
	private String name;
}	
```

`NoArgsConstructor` : Lombok라이브러리에서 제공이 되며, 파라미터가 없는 기본 생성자를 생성한다.

`Getter` : Lombok 라이브러리에서 제공이 되며, 모든 필드 값을 파라미터로 받는 생성자를 생성한다.

`Entity` : JPA에서 제공하며, 이클래스가 엔티티 임을 나타낸다. JPA는 엔티티로 지정된 클래스를 데이터베이스 테이블에 매핑한다.

`Id` : JPA에서 제공되며, 필드가 데이터 베이스 테이블의 기본 키(primary key)임을 나타낸다.

`GeneratedValue` : JPA에서 제공되며, 기본 키 값을 자동으로 생성하도록 지시한다. 

- `strategy = GenerationType.IDENTITY` : 기본키가 데이터베이스에 의해 자동으로 생성 되도록 지시한다.

`Column` : JPA에서 제공되며 필드를 데이터베이스 테이블의 컬럼에 매핑한다. 

- `"name"` 이라는 데이터 베이스 컬럼에 매핑되며 `nullabel = false` 란 이값이 null이 될수 없다는것을 의미한다. 



## JPA를 사용한 Repository

```java
@Repository
public interface MemberRepository extends JpaRepository<Member,Long> {
}
```

`@Repository` 어노테이션을 사용하여 `MemberRepository` 인터페이스를 선언하고 `JpaRepository`를 확장하면, Spring Data JPA는 이 인터페이스를 구현하는 빈을 자동으로 생성합니다. 이것은 `Member` 엔티티 타입에 대해 표준 CRUD 작업을 수행하는 메서드를 포함하게 됩니다.



따라서 위처럼 선언을 하면 save, findById, findAll, update, delete 등의 기본적인 데이터 접근 작업을 수행할수 있게 된다. 



# 4단원 (TestCode)



## Junit

`@BeforeAll` : 전체 테스트 실행 주기에서 한번 만 호출되어야 하기 때문에 메서드를 static으로 선언한다.  

- JUnit 프레임 워크는 @BeforeAll 애너테이션이 붙은 메서드를 호출할때 테스트 클래스의 인스턴스를 생성하지 않는다. 따라서 static으로 선언이 되야한다. 

`@BeforeEach`: 테스트 케이스를 시작하기 전에 매번 실행한다. 예를 들어 테스트 메서드에서 사용하는 객체를 초기화하거나 테스트에 필요한 값을 미리 넣을 때 사용할수 있다. 참고보 각 인스턴스에 대한 메서드를 호출해야 하기 때문에 메서드는 static이 아니여야 한다. 



## AssertJ

AssertJ는 JUnit과 같은 테스트 프레임워크와 함께 사용되는 라이브러리다.

JUnit에서 기본적으로 제공하는 메서드의 가독성을 높이기 위해 AssertJ를 사용한다. 



**AssertJ에서 제공하는 메서드**

| 메서드 이름       |
| ----------------- |
| isEqualTo(A)      |
| isNotEqualTo(A)   |
| contains(A)       |
| doesNotContain(A) |
| startsWith(A)     |
| endsWith(A)       |
| isEmpty(A)        |
| isNotEmpty(A)     |
| isPositive()      |
| isNegative()      |
| isGreaterThan(1)  |
| isLessThan(1)     |





## Test code

```java
@SpringBootTest
@AutoConfigureMockMvc
class TestControllerTest {

	@Autowired
	protected MockMvc mockMvc;

	@Autowired
	private WebApplicationContext context;

	@Autowired
	private MemberRepository memberRepository;

	@BeforeEach
	public void mockMvcSetUp(){
		this.mockMvc = MockMvcBuilders.webAppContextSetup(context)
			.build();
	}

	@AfterEach
	public void cleanUp(){
		memberRepository.deleteAll();
	}
}
```

`@AutoConfigureMockMvc`: MockMvc를 생성하고 자동으로 구성하는 annotation이다. MockMvc는 어플리케이션을 서버에 배포하지 않고도 테스트용 MVC 환경을 만들어 요청 및 전송, 응답 기능을 제공하는 유틸리티 클래스이다. 



1. **@WebMvcTest**: 이 어노테이션을 사용하면 특정 웹 컨트롤러를 대상으로 한 '슬라이스 테스트(slice test)'를 수행할 수 있습니다. 슬라이스 테스트는 전체 애플리케이션 대신 애플리케이션의 일부분만을 로드하여 테스트를 수행합니다. `@WebMvcTest`는 주로 컨트롤러 계층의 테스트에 사용되며, 해당 컨트롤러와 관련된 `@Controller`, `@ControllerAdvice`, `@JsonComponent`, 필터, 인터셉터, `@MockBean` 등만 로드됩니다. 그리고 `MockMvc` 인스턴스는 자동으로 생성되며, 주입하여 사용할 수 있습니다.

   

2. **MockMvcBuilders.webAppContextSetup(context)**: 이 방식을 사용하면 테스트에 전체 `ApplicationContext`가 로드됩니다. `@SpringBootTest` 어노테이션과 함께 사용되며, 애플리케이션의 모든 빈, 설정 등을 로드하여 보다 통합적인 테스트를 수행할 수 있습니다. `MockMvc`는 수동으로 설정해주어야 합니다.



## SpringBootTest에서 Controller를 테스트할때 Mock 을 사용하는 이유

> SpringBootTest는 실제 bean을 Load하는데 왜 Mock을 사용하지?

Controller를 테스트할때는 Mock을 통해 HttpRequest를 요청하는데 사용을한다.  





# 5단원 (ORM)



## DBMS와 DB의 차이

> MySQL이 실제 DB가 아니라면 실제 DB는 그저 하드디스크인가?

맞다. MySQL은 DBMS 즉 데이터를 효율적으로 저장, 검색, 업데이트하고 보안을 유지하기 위한 시스템이다.

실제 데이터는 컴퓨터의 물리적 저장소인 하드 디스크 또는 SSD 등에 저장된다..





## ORM과 JDBC

MySQL과 같은 RDBMS는 db에 데이터를 효율적으로 저장할수 있도록 한다. 

즉 실제데이터는 디스크 드라이브에 저장을 하는데, 이 드라이브를 효율적으로 관리할수 있게 하는게 MySQL이다. 



**ORM(Object-Relational Mapping)**: 객체 지향 프로그래밍 언어와 관계형 데이터베이스 사이의 데이터를 변환한다. 이를 통해 개발자는 SQL 쿼리 없이 데이터베이스의 데이터를 객체로서 조작할수 있다. 

❗️이때 SQL 쿼리를 아예 사용하지 않는것은 아니다. ORM자체적으로 쿼리문을 만들어 값을 조회하는 것이다. 따라서 쿼리문이 복잡해져 ORM의 한계를 느끼면 개발자가 직접 SQL을 작성 할수도 있다. 



**JDBC**: jdbc는 데이터 베이스 연결, 쿼리 실행 등 낮은 수준의 작업을 제공한다. 

즉 java에서 db를 사용하면 JDBC를 통해 관계형 데이터 베이스 시스템에 연결을하고, SQL문을 실행하며 그 결과를 처리하는 방법을 제공한다. 



JPA, ORM, Hibernate 

- JPA(Java Persistence API)는 자바에서 제공하는 ORM(Object-Relational Mapping) 관련 표준 스펙입니다. 즉, 인터페이스의 집합이며, 실제 동작은 해당 인터페이스를 구현한 구현체가 담당하게 됩니다.

  Hibernate는 JPA 스펙을 구현한 대표적인 라이브러리 중 하나로, JPA가 정의하는 API를 제공하며 실제 동작하는 구현체입니다. 다른 JPA 구현체로는 EclipseLink, OpenJPA 등이 있습니다.

  따라서, 보통 JPA를 사용한다고 하면 이는 JPA 인터페이스를 통해 데이터베이스 작업을 처리하며, 그 실제 동작은 Hibernate와 같은 JPA 구현체에 위임한다는 의미입니다.



## 엔티티, 프록시 엔티티 매니저 

> 엔티티 매니저 라는 것을 통해 요청과 DB를 연결을 하는데 Spring은 프록시 엔티티 매니저에 연결후 필요하면 실제 엔티티 매니저를 호출하나?
>
> 근데 프록시 엔티티 매니저에 연결을 한다는거 자체가 실제 엔티티 매니저가 필요하다는거 아닌가?



엔티티란 데이터 베이스의 테이블과 직접 연결된다는 아주 특별한 특징이 있어 구분지어 부른다. 



엔티티 매니저: 엔티티 매니저란 엔티티를 관리해 데이터베이스와 어플리케이션 사이의 객체를 생성, 수정, 삭제하는 등의 역활을 한다. 

이때 spring같은 경우는 bean 을 하나만 생성한다. 즉 엔티티 매니저또한 하나이다. 따라서 여러 요청이 들어오면 발생할수 있는 동시성 문제를 방지하기 위해 프록시 엔티티 매니저를 사용한다. 

이 프록시 엔티티 매니저를 통해 필요하다면 실제 엔티티 매니저에 접근하는 것이다. 



❗️프록시 엔티티 매니저는 각각의 요청에 대해 독립적인 작업 공간을 제공합니다. 이를 통해 여러 개의 요청이 동시에 엔티티 매니저를 사용하더라도 각각의 요청은 프록시 엔티티 매니저를 통해 싱글톤 엔티티 매니저와 안전하게 상호 작용할 수 있습니다.



## 영속성 컨텍스트

영속성 컨텍스트는 JPA의 중요한 특징 중 하나로, 엔티티를 관리하는 가상의 공간이다. 

**영속성 컨텍스트에는 4가지 특징이 있으며, 아래와 같다.**

1. **1차 캐시**: 영속성 컨텍스트는 내부에 1차 캐시를 가지고 있다. 엔티티 조회시 1차 캐시에 데이터를 조회하고 없다면 db를 조회하는것이다. 만약 캐시내부에 필요한 데이터가 있다면 db를 조회할 필요가 없으므로 훨씬 빠르게 데이터를 조회할수 있다.

   

2. **쓰기 지연**:  트랜잭션을 커밋하기 전까지는 db에 실제로 질의문을 보내지 않고 쿼리를 모았다 트랜잭션을 커밋하면 모았던 쿼리를 한번에 실행하는 것을 의미한다. 

   -  `@Transactional` 어노테이션이 적용된 메서드 내에서는 여러 개의 데이터베이스 작업(예: 데이터의 추가, 수정, 삭제 등)이 수행될 수 있습니다. 이 작업들은 트랜잭션의 커밋 시점에 한꺼번에 데이터베이스에 반영되거나, 트랜잭션 롤백 시에는 모든 작업이 취소됩니다.

     

3. **변경 감지**: 트랜잭션을 커밋하면 1차 캐시에 저장되어 있는 엔티티의 값과 현재 엔티티의 값을 비교해서 변경된 값이 있다면 변경 사항을 감지해 변경된 값을 db에 자동으로 반영한다. 

   

4. **지연 로딩**: 쿼리로 요청한 데이터를 애플리케이션에 바로 로딩하는 것이 아니라 필요할 때 쿼리를 날려 데이터를 조회한다. 

   - 해당 객체의 실제 데이터가 필요한 시점에 쿼리를 실행하여 데이터를 조회합니다. 이를 통해 필요한 데이터만 로딩하므로 성능 개선과 메모리 사용량 절감 효과를 얻을 수 있습니다.



## 엔티티의 상태

```java
public void example(){
  // 엔티티 매니저가 엔티티를 관리하지 않는 상태
	Member member = new Member(1L,"홍길동");  
  
  //엔티티가 관리 상되는 상태
  em.persist(member);

  //엔티티 객체가 분리된 상태
  em.detach(member);
  
  //엔티티 객체가 삭제된 상태
  em.remove(member);
}
```



## 스프링 데이터(Entity annotation 설정)

앞서본 것처럼 엔티티의 상태를 직접관리하고 필요한 시점에 커밋을 해야하는 등 개발자가 신경써야 할 부분이 너무많다. 

**스프링 테이터는** 비지니스 로직에만 집중할수 있게 도와준다. 



즉 스프링 데이터 JPA는 스프링 데이터의 공통적인 기능에서 JPA의 유용한 기술이 추가된 기술이다. 

스프링 데이터 JPA에서는 스프링 데이터의 인터페이스인 PagingAndSortingRepository를 상속받아 JpaRepository 인터페이스를 만들었으며, JPA를 더 편리하게 사용하는 메서드를 제공한다. 



```java
@Repository
public interface MemberRepository extends JpaRepository<Member,Long> {
}
```

즉 다음과 같이 JpaRepository 인터페이스를 우리가 만든 인터페이스에서 상속받고 제네릭에는 관리할 <엔티티 이름, 인티티 기본키의 타입> 을 입력하면 기본 crud를 위해 만든 메서드를 사용할수 있다. 



```java
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Entity
public class Member {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "id", updatable = false)
	private Long id;

	@Column(name = "name", nullable = false)
	private String name;
}	
```

여기서 만약 Entity의 테이블을 지정하고 싶다면 `@Entity(name = "member_list")` 로 지정하면된다. 

즉 member_list 라는 테이블과 매핑을 하겠다는 것이다. 

이때 엔티티를 만들때는 반드시 기본 생성자가 있어야하고 접근 제어자는 public 또는 protected 이다. 



**자동키 생성 설정 방식**

1. AUTO: 선택한 데이터베이스의 방언에 따라 방식을 자동으로 선택(기본값)
2. IDENTITY: 기본 키 생성을 데이터 베이스에 위임 ( = AUTO_INCREMENT)
3. SEQUENCE: 데이터베이스 시퀀스를 사용해서 기본 키를 할당하는 방법. 오라클에서 주로 사용
4. TABLE: 키 생성 테이블 사용



**@Column annotation의 속성**

1. name: 필드와 매핑할 컬럼 이름, 설정하지 않으면 필드 이름으로 지정해준다.
2. nullable: 컬럼의 null 허용 여부, 설정하지 않으면 true (nullable)
3. unique: 컬럼의 유일한 값 여부, 설정하지 ㅇ낳으면 false(non-unique)
4. columnDefinition: 컬럼 정보 설정. default 값을 줄수 있다. 