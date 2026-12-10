# Spring Boot 예제 모음

책 한 권을 저장하고 다시 조회하는 API를 JPA, Querydsl로 각각 구현했습니다. Kafka 메시징, 로그인, 푸시 알림 등을 포함해 총 13개 예제가 있고, 각 폴더에서 독립적으로 빌드합니다. 개발을 마친 프로젝트로, 당시 소스와 설정을 보관합니다.

## 같은 책을 조회하는 두 예제

[![책 조회 요청을 JPA와 Querydsl 예제가 각각 처리하는 방식](./docs/images/readme-architecture.png)](./docs/images/readme-architecture.png)

<details>
<summary>Mermaid 원본 보기</summary>

```mermaid
flowchart TD
    client["책 조회 요청"] --> jpa["spring-jpa · GET /api/select"]
    jpa --> id["BookRepository.findById"]
    id --> book["MySQL · Book"]
    client --> query["spring-querydsl · GET /api/select/one 또는 /list"]
    query --> q["QBook · JPAQueryFactory"]
    q --> one["fetchOne · 책 한 권"]
    q --> many["fetch · 책 목록"]
    one --> book
    many --> book
```

</details>

## 책 한 권 저장하고 조회하기

[`spring-jpa`](./spring-jpa)는 Spring Boot 2.3.4.RELEASE, Java 8, Gradle Wrapper 6.7.1을 사용합니다. 로컬 MySQL(`localhost:3306`)에 `jpatest` 데이터베이스를 만들고, [데이터소스 설정](./spring-jpa/src/main/resources/application.yml)의 접속 계정을 맞춰 주세요. JPA가 테이블을 생성할 수 있는 계정이 필요합니다.

저장소 루트에서 PowerShell로 실행합니다.

```powershell
cd spring-jpa
.\gradlew.bat bootRun
```

서버가 뜨면 다른 PowerShell 창에서 책을 등록하고, 응답에 들어 있는 `idx`로 같은 책을 조회합니다.

```powershell
$api = 'http://localhost:8085/api'
$book = Invoke-RestMethod "$api/insert" -Method Post -ContentType 'application/json' -Body '{"bookName":"Spring Data JPA"}'
Invoke-RestMethod "$api/select?idx=$($book.resultData.idx)" | Select-Object -ExpandProperty resultData
```

조회 결과의 `bookName`은 `Spring Data JPA`입니다. [컨트롤러](./spring-jpa/src/main/java/com/kdk/web/MainRestController.java)에서 요청 형식을, [BookService](./spring-jpa/src/main/java/com/kdk/service/BookService.java)에서 `save`와 `findById` 호출을 볼 수 있습니다. 같은 도메인의 [Querydsl 구현](./spring-querydsl/src/main/java/com/kdk/service/BookService.java)은 `GET /api/select/one?idx=…`에 `fetchOne()`을, `GET /api/select/list`에 `fetch()`를 사용합니다. 두 예제의 기본 포트가 모두 `8085`이므로 번갈아 실행하세요.

## 다른 예제 찾아보기

| 관심 주제 | 코드 |
| --- | --- |
| 데이터 접근과 검색 | [JPA](./spring-jpa) · [Querydsl](./spring-querydsl) · [MyBatis](./spring-mybatis) · [Redis](./spring-redis) · [Elasticsearch](./spring-elasticsearch) |
| 로그인과 인증 | [Google OAuth 로그인](./spring-security-google) · [JWT 인증](./spring-security-jwt) |
| Kafka 메시징 | [`POST /kafka/send`를 받는 컨트롤러](./spring-kafka/src/main/java/com/dev/controller/KafkaRestController.java) · [프로듀서와 컨슈머](./spring-kafka/src/main/java/com/dev/service) |
| Firebase 푸시 알림 | [발송 서버](./spring-fcm-server) · [Android 클라이언트](./spring-fcm-client) · [웹 예제](./spring-fcm-web-example) |
| 모니터링과 수집 | [Spring Boot Admin](./spring-boot-admin) · [웹 크롤링](./spring-crawling) |
