
![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214104048326.png)

![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214104059288.png)

```yml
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

```java
package com.comok.backend.global.security.config;

import java.util.List;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
        .cors(cors -> cors.configurationSource(corsConfigurationSource()))
        .authorizeHttpRequests(auth -> auth.requestMatchers(
        "/api/v1",
        "/swagger-ui.html",
        "/swagger-ui/**").permitAll())
        .oauth2Login(Customizer.withDefaults());

        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:5173"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        return source;
    }
}

```

```
http://localhost:8080/oauth2/authorization/google
```

이거 열면

![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214104423012.png)

![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214104435440.png)

이렇게 뜨면 일단 설정 잘 된거임

그다음에 할거는, 일단 로그인이 잘 되니까 로그인 끝나고 성공 핸들러 달아주는거임

```java
package com.comok.backend.global.oauth2;

import org.springframework.stereotype.Component;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.client.authentication.OAuth2AuthenticationToken;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Component
public class OAuth2LoginSuccessHandler implements AuthenticationSuccessHandler {

    @Value("${app.frontend-url}")
    private String frontendUrl;

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
            Authentication authentication) throws IOException, ServletException {
        OAuth2AuthenticationToken token = (OAuth2AuthenticationToken) authentication;
        String registrationId = token.getAuthorizedClientRegistrationId();// google
        OAuth2User user = token.getPrincipal();

        log.info("OAuth2 로그인 성공 : registractionId={}, attributes={}", registrationId, user.getAttributes());

        response.sendRedirect(frontendUrl);
    }

}
```

일단 기본값으로 달아줌.

이렇게 하고, security 설정에 Oauth2LoginSuccessHandler 넣어주면 됨

```java
package com.comok.backend.global.security.config;

import java.util.List;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import com.comok.backend.global.oauth2.OAuth2LoginSuccessHandler;

import lombok.RequiredArgsConstructor;

@Configuration
@RequiredArgsConstructor
public class SecurityConfig {
    
    private final OAuth2LoginSuccessHandler oAuth2LoginSuccessHandler;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))
                .authorizeHttpRequests(auth -> auth.requestMatchers(
                        "/api/v1",
                        "/swagger-ui.html",
                        "/swagger-ui/**").permitAll())
                .oauth2Login(oauth2 -> oauth2.successHandler(oAuth2LoginSuccessHandler));

        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:5173"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        return source;
    }
}

```

![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214105841138.png)

로그인 끝나고 localhostL5173으로 리다이렉트 됨

그다음은 로그인 핸들링인데, OAuth2LoginSuccessHandler 에서 이제 뭘 해야하냐 가입된 사용자가 있으면 그냥 로그인 시키고, 가입된 사용자가 없으면 새로 만들어야 함

```java
package com.comok.backend.domain.member.service;

import java.util.UUID;

import org.springframework.stereotype.Service;

import com.comok.backend.domain.member.repository.ISocialAccountRepository;
import com.comok.backend.domain.member.data.UserRole;
import com.comok.backend.domain.member.entity.Member;
import com.comok.backend.domain.member.entity.SocialAccount;
import com.comok.backend.domain.member.repository.IMemberRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class MemberService {

    private final IMemberRepository memberRepository;
    private final ISocialAccountRepository socialAccountRepository;

	@Transactional
    public Member signUpOrLogin(String provider, String providerUserId, String email, String avatarUrl) {
        return socialAccountRepository.findByProviderAndProviderUserId(provider, providerUserId)
                .map(SocialAccount::getMember).orElseGet(() -> signUp(provider, providerUserId, email, avatarUrl));
    }

    private Member signUp(String provider, String providerUserId, String email, String avatarUrl) {
        Member newMember = memberRepository.save(Member.create(generateNickname(), UserRole.USER, avatarUrl));
        socialAccountRepository.save(SocialAccount.create(newMember, provider, providerUserId, email));
        return newMember;
    }

    private String generateNickname() {
        String nickname;
        do {
            nickname = "user_" + UUID.randomUUID().toString().substring(0, 8);
        } while (memberRepository.existsByNickname(nickname));
        return nickname;
    }
}

