## 1. Overall Code Convention

- IntelliJ Java Google Style을 준수합니다.   
- Preferences - Editor - Code Style - Java - Scheme Import - Google Style IDE
Tab and Indents에서 Indent 및 Tab Size를 4로 변경합니다.
- New Line 자동 추가 및 Import 최적화 설정을 참고해주세요.
- POSIX 표준 준수를 위해 코드 파일 끝에 New Line을 추가합니다.
- 사용하지 않는 Import 구문은 삭제합니다.
- 클래스 선언 후 개행합니다.
- 기본으로 변수 선언 시 붙여쓰나 어노테이션이 붙는 변수가 밑에 온다면 한줄 띄고 선언합니다.
- 클래스 맨 마지막에 getter, setter, toString, equals 재정의 순으로 작성합니다.
- public 메서드에서 호출한 private 메서드는 등장하는 순서대로 public 메서드 아래에 써줍니다. 
- 클래스 닫기 전에는 개행 없습니다.
- final 을 필드에만 붙입니다. (parameter, 지역변수에 넣지 않습니다)
- 롬복 사용합니다. 
- 어노테이션 순서는 @Getter, @Setter(쓰려면 검사받음), @Slf4j, @RequiredArgsConstructer, @Service/@Repository/@Controller ...로 합니다. (애매하다 싶으면 검사받기)
- 라인 하나에 어노테이션 하나만 씁니다.
- 파라미터 개수는 우선 3개 이하로 합니다. (무리하게 줄이지는 말기)

## 2. Test Code Convention
- 테스트 메서드명은 한글로 합니다.
- 언더바 기준은 한글 띄어쓰기로 합니다.
- @DisplayName 은 사용하지 않습니다.
- given-when-then 주석을 사용합니다. (템플릿 만들깅)
- 인수테스트 다같이 짜고 들어갑니다. 자기 파트에서 도메인 단위테스트 최대한 꼼꼼하게 짭니다. (TDD면 좋음, 안되면 나중에 땜빵이라도)
- Slice 테스트는 상의해서 짭니다.
- static import 합니다.
- import.*은 안하도록 확인한다.
- 예외 메세지를 직접 텍스트로 검증하지 않고, 커스텀 예외를 만든 후에 예외 종류를 검사한다. 
- 커스텀 예외로도 e 그대로 보내서 스택트레이스 볼 수 있도록 한다. 
- 커스텀 예외는 단독으로 만들지 말고 상의해서 만든다. 

- 테스트 메서드 이름은 너무 구체적인 기술이나, 코드가 드러나지 않게 조금 추상적으로.
   - 회원가입할때_중복되는_아이디가_없으면_성공한다
   - 회원가입할때_중복되는_아이디가_있으면_예외를_던진다

- 테스트 종류 - 
Unit Test
@DataJpaTest 및 외부 API Mock Test 포함
Slice Test (Service)
Slice Test (Controller)
Integration Test (Service - Repository)
Acceptance Test

## 3. Web Layered Architecture

- Presentation - Application - Domain - Infrastructure의 웹 계층을 준수합니다.
   - Controller: Request DTO 
   - Service: Service DTO (이름은 변경)
   - Repository: Entity

- Repository는 인터페이스로 먼저 작성하고 코드를 쓴다. 
Repository 인터페이스를 구현한 클래스 -> 예. MemberJpaRepository (DAO는 안씀) 


## 4. Tech Stack

### 4.1. Language

Java 11 => 좀더 알아보기로~ 

11 하디 깃짱
17 레오

### 4.2. Framework

Spring Boot
Spring Data JPA

### 4.3. Documentation

Swagger

### 4.4. Logging

Logback

### 4.5. Test

JUnit5

### 4.6. Database

MySQL (Prod, Dev, Local)
H2 (Test)

### 4.7. Build

Jenkins

### 4.8. Deployment

AWS EC2
AWS S3
TLS
Docker
Kubernetes

### 4.9. ETC

OAuth2 & JWT (개발 시점에 추가적으로 리서치해서 정하기)
Sub-Module

### 4.10. 추후 도입 예정

QueryDSL
Multi-Module