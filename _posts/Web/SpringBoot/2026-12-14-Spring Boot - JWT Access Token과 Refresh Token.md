---
layout: post

title: "[SpringBoot] Spring Boot - JWT Access Token과 Refresh Token"

excerpt_image: /assets/images/thumbnails/spring-boot.png

categories:
  - Web

tags:
  - Spring Security
  - OAuth2
  - JWT
  - Refresh Token
  - Cookie

toc: true
toc_sticky: true

published: true

date: 2026-12-14
last_modified_at: 2026-12-14
---

## 들어가며

[Google OAuth2 로그인과 회원가입](/web/2026/12/14/Spring-Boot-Google-OAuth2-로그인과-회원가입.html)에서 로그인한 사용자를 회원으로 만드는 데까지 했습니다. 이번에는 로그인한 사용자에게 **토큰을 발급**하고, 이후 API 요청에서 **토큰으로 사용자를 확인**하는 과정을 정리합니다.

## 1. 토큰을 어떻게 전달할까

### 피하는 방법

* **URL 파라미터로 전달**: 리다이렉트할 때 `?token=...`으로 넘기면 브라우저 기록, 서버 로그, Referer 헤더 등에 남아 **탈취 위험**이 있습니다.
* **JWT 하나만 발급**: JWT가 탈취되면 만료될 때까지 그 사용자인 척할 수 있습니다.

### 선택한 방법

* **Access Token(JWT)** 은 유효기간을 **아주 짧게** 줍니다.
* 대신 **Refresh Token** 을 따로 발급해서, Access Token이 만료되면 새로 받게 합니다.
* Refresh Token도 탈취될 수 있으므로, JavaScript가 읽을 수 없는 **HttpOnly 쿠키**에 보관합니다.

### 전체 흐름

```
1. Google 로그인 성공
2. 서버: Refresh Token 발급 → HttpOnly 쿠키에 담고 → 프론트 /auth/callback 으로 리다이렉트
3. 프론트: 쿠키 값을 꺼내지 않고 POST /api/v1/auth/refresh 요청만 보냄
           (쿠키는 브라우저가 알아서 실어 보냄)
4. 서버: 쿠키의 Refresh Token 확인 → Access Token(JWT)을 응답 본문으로 줌
5. 프론트: 받은 Access Token을 Authorization: Bearer 헤더에 담아 API 호출
```

## 2. JWT

JWT는 `헤더.내용.서명` 세 부분이 `.`으로 이어진 문자열입니다.

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIyIiwicm9sZSI6IlVTRVIi... . XFlMHThSKeacuVad...
       헤더                          내용(claims)                      서명
```

* **내용은 암호화가 아니라 Base64 인코딩**일 뿐이라 누구나 디코딩해서 읽을 수 있습니다. 비밀번호 같은 민감한 값은 넣으면 안 됩니다.
* 그러면 누군가 내용을 고쳐서 보낼 수도 있겠죠. 이걸 막는 것이 **서명**입니다.
* 서명은 **서버만 아는 비밀키**로 만든 값으로, "이 내용은 내가 만들었다"를 증명합니다. 내용이 한 글자라도 바뀌면 서명이 맞지 않아 검증에 실패합니다.

서명 방식은 **HS256**(HMAC-SHA256, 같은 비밀키로 서명하고 검증)을 사용합니다. 비밀키는 256비트 이상이어야 하므로 아래처럼 랜덤으로 만듭니다.

```bash
openssl rand -base64 32
```

### 설정 값

```yaml
app:
  name: my-app
  frontend-url: http://localhost:5173
  jwt:
    secret: ${JWT_SECRET}
    access-token-ttl: 15m
    refresh-token-ttl: 14d
  cookie:
    secure: false   # 로컬(http)은 false, 운영(https)은 true
```

Spring은 `15m`, `14d` 같은 값을 `Duration`으로 바로 바꿔 줍니다.

## 3. Access Token 발급

### JwtConfig

비밀키로 JWT를 만드는 **Encoder**와 검증하는 **Decoder**를 Bean으로 등록합니다. `spring-boot-starter-oauth2-resource-server`에 들어 있는 Nimbus 구현체를 사용합니다.

```java
@Configuration
public class JwtConfig {