```

```java
package com.comok.backend.global.oauth2;

import org.springframework.stereotype.Component;

import com.comok.backend.domain.member.entity.Member;
import com.comok.backend.domain.member.repository.ISocialAccountRepository;
import com.comok.backend.domain.member.service.MemberService;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.client.authentication.OAuth2AuthenticationToken;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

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
        String registrationId = token.getAuthorizedClientRegistrationId();// google
        OAuth2User user = token.getPrincipal();

        Member member = memberService.signUpOrLogin(registrationId, user.getAttribute("sub"),
                user.getAttribute("email"), user.getAttribute("picture"));

        log.info("OAuth2 로그인 성공 : registractionId={}, attributes={}", registrationId, user.getAttributes());
        log.info("OAuth2 로그인 성공 : member={}", member.getMemberId());

        response.sendRedirect(frontendUrl);
    }

}
```

이제 신규 유저 가입이 되었으니, 로그인할때, jwt 하나 만들어서 유저한테 주는걸 구현함

jwt로 줄건데, 프론트 리다이렉트 할때, url parameter로 주면, 탈취 위험이 있음. 그래서 그 방식은 안쓸거임.
그리고 jwt만 주면 jwt를 탈취 당했을떄, 유저인척을 할 수 있으니까 jwt는 유효기간 엄청 짧게 주고 refresh token을 만들어서 발급할거임.  refresh 토큰도 탈취를 당할 수 있으니 javascript도 못읽는 httpOnly 쿠키 에 보관함.

즉, 로그인 성공하면 refresh token 을 발급하고, httponly 쿠키에 저장하고, redirect 할거임.
프론트는 값을 꺼내지 않고, api/v1/auth/refresh 에 요청만 보냄 
쿠키는 브라우저가 알아서 그 요청에 실어 보냄
서버가 쿠키의 refresh token 을 확인하고jwt를 응답으로 줌
프론트는 받은 jwt 를 로컬 저장소에 넣어놓고 사용하는 방식임

jwt

헤더.내용.서명 세 부분으로 된 문자열임. 내용은 암호화되지 않은 base64라서 누구나 디코딩 할 수 있음

그러면 이걸 디코딩해서 다른 값을 보내서 인증 받을 수도 있음. 그래서 그걸 막는게 서명임.

서명은 서버만 아는 비밀키로, 이 내용은 내가 만들었다는걸 증명하는 키임 내용이 한 글자라도 바뀌면 서명이 맞지 않아서 실패함

서명 방식은 HS256 암호화를 사용함

```
openssl rand -base64 32
```

jwt 설정에서 jwt의 비밀키를 만들고, encoder decoder bean 을 반환하도록 함

```java
package com.comok.backend.global.jwt.config;

import java.nio.charset.StandardCharsets;

import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.jwt.NimbusJwtEncoder;

import com.nimbusds.jose.jwk.source.ImmutableSecret;

@Configuration
public class JwtConfig {
    @Bean
    public SecretKey jwtSecretKey(@Value("${app.jwt.secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }

    @Bean
    public JwtEncoder jwtEncoder(SecretKey jwSecretKey) {
        return new NimbusJwtEncoder(new ImmutableSecret<>(jwtSecretKey(null)));
    }

    @Bean
    public JwtDecoder jwtDecoder(SecretKey jwtSecretKey) {
        return NimbusJwtDecoder.withSecretKey(jwtSecretKey).macAlgorithm(MacAlgorithm.HS256).build();
    }
}

```

Provider 삽입
```java
package com.comok.backend.global.jwt;

import java.time.Duration;
import java.time.Instant;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwsHeader;
import org.springframework.security.oauth2.jwt.JwtClaimsSet;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.JwtEncoderParameters;
import org.springframework.stereotype.Component;

import com.comok.backend.domain.member.entity.Member;

import lombok.RequiredArgsConstructor;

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
                .issuer(appName)
                .subject(String.valueOf(member.getMemberId()))
                .claim("role", member.getRole().name())
                .issuedAt(now)
                .expiresAt(now.plus(accessTokenTtl))
                .build();

        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }

}

