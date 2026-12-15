---
layout: post

title: "[SpringBoot] Spring Boot - Google OAuth2 로그인과 회원가입"

excerpt_image: /assets/images/thumbnails/spring-boot.png

categories:
  - Web

tags:
  - Spring Security
  - OAuth2
  - Google Login

toc: true
toc_sticky: true

published: true

date: 2026-12-14
last_modified_at: 2026-12-14
---

## 들어가며

Spring Security의 `oauth2Login`으로 **Google 로그인**을 붙이고, 로그인에 성공한 사용자를 **가입 또는 로그인** 처리하는 데까지 정리합니다. 로그인 이후 JWT를 발급하는 과정은 [다음 글](/web/2026/12/14/Spring-Boot-JWT-Access-Token과-Refresh-Token.html)에서 다룹니다.

* 백엔드: Spring Boot (`localhost:8080`)
* 프론트엔드: React + Vite (`localhost:5173`)

## 1. Google Cloud Console에서 클라이언트 만들기

Google Cloud Console → **API 및 서비스 → 사용자 인증 정보 → OAuth 클라이언트 ID 만들기**에서 클라이언트를 만듭니다.

* 애플리케이션 유형: **웹 애플리케이션**
* 승인된 JavaScript 원본: `http://localhost:5173` (프론트엔드 주소)
* 승인된 리디렉션 URI: `http://localhost:8080/login/oauth2/code/google`

![OAuth 클라이언트 ID 만들기](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20Google%20OAuth2%20로그인과%20회원가입/file-20261214104048326.png)

![승인된 리디렉션 URI](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20Google%20OAuth2%20로그인과%20회원가입/file-20261214104059288.png)

리디렉션 URI는 Google이 로그인 결과(인가 코드)를 돌려보내는 주소입니다. Spring Security가 기본으로 처리하는 경로가 `/login/oauth2/code/{registrationId}` 이므로 그대로 맞춰 줍니다.

만들고 나면 **클라이언트 ID**와 **클라이언트 보안 비밀번호**가 나옵니다.

## 2. application.yml

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - email
              - profile
