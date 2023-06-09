## 스프링 시큐리티

> Spring Security is a framework that focuses on providing both authentication and authorization to Java applications.

스프링 시큐리티는 스프링 기반의 애플리케이션 보안 을 담당하는 스프링 하위 프레임워크이다. 스프링 시큐리티 를 통해 보안 관련 옵션을 쉽게 적용할수 있으며  **CSRF 공격, 세션 고정 공격** 등을 방어해주고 헤더또안 보안 처리를 해준다. 



스프링 시큐리티는 필터 기반으로 동작을 한다. 

![image-20230608221348622](https://raw.githubusercontent.com/CDBchan/Typora-img/main/img/image-20230608221348622.png)

일반적으로 HTTP 요청이 들어오면 아래와 같은 순서로 Controller 가 호출된다.

```
HTTP 요청 -> WAS -> 필터 -> 서블릿 -> 컨트롤러
```

즉 컨트롤러를 호출하기전 여러 필터를 거치게 되는데 스프링 시큐리티또한 위 `SecurityFilterChain` 에서 필요한 필터들을 chain 형태로 사용할수있다.

```
HTTP 요청 -> WAS -> 필터1 -> 필터2 -> 필터3 -> 서블릿 -> 컨트롤러
```



이때 `SecurityFilterChain` 내에 존재하는 여러 필터들중 우리가 원하는 필터만 동작하도록 하거나 특정 필터 뒤에 커스텀 필터를 넣는등.. 의 작업이 가능하다. 



### UsernamePasswordAuthenticationFilter, FilterSecurityInterceptor

**UsernamePasswordAuthenticationFilter**: 아이디와 패스워드가 넘어오면 인증 요청을 위임하는 인증 관리자 역활을 한다.

**FilterSecurityInterceptor**: 권한 부여 처리를 위임해 접근 제어 결정을 쉽게 하는 접근 결정 관리자 역활을 한다. 



## UsernamePasswordAuthenticationFilter

![image-20230608222637419](https://raw.githubusercontent.com/CDBchan/Typora-img/main/img/image-20230608222637419.png)

![image-20230608224216214](https://raw.githubusercontent.com/CDBchan/Typora-img/main/img/image-20230608224216214.png)

UsernamePasswordAuthenticationFilter의 동작과정을 봐보자. 

1. 사용자의 아이디와 비밀번호가 HTTPServletRequest를 통해 전달된다. 
2. HTTPServletRequest에 존재하는 아이디와 비밀번호를 추출하여 UsernamePasswordAuthenticationFilter를 통해 Authentication을 상속받는 UsernamePasswordAuthenticationToken을 만든다. 
3. UsernamePasswordAuthenticationToken 은 AuthenticationManager로 이동하며 이때 인증과정을 거치게 된다. 이때 AuthenticationManger(interface)의 구현체는 사용자 정보가 저장된 형태에따라 달라진다. 
   - 가장 흔한 AuthenticationManger의 구현체로는 ProviderManager가 있으며,  ProviderManager는  AuthenticationProvider라는 여러 인증 제공자를 관리한다. 
   - 그후 UserDetailsService와 PasswordEncoder를 사용하여 AuthenticationProvider에서 실제 사용자 검증을 수행하며, UserDetailsService(인터페이스)는 사용자 이름을 기반으로 사용자 세부 정보를 로드(이때 찾은 User 객체를 UserDetails 객체로 반환하며) AuthenticationProvider에서 PasswordEncoder를 통해 주어진 Client로부터온 비밀번호와 저장된 비밀번호가 같은지 확인한다.
4. 그후 성공시 최종적으로 AuthenticationSuccessHandler를 실패시 AuthenticationFailurHandler를 호출한다. 

[공식문서](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)



## JPA를 통해 메서드 이름만으로 특정 동작 수행하기

```java
public interface UserRepository extends JpaRepository<User,Long> {
	Optional<User> findByEmail(String email); //email로 사용자 정보를 가져옴
}
```

이렇게 JPA를 사용하면 해당 메서드 명을 통해 특정 쿼리를 JPA가 자동적으로 생성해 준다. 

> 기본적인 규칙은 다음과 같습니다:
>
> `findBy<속성이름>`: 주어진 속성의 값으로 엔티티를 조회합니다. 예를 들어, `findByEmail(String email)`은 `email`이라는 속성에 대해 일치하는 엔티티를 반환합니다.
>
> `readBy<속성이름>`, `getBy<속성이름>`: `findBy`와 동일한 기능을 합니다. 단지 구문적인 차이입니다.
>
> `countBy<속성이름>`: 주어진 속성의 값으로 엔티티의 개수를 조회합니다.
>
> `deleteBy<속성이름>`, `removeBy<속성이름>`: 주어진 속성의 값으로 엔티티를 삭제합니다.
>
> 
>
> 다음은 복잡한 쿼리를 표현하는 몇 가지 예입니다:
>
> `findByLastnameAndFirstname`: `lastname`과 `firstname` 두 속성이 모두 일치하는 엔티티를 조회합니다.
>
> `findByAgeLessThan`: `age` 속성이 주어진 값보다 작은 엔티티를 조회합니다.
>
> `findByAgeGreaterThanEqual`: `age` 속성이 주어진 값 이상인 엔티티를 조회합니다.
>
> `findByAgeBetween`: `age` 속성이 주어진 두 값 사이에 있는 엔티티를 조회합니다.
>
> `findByFirstnameLike`: `firstname` 속성이 주어진 패턴과 일치하는 엔티티를 조회합니다. '%'를 사용하여 와일드카드 검색을 수행할 수 있습니다.
>
> `findByActiveTrue` 또는 `findByActiveFalse`: `active`라는 boolean 속성이 true 또는 false인 엔티티를 조회합니다.

---

> public interface UserRepository extends JpaRepository<User,Long> { 
>
> ​	Optional<User> findByEmail(String email); //email로 사용자 정보를 가져옴 
>
> } 
>
> 
>
> 여기서 Optional<User> 로 반환하는데 어떻게  아래 loadUserByUsername에서 UserDetails로 반환할수 있는거야? 
>
> 
>
> @Override 
>
> public UserDetails loadUserByUsername(String email) { 	
>
> ​	return userRepository.findByEmail(email) 		
>
> ​			.orElseThrow(() -> new IllegalArgumentException(email)); 
>
> }

생각해보니 User 클래스는 UserDetails 라는 인터페이스를 implements 받기 때문에 가능한거네.. 





## SpringSecurity Config

```java
@RequiredArgsConstructor
@Configuration
public class WebSecurityConfig {

	private final UserDetailsService userService;

  // 1. 스프링 시큐리티 기능 비활성화
	@Bean
	public WebSecurityCustomizer configure(){
		return (web) -> web.ignoring()
			.requestMatchers(toH2Console())
			.requestMatchers("/static/**");
	}
  
	// 2. 특정 HTTP 요청에 대한 웹 기반 보안 구성
	@Bean
	public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
		return http
			.authorizeRequests() // 3. 인증, 인가 설정
			.requestMatchers("/login", "/signup", "/user").permitAll()
			.anyRequest().authenticated()
			.and()
			.formLogin()// 4. 폼 기반 로그인 설정
			.loginPage("/login")
			.defaultSuccessUrl("/articles")
			.and()
			.logout() // 5. 로그아웃 설정
			.logoutSuccessUrl("/login")
			.invalidateHttpSession(true)
			.and()
      .csrf().disable() // 6. csrf 비활성화
			.build();
	}

  // 7. 인증 관리자 관련 설정
	@Bean
	public AuthenticationManager authenticationManager(HttpSecurity http, BCryptPasswordEncoder bCryptPasswordEncoder, UserDetailService userDetailService) throws Exception {
		return http.getSharedObject(AuthenticationManagerBuilder.class)
			.userDetailsService(userService) //8. 사용자 정보 서비스 설정
			.passwordEncoder(bCryptPasswordEncoder)
			.and()
			.build();
	}

  // 9. 패스워드 인코더로 사용할 빈 등록 
	@Bean
	public BCryptPasswordEncoder bCryptPasswordEncoder() {
		return new BCryptPasswordEncoder();
	}

}
```

2. **특정 HTTP 요청에 대한 웹 기반 보안 구성** : 이 메서드에서 인증/인가 및 로그인, 로그아웃 관련 설정을 할 수 있다. 
3. **authorizeRequests**: 특정 경로에 대한 액세스 설정
   - requestMatchers(): 특정 요청과 일치하는 url에 대한 액세스 설정
   - permitAll(): 누구나 접근 가능하게 설정, 즉 인증/인가 없이 누구나 접근 가능 ex) 로그인창
   - anyRequest().authenticated() : 그외 어떠한 요청에도 인증이 필요하게 설정한다. 
     - 즉 앞에서 미리 설정한 url 외 모든 url에 인증이 필요하게 설정한 것이다.

4. **invalidateHttpSession**: 로그아웃 이후에 세션을 전체 삭제할지 여부를 설정한다. 
5. **csrf().disable()**: CSRF 설정을 비활성화 한다. CSRF 공격을 방지 하기위해선 활성화하는게 좋다. 

6. **userDetailService()**: 사용자의 정보를 가져올 서비스를 설정한다. 이때 해당 서비스 클래스는 반드시 UserDetailsService를 상속받아야한다. 

7. **BCryptPasswordEncoder**: BCrypt 알고리즘은 비밀번호를 저장할때 자주 사용되는 해싱 함수 중 하나이다. 
   - Salt 라는 랜덤 데이터를 비밀번호에 추가함 으로써 더욱 강력한 보안을 제공한다.
   - DB에 비밀번호 자체를 저장하는 것보다 BCrypt 를 사용해 인코딩후 저장하는 것이 더 안전하다. 



## Spring Security (로그인페이지의 유무, DTO  setter)



### @RequireArgsConstructor 

RequireArgsConstructor 는 Lombok에서 final 또는 @NotNull annotation이 적용된 필드에 대해 생성자를 만들어주는 라이브러리다. 



```java
@Getter
@RequireArgsConstructor
public class AddUserRequest {
	private String email;
	private String password;
	
}
```

해당 DTO에 form 데이터의 값을 바인딩 하려고 했는데 계속해서 오류가 발생했다. 이제보니 email과 password에 final 키워드가 없어 클래스의 생성자를 통해 해당 필드를 초기화 하지 못해 발생한 오류였다. 



@ModelAttribute는 setter 또는 생성자를 통해 form 데이터를 필드 값에 바인딩 하는데 나는 결국 setter 또는 생성자 모두 없어 오류가 발생했던 것이다. 

❗️@RequestBody는 JSON 데이터를 객체에 바인딩할 때 기본적으로는 setter 메소드 또는 생성자가 필요하지만, 특정 라이브러리(Jackson 등)를 사용하면 이를 생략할 수도 있다. 하지만 객체 지향적인 설계를 위해 가능한 한 setter 메소드 또는 적절한 생성자를 제공하는 것이 좋습다. 이때 기본 생성자가 꼭 있어야한다. 



### Spring security에서 로그인 페이지가 없어도 잘작동 

   ```java
.formLogin()
			.loginPage("/login")
			.defaultSuccessUrl("/articles")
   ```

springSecurity를 사용하면 HTTP  메서드가 POST인  "/login" 에 대한 handler가 없더라도 해당 요청을 처리하는 기능을 내장하고 있다. 



### springSecurity의 interceptor 역활

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
  return http
    .authorizeRequests()
    .requestMatchers("/login", "/signup", "/user").permitAll()
    .anyRequest().authenticated()
    .and()
    .formLogin()
    .loginPage("/login")
    .defaultSuccessUrl("/articles")
    .and()
    .logout()
    .logoutSuccessUrl("/login")
    .invalidateHttpSession(true)
    .and()
    .csrf().disable()
    .build();
}
```

이 코드를 보면 springSecurity를 통해 사실상 `"/login", "/signup", "/user"` 페이지 외에는 접근이 불가능함.

이건 거의 인터셉터의 역활과 비슷하네? 



> 만약 SpringSecurity가 인터셉터의 역활을 대신해준다면, 우린 interceptor를 어느 상황에서 써야할까?

1. **로그**: 각 요청과 응답에 대한 로그를 기록하거나, 특정한 데이터의 변경사항을 추적할 때 사용될 수 있습니다.
2. **인증과 인가**: Spring Security 외에도, 일부 간단한 인증과 인가 작업에 Interceptor를 사용할 수 있습니다. 예를 들어, 특정한 헤더 값의 유무를 체크하거나 특정 사용자의 요청을 차단하는 등의 작업을 수행할 수 있습니다.
3. **공통적인 작업**: 모든 요청이나 특정 요청에 대해 공통적으로 처리해야 하는 작업이 있다면 Interceptor를 사용할 수 있습니다. 예를 들어, 모든 요청에 대해 응답 헤더를 추가하거나, 특정 URL 패턴에 대해 특정 동작을 수행하게 하는 등의 작업입니다.
4. **성능 측정**: Interceptor를 사용하여 각 요청에 대한 처리 시간을 측정하고 이를 로그에 기록하는 등의 작업을 수행할 수 있습니다.