```

SocailAccount 기준으로 member를 가져왔는데 지연로딩이기 떄문에 memberId 만 있는 프록시 객체를 반환함. 이거만 찾을때 다 member를 가져오게 해야하는데
```
@EntityGraph(attributePaths = "member")
    public Optional<SocialAccount> findByProviderAndProviderUserId(String provider, String providerUserId);
```
이렇게 하면 됨

![](assets/images/posts/2026-12-14-Spring%20oauth2%20+%20jwt/file-20261214142910401.png)

잘뜸

이제 Access Token 발급이 완료 되었으니까 뭘 해야 하냐면, Referesh Token 을 만들어야함.

Jwt는 stateless 한거니까 중간에 만약 탈취를 당했다는걸 서버 관리자가 알게되었음. 그러면 stateless 한 jwt를 우리가 어떻게 삭제할 수 없음. 그래서 stateful 한 refresh 토큰을 지우는 식으로 관리할거임. stateful 하기 때문에 디비에 저장을 해야함 그러면 도메인이 필요하다는 말임

디비에 저장할때도 원문이 아니라 해시값만 저장함. 원문은 쿠키로만 발급됨

한번 쓴 토큰은 폐기하고 새 토큰을 줌. 털린 토큰이 오래 살아남지 못하게 함

refresh token 은 256비트 완전 랜덤한 값을 사용함. 대입공격 안됨.

```java
package com.comok.backend.domain.member.service;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.time.Duration;
import java.time.Instant;
import java.util.Base64;
import java.util.HexFormat;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import com.comok.backend.domain.member.data.TokenPair;
import com.comok.backend.domain.member.entity.Member;
import com.comok.backend.domain.member.entity.RefreshToken;
import com.comok.backend.domain.member.exception.InvalidRefreshTokenException;
import com.comok.backend.domain.member.repository.IRefreshTokenRepository;
import com.comok.backend.global.jwt.provider.JwtProvider;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class AuthService {

    private final IRefreshTokenRepository refreshTokenRepository;
    private final JwtProvider jwtProvider;

    // 일반 랜덤 알고리즘은 다음 값을 예측할 수 있음, 생성 비용이 커서 static 으로 설정
    private static final SecureRandom RANDOM = new SecureRandom();

    @Value("${app.jwt.refresh-token-ttl}")
    private Duration refreshTokenTil;

    // 발급
    @Transactional
    public String issueRefreshToken(Member member) {
        byte[] bytes = new byte[32];// 256비트 랜덤
        RANDOM.nextBytes(bytes);

        // url encoder 를 쓰는 이유는 base64에 있는 +,/ 가 url 에서 문제를 일으켜서 -,_로 바꿈
        String raw = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        refreshTokenRepository.save(RefreshToken.create(member, hash(raw), Instant.now().plus(refreshTokenTil)));

        return raw;
    }

    // 재발급(현 refresh token 폐기하고 새로 발급)
    public TokenPair refresh(String rawRefreshToken) {
        Instant now = Instant.now();

        RefreshToken saved = refreshTokenRepository.findByTokenHash(hash(rawRefreshToken))
                .filter(token -> token.isUsable(now)).orElseThrow(InvalidRefreshTokenException::new);

        saved.revoke(now);

        Member member = saved.getMember();

        return new TokenPair(jwtProvider.createAccessToken(member), issueRefreshToken(member));
    }

    // 로그아웃(토큰 회수)
    public void logout(String rawRefreshToken) {
        refreshTokenRepository.findByTokenHash(hash(rawRefreshToken)).ifPresent(token -> token.revoke(Instant.now()));
    }

    // 해쉬 만들기
    // 해시 함수는 어떤 데이터를 넣든 고정된 길이의 값을 뽑아서 주는 함수임.
    // 같은 입력값이면 같은 결과가 나옴. 근데 해시로 원본을 알아낼 수는 없음
    private static String hash(String raw) {
        try {
            byte[] digest = MessageDigest.getInstance("SHA-256").digest(raw.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest); // 64글자 → token_hash 컬럼 길이와 일치
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e); // SHA-256 은 모든 JVM 에 있어서 실제로는 안 남
        }
    }

}