    @Bean
    public SecretKey jwtSecretKey(@Value("${app.jwt.secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }

    @Bean
    public JwtEncoder jwtEncoder(SecretKey jwtSecretKey) {
        return new NimbusJwtEncoder(new ImmutableSecret<>(jwtSecretKey));
    }

    @Bean
    public JwtDecoder jwtDecoder(SecretKey jwtSecretKey) {
        return NimbusJwtDecoder.withSecretKey(jwtSecretKey)
                .macAlgorithm(MacAlgorithm.HS256)
                .build();
    }
}
```

`JwtDecoder` Bean이 있으면 뒤에서 설정할 Resource Server가 이걸 가져다 토큰을 검증합니다.

### JwtProvider

```java
@Component
@RequiredArgsConstructor
public class JwtProvider {

    private final JwtEncoder jwtEncoder;

    @Value("${app.jwt.access-token-ttl}")
    private Duration accessTokenTtl;

    @Value("${app.name}")
    private String appName;

    public String createAccessToken(Member member) {
        Instant now = Instant.now();

        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer(appName)                                    // iss: 발급자
                .subject(String.valueOf(member.getMemberId()))      // sub: 회원 ID
                .claim("role", member.getRole().name())             // 권한
                .issuedAt(now)                                      // iat: 발급 시각
                .expiresAt(now.plus(accessTokenTtl))                // exp: 만료 시각
                .build();

        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

### 지연 로딩 문제: @EntityGraph

`SocialAccount`로 `Member`를 찾아오는데, 연관관계가 **지연 로딩(LAZY)** 이라 `Member` 자리에는 ID만 가진 **프록시 객체**가 들어 있습니다. 트랜잭션이 끝난 뒤 성공 핸들러에서 `member.getRole()`처럼 다른 필드를 꺼내려 하면 초기화할 수 없어 예외가 납니다.

이 조회에서만 `Member`를 함께 가져오도록 `@EntityGraph`를 붙입니다.

```java
@EntityGraph(attributePaths = "member")
Optional<SocialAccount> findByProviderAndProviderUserId(String provider, String providerUserId);
```

이제 성공 핸들러에서 로그로 찍어 보면 Access Token이 정상적으로 만들어집니다. (토큰 값은 가렸습니다.)

![Access Token 발급 로그](/assets/images/posts/2026-12-14-Spring%20Boot%20-%20JWT%20Access%20Token과%20Refresh%20Token/file-20261214142910401.png)

## 4. Refresh Token

### 왜 DB에 저장하나

JWT는 **stateless**입니다. 서버가 따로 저장하지 않으니, 탈취 사실을 알게 되어도 이미 발급된 JWT를 **서버에서 지울 방법이 없습니다**. 그래서 Access Token은 짧게 주고, **stateful한 Refresh Token을 DB에 저장해서 폐기하는 방식**으로 관리합니다. DB에 저장한다는 건 엔티티(도메인)가 필요하다는 뜻입니다.

### 설계 원칙

| 원칙 | 이유 |
| --- | --- |
| **256비트 완전 랜덤 값** | 추측하거나 대입 공격(brute force)으로 맞힐 수 없음 |
| **DB에는 해시값만 저장** | DB가 유출되어도 원문 토큰을 알 수 없음. 원문은 쿠키로만 발급 |
| **한 번 쓴 토큰은 폐기하고 새로 발급** (Rotation) | 탈취된 토큰이 오래 살아남지 못함 |

### RefreshToken 엔티티

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Member member;

    @Column(length = 64, nullable = false, unique = true)
    private String tokenHash;     // SHA-256 hex = 64글자

    private Instant expiresAt;
    private Instant revokedAt;    // 폐기 시각 (null이면 사용 가능)

    public static RefreshToken create(Member member, String tokenHash, Instant expiresAt) { ... }

    public boolean isUsable(Instant now) {
        return revokedAt == null && now.isBefore(expiresAt);
    }

    public void revoke(Instant now) {
        this.revokedAt = now;
    }
}
```

### AuthService

```java
@Service
@RequiredArgsConstructor
public class AuthService {

    // 일반 Random은 다음 값을 예측할 수 있어서 SecureRandom 사용, 생성 비용이 커서 static으로 하나만
    private static final SecureRandom RANDOM = new SecureRandom();

    private final IRefreshTokenRepository refreshTokenRepository;
    private final JwtProvider jwtProvider;

    @Value("${app.jwt.refresh-token-ttl}")
    private Duration refreshTokenTtl;

    // 발급
    @Transactional
    public String issueRefreshToken(Member member) {
        byte[] bytes = new byte[32]; // 256비트
        RANDOM.nextBytes(bytes);

        // URL-safe Base64: 일반 Base64의 +, / 가 URL·쿠키에서 문제를 일으켜서 -, _ 로 바꿈
        String raw = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        refreshTokenRepository.save(RefreshToken.create(member, hash(raw), Instant.now().plus(refreshTokenTtl)));

        return raw; // 원문은 저장하지 않고 쿠키로만 내보냄
    }

    // 재발급: 지금 토큰은 폐기하고 Access Token + 새 Refresh Token 발급
    @Transactional
    public TokenPair refresh(String rawRefreshToken) {
        Instant now = Instant.now();

        RefreshToken saved = refreshTokenRepository.findByTokenHash(hash(rawRefreshToken))
                .filter(token -> token.isUsable(now))
                .orElseThrow(InvalidRefreshTokenException::new);

        saved.revoke(now);

        Member member = saved.getMember();
        return new TokenPair(jwtProvider.createAccessToken(member), issueRefreshToken(member));
    }

    // 로그아웃: 토큰 회수
    @Transactional
    public void logout(String rawRefreshToken) {
        refreshTokenRepository.findByTokenHash(hash(rawRefreshToken))
                .ifPresent(token -> token.revoke(Instant.now()));
    }

    // 해시 함수: 어떤 입력이든 고정 길이 값을 만들고, 같은 입력이면 같은 결과가 나오지만
    // 결과로 원본을 알아낼 수는 없음
    private static String hash(String raw) {
        try {
            byte[] digest = MessageDigest.getInstance("SHA-256").digest(raw.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest); // 64글자 → token_hash 컬럼 길이와 일치
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e); // SHA-256은 모든 JVM에 있어서 실제로는 발생하지 않음
        }
    }
}
```

> `refresh`와 `logout`의 `revoke()`는 엔티티 값만 바꾸고 `save`를 부르지 않습니다. **변경 감지(dirty checking)** 로 update가 나가려면 메서드에 `@Transactional`이 꼭 있어야 합니다. 빠뜨리면 폐기가 DB에 반영되지 않아 같은 토큰을 계속 쓸 수 있습니다.

DB에서는 원문이 아니라 해시로 찾습니다. 같은 원문은 항상 같은 해시가 나오므로, 들어온 쿠키 값을 해시해서 `token_hash`로 조회하면 됩니다.

### 쿠키 유틸

```java
@Component
public class RefreshTokenCookie {

    public static final String NAME = "refresh_token";
    private static final String PATH = "/api/v1/auth";

    @Value("${app.jwt.refresh-token-ttl}")
    private Duration refreshTokenTtl;

    @Value("${app.cookie.secure}")
    private boolean secure;

    public ResponseCookie create(String refreshToken) {
        return base(refreshToken).maxAge(refreshTokenTtl).build();
    }

    public ResponseCookie clear() {
        return base("").maxAge(0).build();
    }

    private ResponseCookie.ResponseCookieBuilder base(String value) {
        return ResponseCookie.from(NAME, value)
                .httpOnly(true)     // JavaScript에서 읽을 수 없음
                .secure(secure)     // https에서만 전송 (운영)
                .sameSite("Lax")    // 다른 사이트에서 보내는 POST에는 실리지 않음
                .path(PATH);        // /api/v1/auth 요청에만 실림
    }
}
```

`path`를 `/api/v1/auth`로 제한하면, 일반 API 요청에는 Refresh Token이 실리지 않고 재발급/로그아웃 요청에만 실립니다.

## 5. 성공 핸들러에서 Refresh Token 발급

```java
@Component
@RequiredArgsConstructor
public class OAuth2LoginSuccessHandler implements AuthenticationSuccessHandler {

    @Value("${app.frontend-url}")
    private String frontendUrl;

    private final MemberService memberService;
    private final AuthService authService;
    private final RefreshTokenCookie refreshTokenCookie;

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
            Authentication authentication) throws IOException, ServletException {
        OAuth2AuthenticationToken token = (OAuth2AuthenticationToken) authentication;
        String registrationId = token.getAuthorizedClientRegistrationId();
        OAuth2User user = token.getPrincipal();

        Member member = memberService.signUpOrLogin(registrationId, user.getAttribute("sub"),
                user.getAttribute("email"), user.getAttribute("picture"));

        // Refresh Token 발급 → 쿠키
        String refreshToken = authService.issueRefreshToken(member);
        response.addHeader(HttpHeaders.SET_COOKIE, refreshTokenCookie.create(refreshToken).toString());

        // Google 로그인 과정에서 쓴 세션 정리 (이후로는 토큰으로 인증)
        HttpSession session = request.getSession(false);
        if (session != null) {
            session.invalidate();
        }
        SecurityContextHolder.clearContext();

        response.sendRedirect(frontendUrl + "/auth/callback");
    }
}
```

OAuth2 로그인 과정(Google로 갔다가 돌아오는 사이)에는 상태를 들고 있어야 해서 세션을 씁니다. 로그인이 끝나면 더 이상 필요 없으므로 정리합니다.

## 6. 재발급, 로그아웃 API

```java
@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;
    private final RefreshTokenCookie refreshTokenCookie;

