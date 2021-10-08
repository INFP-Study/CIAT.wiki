- [개요](#개요)
- [요약](#요약)
- [gradle설정](#gradle설정)
- [테스트코드](#테스트코드)
- [참고자료](#참고자료)

<br>

# 개요
* sringboot 테스트 설정

<br>

# 요약
1. build.gradle 설정
2. 테스트 스프링프로파일(application-test.yml)파일 생성
3. 테스트코드에 @SpringbootTest 애노테이션 설정과 테스트 스프링프로파일 로드 설정

<br>

# gradle설정
* 스프링 프로파일을 런타임 시 로드할 수 있도록 bootRun설정
```groovy
bootRun {
	String activeProfile = System.properties['spring.profiles.active']
	systemProperty "spring.profiles.active", activeProfile
}
```

* h2, springboot test라이브러리 추가
```groovy
runtimeOnly 'com.h2database:h2'
testImplementation 'org.springframework.boot:spring-boot-starter-test'
```

<br>

# 테스트코드
* @SpringbootTest 애노테이션과 스프링프로파일 설정
```java
@ActiveProfiles("test")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class AccountServiceTest {
    ...
}
```

* mockmvc 예제
```java
@ActiveProfiles("test")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class AccountServiceTest {
    @Autowired
    private MockMvc mockMvc;

	...
}
```

<br>

# 참고자료
* https://goddaehee.tistory.com/211