```

그다음에 쿠키 넣는 유틸 만듦
```java
app:
  frontend-url: http://localhost:5173
  name: solvIt
  cookie:
    secure: false   # 로컬(http)은 false, 운영(https)은 true
```
```java
package com.comok.backend.global.jwt.cookie;

import java.time.Duration;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.ResponseCookie;
import org.springframework.stereotype.Component;

@Component
public class RefreshTokenCookie {
    private static final String NAME = "refresh_token";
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
                .httpOnly(true)
                .secure(secure)
                .sameSite("Lax")
                .path(PATH);
    }
}

```

```java
package com.comok.backend.global.oauth2;

import org.springframework.stereotype.Component;

import com.comok.backend.domain.member.entity.Member;
import com.comok.backend.domain.member.service.AuthService;
import com.comok.backend.domain.member.service.MemberService;
import com.comok.backend.global.jwt.cookie.RefreshTokenCookie;
import com.comok.backend.global.jwt.provider.JwtProvider;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;

import java.io.IOException;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpHeaders;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.oauth2.client.authentication.OAuth2AuthenticationToken;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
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
        String registrationId = token.getAuthorizedClientRegistrationId();// google
        OAuth2User user = token.getPrincipal();

        Member member = memberService.signUpOrLogin(registrationId, user.getAttribute("sub"),
                user.getAttribute("email"), user.getAttribute("picture"));

        // Refresh token 발급
        String refreshToken = authService.issueRefreshToken(member);
        response.addHeader(HttpHeaders.SET_COOKIE, refreshTokenCookie.create(refreshToken).toString());

        // 구글 로그인 동안 쓴 세션 정리함
        HttpSession session = request.getSession(false);

        if (session != null) {
            session.invalidate();
        }

        SecurityContextHolder.clearContext();

        // log.info("OAuth2 로그인 성공 : registractionId={}, attributes={}", registrationId,
        // user.getAttributes());
        // log.info("OAuth2 로그인 성공 : member={}", member.getMemberId());
        // log.info("확인용 access jwt token={}", jwtProvider.createAccessToken(member));

        response.sendRedirect(frontendUrl + "/auth/callback");
    }

}

```


```java
package com.comok.backend.domain.member.controller;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.comok.backend.domain.member.data.TokenPair;
import com.comok.backend.domain.member.exception.InvalidRefreshTokenException;
import com.comok.backend.domain.member.response.AccessTokenResponse;
import com.comok.backend.domain.member.service.AuthService;
import com.comok.backend.global.jwt.cookie.RefreshTokenCookie;

import lombok.RequiredArgsConstructor;

import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.CookieValue;
import org.springframework.web.bind.annotation.PostMapping;

@RestController
@RequestMapping("/api/v1")
@RequiredArgsConstructor
public class AuthController {
    private final AuthService authService;
    private final RefreshTokenCookie refreshTokenCookie;

    @PostMapping("/refresh")
    public ResponseEntity<AccessTokenResponse> refresh(
            @CookieValue(name = RefreshTokenCookie.NAME, required = false) String refreshToken) {
        if (refreshToken == null) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();// 인증 없음 -> 토큰 없음 및 무효토큰은 다시 로그인 필요
        }
        try {
            TokenPair tokens = authService.refresh(refreshToken);
            return ResponseEntity.ok()
                    .header(HttpHeaders.SET_COOKIE, refreshTokenCookie.create(tokens.refreshToken()).toString())
                    .body(new AccessTokenResponse(tokens.accessToken()));
        } catch (InvalidRefreshTokenException e) {
            // 못 쓰는 토큰이면 브라우저 쿠키도 지워서 다음에 또 보내지 않게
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
        return ResponseEntity.noContent().header(HttpHeaders.SET_COOKIE, refreshTokenCookie.clear().toString()).build();
    }

}