    @PostMapping("/refresh")
    public ResponseEntity<AccessTokenResponse> refresh(
            @CookieValue(name = RefreshTokenCookie.NAME, required = false) String refreshToken) {
        if (refreshToken == null) {
            // 토큰 없음 → 다시 로그인 필요
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
        try {
            TokenPair tokens = authService.refresh(refreshToken);
            return ResponseEntity.ok()
                    .header(HttpHeaders.SET_COOKIE, refreshTokenCookie.create(tokens.refreshToken()).toString())
                    .body(new AccessTokenResponse(tokens.accessToken()));
        } catch (InvalidRefreshTokenException e) {
            // 못 쓰는 토큰이면 브라우저 쿠키도 지워서 다음에 또 보내지 않게 함
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                    .header(HttpHeaders.SET_COOKIE, refreshTokenCookie.clear().toString())
                    .build();
        }
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(
            @CookieValue(name = RefreshTokenCookie.NAME, required = false) String refreshToken) {
        if (refreshToken != null) {
            authService.logout(refreshToken);
        }
        return ResponseEntity.noContent()
                .header(HttpHeaders.SET_COOKIE, refreshTokenCookie.clear().toString())
                .build();
    }
}
```

컨트롤러 경로(`/api/v1/auth`)는 쿠키의 `path`, SecurityConfig의 `permitAll` 경로와 **반드시 맞아야** 합니다. 하나라도 어긋나면 쿠키가 안 실리거나 401이 납니다.

## 7. 요청마다 토큰 검증하기

지금까지는 토큰을 **발급**했습니다. 이제 API 요청에 토큰이 올라왔을 때 **어떤 회원인지, 정상 토큰인지** 확인해야 합니다.

```
Authorization: Bearer <JWT> 검증 → 토큰을 로그인 정보(Authentication)로 변환 → 실패하면 401
```

Spring Security의 **OAuth2 Resource Server** 기능이 이 과정을 해 줍니다. 서명·만료 검증은 앞에서 등록한 `JwtDecoder`가 하고, 변환 부분만 직접 만듭니다.

### Converter를 직접 만드는 이유

기본 변환기는

* principal에 `Jwt` 객체를 통째로 넣어서, 컨트롤러마다 `Long.valueOf(jwt.getSubject())`를 반복해야 하고
* 권한을 `scope` claim에서 `SCOPE_xxx`로 만들어서, 우리가 넣은 `role` claim은 무시됩니다.

직접 만들면 컨트롤러에서 `@AuthenticationPrincipal Long memberId`로 바로 받을 수 있고, `hasRole("ADMIN")` 같은 권한 검사도 `role` claim 기준으로 쓸 수 있습니다.

```java
@Component
public class MemberIdAuthenticationConverter implements Converter<Jwt, AbstractAuthenticationToken> {

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        Long memberId = Long.valueOf(jwt.getSubject());
        String role = jwt.getClaimAsString("role");

        var authorities = List.of(new SimpleGrantedAuthority("ROLE_" + role));
        return new UsernamePasswordAuthenticationToken(memberId, jwt, authorities);
    }
}
```

**`UsernamePasswordAuthenticationToken`을 쓰는 이유:** 이름은 "비밀번호 로그인용"처럼 보이지만, 실제로는 principal, credentials, 권한을 담는 범용 인증 객체입니다. 인자 3개짜리 생성자는 "인증 완료" 상태로 만들어 줍니다.

### 최종 SecurityConfig

```java
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {

    private final OAuth2LoginSuccessHandler oAuth2LoginSuccessHandler;
    private final MemberIdAuthenticationConverter memberIdAuthenticationConverter;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/error", "/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/ping").permitAll()
                .requestMatchers(HttpMethod.POST, "/api/v1/auth/refresh", "/api/v1/auth/logout").permitAll()
                .anyRequest().authenticated())  // 나머지는 모두 로그인 필요
            .oauth2Login(oauth2 -> oauth2.successHandler(oAuth2LoginSuccessHandler))
            .oauth2ResourceServer(resource -> resource
                .jwt(jwt -> jwt.jwtAuthenticationConverter(memberIdAuthenticationConverter)))
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)));

        return http.build();
    }
    // corsConfigurationSource() 생략
}
```

* `oauth2ResourceServer().jwt()`: `Authorization: Bearer` 헤더의 JWT를 `JwtDecoder`로 검증하고, Converter로 `Authentication`을 만듭니다.
* `authenticationEntryPoint`: 인증 실패 시 로그인 페이지로 리다이렉트하는 대신 **401**만 응답합니다. API 서버라 프론트가 401을 받고 `/refresh`를 호출하면 됩니다.
* `csrf.disable()`: API 인증은 쿠키가 아닌 Authorization 헤더로 하므로 CSRF 공격 대상이 아닙니다. 쿠키를 쓰는 `/refresh`, `/logout`은 `SameSite=Lax` 쿠키라 다른 사이트에서 보낸 POST에는 실리지 않습니다.

## 8. 내 정보 조회 API로 확인

```java
public record MemberProfileResponse(
        Long memberId,
        String nickname,
        String avatarUrl,
        UserRole userRole,
        int activityScore,
        int creditBalance) {

    public static MemberProfileResponse from(Member member) {
        return new MemberProfileResponse(
                member.getMemberId(),
                member.getNickname(),
                member.getAvatarUrl(),
                member.getRole(),
                member.getActivityScore(),
                member.getCreditBalance());
    }
}
```

```java
@RestController
@RequestMapping("/api/v1/members")
@RequiredArgsConstructor
public class MemberController {

