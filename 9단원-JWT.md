## JWT

### 사용자 인증 확인 방법

1. 서버 기반 인증
   - 세션 기반 인증 (Spring Security 가 사용하는 방법)
2. 토큰 기반 인증
   - 서버가 클라이언트에게 토큰을 주며, 클라이언트는 서버에 요청을 할때마다 이 토큰을 포함한다. 





### 토큰의 특징

1. 무상태성
   - 서버가 클라이언트에 대한 상태 정보를 유지하지 않는다는 뜻이다. 즉, 토큰 기반 인증에서 서버는 토큰을 발급한 후에는 클라이언트에 대한 세션을 유지하지 않습니다.

2. 확장성
   - 서버를 확장할때 상태 관리를 신경쓸 필요가 없으니 서버를 확장할때도 유리하다. 
3. 무결성
   - 토큰을 발급받은 후엔 토큰정보를 변경하는 행위를 할 수 없다. 즉 토큰의 무결성이 보장된다. 





### 토큰 사용방법

토큰을 사용하기 위해선 HTTP 요청 헤더에 Authorization 키값에 Bearer + JWT 토큰값을 넣어 보내야 한다. 

```
Request Headers

Authorization: Bearer + yourJwtToken
```

이때 JWT Token 은 아래와 같은 형식을 가진다. 

```
//헤더. 내용. 서명
aaaa. bbbb. cccc
```



**헤더** : 토큰의 타입과 해싱 알고리즘을 저장하는 정보를 담는다. 

**페이로드**: 토큰과 관련된 정보를 담는다. 내용의 한덩어리를 클레임 이라 부르며, 클레임은 키값의 한 쌍으로 이루어져 있다. 

- 이때 클레임은 등록된 클레임, 공개 클레임, 비공개 클레임 으로 나눌수있다.
  - 등록된 클레임: 토큰의 대한 정보를 담는 데 사용한다. ex) iss(토큰 발급자), sub(토큰 제목) .. 
  - 공개 클레임: 공개되어도 상관없는 클레임을 의미한다. 충돌을 방지할수 있는 이름을 가져야하고 보통 클레임의 이름을 URI로 짓는다. 
  - 비공개 클레임: 공개되면 안되는 클레임을 의미하며, 클라이언트와 서버간의 통신에 사용된다. 

**서명** : 해당 토큰이 조작 또는 변경되지 않았음을 확인하는 용도로 사용하며, 헤더의 인코딩 값과 내용의 인코딩값을 합친 후에 주어진 비밀키를 사용해 해시값을 생성한다. 



>  ❗️만약 다른사람이 토큰을 탈취하여 그대로 사용한다면 이러한 문제를 어떻게 해결할수 있을까?

**리프레시 토큰** 을 활용하여 위 문제를 해결할수 있다. 서버는 클라이언트에게 토큰을 발급해줄때 엑세스 토큰 뿐만아니라 리프레시 토큰또한 발급을 해준다. 만약 엑세스 토큰의 유효기간이 지나 더이상 사용할수 없게 된다면 클라이언트는 리프레시 토큰을 활용하여 새로운 엑세스 토큰을 발급받을수 있다. 

즉 엑세스 토큰은 유효기간을 상대적으로 짧게 설정하고, 리프레시 토큰의 유효기간을 길게 설정한다면, 만약 엑세스 토큰이 탈취되더라도 유효기간이 짧으므로 이전보다는 안전하게 토큰을 사용할수 있다.



> ❗️그럼 리프레시 토큰이 탈취당할일은 없나?

탈취 당할수 있다. 근데 새로운 토큰을 발급받을때 대개 사용자으 ID와 비밀번호 등 추가적인 인증 정보가 필요하며, 리프레시 토큰의 사용은 서버에서 신중하게 모니터링이 된데. 



> ❗️그럼 엑세스 토큰은 신중하게 모니터링 안함?

물론, 엑세스 토큰도 중요한 부분이며 신중하게 모니터링해야 한다. 그러나 토큰 기반의 인증 방식에서 엑세스 토큰의 주된 목적은 사용자가 서비스를 이용하는 동안에 필요한 권한을 부여하는 것이다. 이러한 토큰은 보통 수 분에서 몇 시간의 짧은 수명을 가지게 설정된다. 그렇기 때문에, 만약 토큰이 노출되더라도 빠르게 만료되므로 잠재적인 피해를 최소화할 수 있다. 따라서 상대적으로 수명이 더 긴 리프레시 토큰이 더 신중하게 모니터링 된다. 



또한 리프레시 토큰은 엑세스 토큰과는 다르게 서버측에 저장하여 관리한다. 



## JWT 적용해보기

1. build gradle에 의존성 추가

   ```
   //JWT
   implementation 'io.jsonwebtoken:jjwt:0.9.1' //자바 JWT 라이브러리
   implementation 'javax.xml.bind:jaxb-api:2.3.1' //XML 문서와 Java 객체 간 매핑을 자동화
   ```

   