```

여기까지는 토큰을 발급하는과정을 썼음. 근데 이제 필요한거는 토큰이 올라왔을때, 이 유저가 몇번인지, 정상적인 유저인지 확인하는 과정이 필요함

Bearer 토큰 검증 -> 토큰을 로그인 정보로 변환 -> 인증 실패시 401 던짐 이런 시퀀스로 진행함

일단 Converter를 만듦
```java
package com.comok.backend.global.jwt.converter;

import org.springframework.security.authentication.AbstractAuthenticationToken;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.Jwt;

import java.util.List;

import org.springframework.core.convert.converter.Converter;

//converter 를 직접 만드는 이유
//기본 변환기는 principal 에 Jwt 객체를 통째로 넣음. 권한은 scope claim 에서 SCOPE_XXX로 만듦
//그러면 컨트롤러 마다 Long.valueOf(jwt.getSubject())를 반복해야 함. 우리가 넣은 role은 무시됨
//이렇게 하면 컨트롤러에서 @AuthenticationPrincipal Long memberId 로 바로 받기 가능
//hasRole 을 내가 수정할 수 있음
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
**`UsernamePasswordAuthenticationToken`을 쓰는 이유:** 이름은 "비밀번호 로그인용"처럼 보이지만, 실제로는 "principal, credentials, 권한"을 담는 범용 인증 객체예요. 인자 3개짜리 생성자는 "인증 완료" 상태로 만들어 줍니다.

```java
package com.comok.backend.global.security.config;

import java.util.List;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.HttpStatusEntryPoint;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import com.comok.backend.global.jwt.converter.MemberIdAuthenticationConverter;
import com.comok.backend.global.oauth2.OAuth2LoginSuccessHandler;

import lombok.RequiredArgsConstructor;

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
                .authorizeHttpRequests(auth -> auth.requestMatchers(
                        "/error",
                        "/swagger-ui.html",
                        "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/ping").permitAll()
                        .requestMatchers(HttpMethod.POST,
                                "/api/v1/auth/refresh",
                                "/api/v1/auth/logout")
                        .permitAll()
                        .anyRequest().authenticated())// 나머지는 모두 로그인 필요
                .oauth2Login(oauth2 -> oauth2.successHandler(oAuth2LoginSuccessHandler))
                .oauth2ResourceServer(resource -> resource
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(memberIdAuthenticationConverter)))
                .exceptionHandling(
                        ex -> ex.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)));

        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:5173"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        return source;
    }
}

```

그담에 response 만들어서 반환해봄

```java
package com.comok.backend.domain.member.response;

import com.comok.backend.domain.member.data.UserRole;
import com.comok.backend.domain.member.entity.Member;

public record MemberProfileResponse(
        Long memberId,
        String nickname,
        String avatarUrl,
        UserRole userRole,
        int activityScore,
        int creditBalance) {
    public static MemberProfileResponse from(Member member) {
        MemberProfileResponse response = new MemberProfileResponse(
                member.getMemberId(),
                member.getNickname(),
                member.getAvatarUrl(),
                member.getRole(),
                member.getActivityScore(),
                member.getCreditBalance());
        return response;
    }
}

```


```java
package com.comok.backend.domain.member.controller;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.comok.backend.domain.member.response.MemberProfileResponse;
import com.comok.backend.domain.member.service.MemberService;

import lombok.RequiredArgsConstructor;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;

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

```java
package com.comok.backend.domain.member.controller;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.comok.backend.domain.member.response.MemberProfileResponse;
import com.comok.backend.domain.member.service.MemberService;

import lombok.RequiredArgsConstructor;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;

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