    private final MemberService memberService;

    @GetMapping("/me")
    public MemberProfileResponse me(@AuthenticationPrincipal Long memberId) {
        return MemberProfileResponse.from(memberService.getActiveMember(memberId));
    }
}
```

Converter 덕분에 `@AuthenticationPrincipal Long memberId`로 회원 ID를 바로 받습니다. 토큰 없이 호출하면 401, Access Token을 Bearer 헤더에 담아 호출하면 내 정보가 나옵니다.

## 정리

| | Access Token (JWT) | Refresh Token |
| --- | --- | --- |
| 형태 | 서명된 JWT | 256비트 랜덤 문자열 |
| 저장 (서버) | 저장 안 함 (stateless) | 해시값만 DB에 저장 (stateful) |
| 저장 (클라이언트) | 프론트가 보관, Authorization 헤더로 전송 | HttpOnly 쿠키, 브라우저가 자동 전송 |
| 유효기간 | 짧게 (예: 15분) | 길게 (예: 14일) |
| 폐기 | 불가 (만료까지 유효) | DB에서 revoke, 사용할 때마다 교체 |

* 토큰을 URL로 넘기지 않고, Refresh Token은 **HttpOnly 쿠키**로만 전달
* Access Token은 짧게, Refresh Token은 **DB에 해시로 저장**하고 **사용할 때마다 교체**
* 검증은 **Resource Server + JwtDecoder**, 변환은 **커스텀 Converter**로 `memberId`와 `role`을 꺼냄