2. application.yml에 이슈 발급자, 비밀키 설정

   ```xml
   jwt:
     issuer: test@gmail.com
     secret_key: study-springboot
   ```

   

3. JwtProperties 클래스를 통해 해당 값들을 변수로 접근가능하게 한다. 

   ```java
   @Getter
   @Setter
   @Component
   @ConfigurationProperties("jwt")
   public class JwtProperties {
   	private String issuer;
   	private String secretKey;
   }
   ```




4. 토큰 생성 및 유효성검사 및 토큰에 필요한 정보를 가져오는 클래스 작성

   ```java
   @RequiredArgsConstructor
   @Service
   public class TokenProvider {
   
   	private final JwtProperties jwtProperties;
   
   
   	public String generateToken(User user, Duration expiredAt) {
   		Date now = new Date();
   		return makeToken(new Date(now.getTime() + expiredAt.toMillis()), user);
   	}
   	
     //1. JWT 토큰 생성 메서드
   	private String makeToken(Date expiry, User user) {
   		Date now = new Date();
   
   		return Jwts.builder()
   			.setHeaderParam(Header.TYPE, Header.JWT_TYPE)
   			.setIssuer(jwtProperties.getIssuer()) // 토큰 발급자
   			.setIssuedAt(now)
   			.setExpiration(expiry)
   			.setSubject(user.getEmail()) // 토큰 제목
   			.claim("id", user.getId()) 
   			.signWith(SignatureAlgorithm.HS256, jwtProperties.getSecretKey()) // 서명 추가
   			.compact();//직렬화
   	}
   	
     //2. JWT 토큰 유효성 검증 메서드
   	public boolean validToken(String token) {
   		try {
   			Jwts.parser()
   				.setSigningKey(jwtProperties.getSecretKey())
   				.parseClaimsJws(token);
   
   			return true;
   		} catch (Exception e) {// 복호화 과정에서 에러발생시 유효하지 않은 토큰
   			return false;
   		}
   	}
   
     //3. 토큰 기반으로 인증 정보를 가져오는 메서드
   	public Authentication getAuthentication(String token) {
   		Claims claims = getClaims(token);
   		Set<SimpleGrantedAuthority> authorities = Collections.singleton(new SimpleGrantedAuthority("ROLE_USER"));
   
   		return new UsernamePasswordAuthenticationToken(new org.springframework.security.core.userdetails.User(claims.getSubject
   			(), "", authorities), token, authorities);
   	}
   
     //4. 토큰 기반으로 유저 ID를 가져오는 메서드
   	public Long getUserId(String token) {
   		Claims claims = getClaims(token);
   		return claims.get("id", Long.class);
   	}
   
   	private Claims getClaims(String token) {
   		return Jwts.parser()
   			.setSigningKey(jwtProperties.getSecretKey())
   			.parseClaimsJws(token)
   			.getBody();
   	}
   }
   ```

   1. 유저 정보 및 만료시간을 인자로 받으며

      토큰에 필요한 정보들을 지정하는 메서드이다. 

      signWith()은 HS256 해싱 알고리즘을 이용해 헤더와 페이로드(내용)를 비밀키와 함께 해싱하여 서명을 생성하는 작업입니다.

   2. 토큰이 유효한지 검증하는 메서드이다. 

      Properties에 선언한 비밀값과 함께 토큰 복호화를 진행한다. 이때 복호화 과정에서 에러가 발생하지 않으면 유효한 토큰이고, 에러가 발생하지 않으면 유효하지 않은 토큰이다. 

   3. 토큰 복호화 작업을 마치면 그후엔 토큰을 기반으로 인증정보를 생성한다. 

      - `Set<SimpleGrantedAuthority> authorities = Collections.singleton(new SimpleGrantedAuthority("ROLE_USER"));` :  사용자에게 부여된 권한의 목록을 만든다. 여기서는 하나의 권한 "ROLE_USER"를 사용자에게 부여한다. 
      - `return new UsernamePasswordAuthenticationToken(new org.springframework.security.core.userdetails.User(claims.getSubject
        	(), "", authorities), token, authorities);` : 사용자의 인증 정보를 통해 Authentication 객체를 만든다. 이때 만들어진 Authentication 객체는 Spring Security의 `SecurityContext`에 저장되어, 이후 인증된 사용자의 정보를 제공한다. 

   4. 토큰의 클레임에서 id키로 저장된 값을 가져와 반환한다.



## RefreshToken 만들기

1. RefreshToken 은 서버의 DB에 저장을 해야한다. 따라서 entity를 만든다. 

   ```java
   @NoArgsConstructor
   @Getter
   @Entity
   public class RefreshToken {
   
   	@Id
   	@GeneratedValue(strategy = GenerationType.IDENTITY)
   	@Column(name = "id", updatable = false)
   	private Long id;
   
   	@Column(name = "user_id", nullable = false, unique = true)
   	private Long userId;
   
   	@Column(name = "refresh_token", nullable = false)
   	private String refreshToken;
   
   	public RefreshToken(Long userId, String refreshToken) {
   		this.userId = userId;
   		this.refreshToken = refreshToken;
   	}
   
   	public RefreshToken update(String newRefreshToken) {
   		this.refreshToken = newRefreshToken;
   
   		return this;
   	}
   
   }
   ```