```

* client-id / secret은 코드에 직접 쓰지 않고 **환경 변수**로 주입합니다.
* Google은 Spring Security가 주소(인가/토큰/사용자 정보 URL)를 이미 알고 있는 provider라서, `registration`만 적으면 됩니다.

## 3. SecurityConfig

```java
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/swagger-ui.html", "/swagger-ui/**").permitAll())
            .oauth2Login(Customizer.withDefaults());

        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:5173"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);  // 쿠키를 주고받으려면 필요

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

### 동작 확인

브라우저에서 아래 주소를 엽니다.

```
http://localhost:8080/oauth2/authorization/google
```

Google 계정 선택 화면이 뜹니다.

![Google 계정 선택 화면](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20Google%20OAuth2%20로그인과%20회원가입/file-20261214104423012.png)

`localhost:8080/login`으로 가면 Spring Security가 기본으로 만들어 주는 로그인 페이지도 볼 수 있습니다. 여기까지 뜨면 설정은 잘 된 것입니다.

![Spring Security 기본 로그인 페이지](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20Google%20OAuth2%20로그인과%20회원가입/file-20261214104435440.png)

## 4. 로그인 성공 핸들러

기본 설정은 로그인 후 원래 요청하던 페이지로 보내 줍니다. 우리는 로그인이 끝나면 **프론트엔드로 리다이렉트**해야 하므로 `AuthenticationSuccessHandler`를 직접 만듭니다.

```java
@Slf4j
@Component
public class OAuth2LoginSuccessHandler implements AuthenticationSuccessHandler {

    @Value("${app.frontend-url}")
    private String frontendUrl;

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
            Authentication authentication) throws IOException, ServletException {
        OAuth2AuthenticationToken token = (OAuth2AuthenticationToken) authentication;
        String registrationId = token.getAuthorizedClientRegistrationId(); // "google"
        OAuth2User user = token.getPrincipal();

        log.info("OAuth2 로그인 성공 : registrationId={}, attributes={}", registrationId, user.getAttributes());

        response.sendRedirect(frontendUrl);
    }
}
```

SecurityConfig에 핸들러를 등록합니다.

```java
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {

    private final OAuth2LoginSuccessHandler oAuth2LoginSuccessHandler;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/swagger-ui.html", "/swagger-ui/**").permitAll())
            .oauth2Login(oauth2 -> oauth2.successHandler(oAuth2LoginSuccessHandler));

        return http.build();
    }
    // corsConfigurationSource() 생략
}
```

로그인이 끝나면 `localhost:5173`으로 리다이렉트됩니다.

![로그인 후 프론트엔드로 리다이렉트](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20Google%20OAuth2%20로그인과%20회원가입/file-20261214105841138.png)

## 5. 가입 또는 로그인

이제 성공 핸들러에서 할 일은 하나입니다.

* **가입된 사용자**면 그 회원으로 로그인
* **처음 온 사용자**면 회원을 새로 만듦

### 회원과 소셜 계정 분리

회원(`Member`)과 소셜 계정(`SocialAccount`)을 나눠 둡니다. 소셜 계정은 `provider`(google)와 `providerUserId`(Google의 `sub`)로 식별합니다. 이렇게 나누면 나중에 카카오, 깃허브 같은 로그인을 같은 회원에 연결하기 쉽습니다.

> 이메일이 아니라 **`sub`** 로 식별하는 이유: `sub`는 Google 계정마다 고유하고 바뀌지 않는 ID입니다. 이메일은 바뀔 수 있습니다.

### MemberService

```java
@Service
@RequiredArgsConstructor
public class MemberService {

    private final IMemberRepository memberRepository;
    private final ISocialAccountRepository socialAccountRepository;

    @Transactional
    public Member signUpOrLogin(String provider, String providerUserId, String email, String avatarUrl) {
        return socialAccountRepository.findByProviderAndProviderUserId(provider, providerUserId)
                .map(SocialAccount::getMember)
                .orElseGet(() -> signUp(provider, providerUserId, email, avatarUrl));
    }

    private Member signUp(String provider, String providerUserId, String email, String avatarUrl) {
        Member newMember = memberRepository.save(Member.create(generateNickname(), UserRole.USER, avatarUrl));
        socialAccountRepository.save(SocialAccount.create(newMember, provider, providerUserId, email));
        return newMember;
    }

    // 겹치지 않는 임시 닉네임 생성
    private String generateNickname() {
        String nickname;
        do {
            nickname = "user_" + UUID.randomUUID().toString().substring(0, 8);
        } while (memberRepository.existsByNickname(nickname));
        return nickname;
    }
}
```

### 성공 핸들러에서 호출

Google이 넘겨준 사용자 정보(`attributes`)에서 `sub`, `email`, `picture`를 꺼내 넘깁니다.

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class OAuth2LoginSuccessHandler implements AuthenticationSuccessHandler {

    @Value("${app.frontend-url}")
    private String frontendUrl;

    private final MemberService memberService;

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
            Authentication authentication) throws IOException, ServletException {
        OAuth2AuthenticationToken token = (OAuth2AuthenticationToken) authentication;
        String registrationId = token.getAuthorizedClientRegistrationId();
        OAuth2User user = token.getPrincipal();

        Member member = memberService.signUpOrLogin(
                registrationId,
                user.getAttribute("sub"),
                user.getAttribute("email"),
                user.getAttribute("picture"));

        log.info("OAuth2 로그인 성공 : memberId={}", member.getMemberId());

        response.sendRedirect(frontendUrl);
    }
}
```

## 정리

* Google Cloud Console에서 리디렉션 URI를 `/login/oauth2/code/google`로 등록
* `application.yml`에 client-id/secret, `SecurityConfig`에 `oauth2Login`
* 성공 핸들러에서 `sub`로 소셜 계정을 찾아 **있으면 로그인, 없으면 가입**

여기까지는 "누가 로그인했는지"를 서버가 알게 된 상태입니다. 이후 API 요청마다 이 사용자를 어떻게 알아볼지는 [다음 글](/web/2026/12/14/Spring-Boot-JWT-Access-Token과-Refresh-Token.html)에서 JWT와 Refresh Token으로 해결합니다.
