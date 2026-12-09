
scale up : 단일 서버의 성능을 향상시키는 것임
sacle out: 서버를 추가(물리적으로) 하여 성능을 향상시킴

서버 부하가 심해졌을때 단순히 scale up 으로는 한계가 있음

근데 sacle out 해서 서버가 증설됐는데, 3개가 있다 치면

그래서 load balancer 가 나옴

클라는 loadbalancer로 요청 보내고 걔가 알아서 라우팅 해줌

안전성에 대한 문제

네트워크는 안전하지 않기 때문에 언제든 순단 가능성이 있음
서버와 데이터는 시스템 오류 또는 자연 재해 등으로 언제든 중단 및 유실될 수 있음
또, 지리적으로 서버와 멀리 떨어져 있다면 응답 시간에 큰 지연이 생길 수 있음

이러한 문제를 방지하기 위해 서버를 지리적으로 여러 장소에 구성할 수도 있음
서버가 설치된 데이터센터를 다중화 하는 것임
분산된 각 서버에 대한 Client의 라우팅을 위해 DNS를 활용할 수도 있고 
더욱 정밀하고 복잡한 라우팅이 필요한 경우 GSLB 등 다양한 방법 활용 가능

Monolithic Architecture
애플리케이션의 모든 기능이 하나로 통합되어 있음
초기에 쉽고 빠르게 개발 가능

서비스가 활성화 되면서 게시글에 부하가 옴 처음에는 scale up 하면 됨
수평 확장( 서버 분산 )
한대에서 처리되던게 3대가 되면서 안정적이게 됨
게시글과 관계없는 다른 기능들도 리소스 점유하고 있는게 문제임

인기글만 바꿔도 모든 서비스를 재배포 해야함
모든 기능이 단일 애플리케이션에서 배포되므로, 시스템의 모든 기능으로 장애가 전파될 수 있음

소규모 시스템에서 개발 및 배포가 간단하기 때문에 많이 선택함
하지만, 변경사항이 시스템 전체에 영향을 미침
대규모 시스템에서는 복잡도가 커지고 개발이 어려워짐

-> MSA 로 전환함

MSA는 각각 마이크로 서비스로 분리됨
각각 MSA는 독립적으로 배포 가능
서비스간 통신 비용, 트랜잭션 관리, 서비스 분리기준, 모니터링, 개발 비용, 테스트, 설계 등 고려해야할 부분이 엄청 많음

---

멀티모듈마다 설정을 다 따로 해줘야 함 build.gradle 에서

allproject 에서 공통으로 쓰는 의존성들 다 때려박으면 됨

![](assets/images/posts/kuke%20spring%20강의-1/file-20261209110836779.png)

root dir 에 있는 build.gradle
```
plugins {
	id 'java'
	id 'org.springframework.boot' version '3.3.2'
	id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.comok'
version = '1'

allprojects {
		repositories {
		mavenCentral()
	}

	apply plugin: 'java'
	apply plugin: 'org.springframework.boot'
	apply plugin: 'io.spring.dependency-management'

	java{
		toolchain {
			languageVersion = JavaLanguageVersion.of(21)
		}
	}

	dependencies {
	
		compileOnly 'org.projectlombok:lombok'
		annotationProcessor 'org.projectlombok:lombok'

		testImplementation 'org.springframework.boot:spring-boot-starter-test'
		testCompileOnly 'org.projectlombok:lombok'

		testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
		testAnnotationProcessor 'org.projectlombok:lombok'
	}

	tasks.named('test') {
		useJUnitPlatform()
	}	
}

```

article 안에 있는 build.gradle
```
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-web'
}

```

settings.gradle
```
plugins {
    id 'org.gradle.toolchains.foojay-resolver-convention' version '1.0.0'
}

rootProject.name = 'large_scale_system_lecture'

include 'common'
include 'service'
include 'service:article'
include 'service:comment'
include 'service:view'
include 'service:like'
include 'service:hot-article'
include 'service:article-read'

```