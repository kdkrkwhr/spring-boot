# Spring Boot 예제 모음

책 데이터를 JPA와 Querydsl로 다루는 방법부터 Kafka 메시지를 보내고 받는 흐름까지, Spring Boot에서 기술을 하나씩 적용해 본 예제 모음입니다. 각 폴더는 독립된 Gradle 프로젝트입니다.

| 주제 | 예제 |
| --- | --- |
| 저장과 검색 | [JPA](./spring-jpa), [Querydsl](./spring-querydsl), [MyBatis](./spring-mybatis), [Redis](./spring-redis), [Elasticsearch](./spring-elasticsearch) |
| 로그인과 인증 | [Google OAuth 로그인](./spring-security-google), [JWT 인증](./spring-security-jwt) |
| 메시징과 푸시 알림 | [Kafka 프로듀서·컨슈머·스트림](./spring-kafka), Firebase Cloud Messaging [서버](./spring-fcm-server) · [Android 클라이언트](./spring-fcm-client) · [웹 예제](./spring-fcm-web-example) |
| 운영과 수집 | [Spring Boot Admin](./spring-boot-admin), [웹 크롤링](./spring-crawling) |

개발을 종료했습니다. 당시 구현과 라이브러리 버전은 각 예제의 소스와 `build.gradle`에서 확인할 수 있습니다.