2. 저장을 해야 함으로 Repository도 만든다. 

   ```java
   public interface RefreshTokenRepository extends JpaRepository<RefreshToken,Long> {
   	Optional<RefreshToken> findByToken(Long userId);
   	Optional<RefreshToken> deleteByToken(String refreshToken);
   }
   ```

3. 토큰을 위한 필터를 만들어야한다. 

   실제 요청이 왔을때 헤더에 토큰이 존재하며, 해당 토큰이 유효 토큰이라면 Security의 ContextHolder에 인증 정보를 저장해야한다. 

   ![image-20230609152355053](https://raw.githubusercontent.com/CDBchan/Typora-img/main/img/image-20230609152355053.png)

   ```java
   @RequiredArgsConstructor
   public class TokenAuthenticationFilter extends OncePerRequestFilter {
   
   	private final TokenProvider tokenProvider;
   	private final static String HEADER_AUTHORIZATION = "Authorization";
   	private final static String TOKEN_PREFIX = "Bearer ";
   
   	@Override
   	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
   		FilterChain filterChain) throws ServletException, IOException {
   		
       // 요청헤더의 Authtorization 키의 값 조회
   		String authorizationHeader = request.getHeader(HEADER_AUTHORIZATION);
       // 가져온 값에서 접두사 제거
   		String token = getAccessToken(authorizationHeader);
   
       //헤당 토큰이 유효한지 확인후 유효하다면 ContextHolder에 인증 정보 저장
   		if (tokenProvider.validToken(token)) {
   			Authentication authentication = tokenProvider.getAuthentication(token);
   			SecurityContextHolder.getContext().setAuthentication(authentication);
   		}
   
       //doFilter :  해당 필터를 거치면서 변경된 request,response를 다음 필터에서 사용할수 있게 한다.
       //궁금증: doFilter가 없다면 다음 필터가 실행이 안되나? ㅇㅇ 안된데.
       //만약 인증 또는 인가 실패시 doFilter를 호출하지 않고 클라이언트로 바로 오류 응답을 보낼수 있데
   		filterChain.doFilter(request, response);
   	}
   
   	private String getAccessToken(String authorizationHeader) {
   		if (authorizationHeader != null && authorizationHeader.startsWith(TOKEN_PREFIX)) {
   			return authorizationHeader.substring(TOKEN_PREFIX.length());
   		}
   
   		return null;
   	}
   }
   ```

   `SecurityContextHolder.getContext().setAuthentication(authentication)` 은 SecurityContext 객체에 현재의 인증 정보를 설정하는 방법이다.

   SecurityContextHolder는 현재 스레드의 보안 컨텍스트에 접근하는 데 사용되며, 여기에는 `Authentication` 객체가 포함되어 있고, 이는 현재 인증된 주체에 대한 정보를 나타냅니다.

   즉, 이 코드는 주어진 `Authentication` 객체(인증 정보)를 현재 보안 컨텍스트에 설정하고, 이후에는 `SecurityContextHolder.getContext().getAuthentication()`를 통해 인증 정보를 가져올 수 있다.





## 리프레시 토큰을 통해 새로운 토큰을 발급하는 API 구현하기

1. UserService 에 findById 메서드 추가하기. (토큰을 생성할때 User 객체가 필요하다. 따라서 RefreshToken을 통해 새로운 Token을 생성하기위해 userId를 통해 해당 User를 찾을수 있는 메서드를 추가했다.)

   ```java
   public User findById(Long userId) {
       return userRepository.findById(userId)
         .orElseThrow(() -> new IllegalArgumentException("User not found"));
   }
   ```

2. RefreshTokenService 클래스에 findByRefreshToken 메서드 추가하기 (추후 RefreshToken 을 통해 해당 토큰이 DB에 존재하는지 확인하기위해 사용한다)

   ```java
   public RefreshToken findByRefreshToken(String refreshToken) {
       return refreshTokenRepository.findByRefreshToken(refreshToken)
         .orElseThrow(() -> new IllegalArgumentException("Unexpected token"));
   }
   ```

3. 최종적으로 TokenService 클래스에 createNewAccessToken 메서드 추가하기 

   ```java
   public String createNewAccessToken(String refreshToken) {
       if(!tokenProvider.validToken(refreshToken)) {
         throw new IllegalArgumentException("Invalid refresh token");
       }
       Long userId = refreshTokenService.findByRefreshToken(refreshToken).getUserId();
       User user = userService.findById(userId);
   
       return tokenProvider.generateToken(user, Duration.ofHours(2));
   }
   ```

   