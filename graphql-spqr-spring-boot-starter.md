# graphql

```
GraphQL is a query language for your API, and a server-side runtime for executing queries using a type system you define for your data.
GraphQL isn't tied to any specific database or storage engine and is instead backed by your existing code and data.
```

다양한 언어로 된 서버 구현부

https://www.youtube.com/watch?v=EkWI6Ru8lFQ&ab_channel=%EC%96%84%ED%8C%8D%ED%95%9C%EC%BD%94%EB%94%A9%EC%82%AC%EC%A0%84
- [코딩만화] GraphQL이 뭔가요?
  - graphQL 을 주문형 피자가게 rest api 를 자판기에 비유해 설명
  - 구현부와 요청(query/mutation)에 대한 코드 설명

https://graphql.org/learn/best-practices/
- GraphQL Best Practices

```
The GraphQL specification is intentionally silent on a handful of important issues facing APIs such as dealing with the network, authorization, and pagination. This doesn't mean that there aren't solutions for these issues when using GraphQL, just that they're outside the description about what GraphQL is and instead just common practice.
```
- network, authorization, and pagination 에 대해 의도적으로 명확한 스펙을 제시하지 않음
- graphQL 사용 범위를 벗어나는 부분이기 때문

youtube 영상에서도 제시하듯 graphQL 을 적용하더라도 rest API 를 완전히 배제할 필요는 없음
필요한 부분에 대해서는 병행 사용
ex)
- get request caching 을 사용하는 경우
- 파일 다운로드 같은 기능을 구현 하는 경우

# graphql-spqr-spring-boot-starter

graphql-java
- graphql-spqr
  - graphql-spqr-spring-boot-starter

graphql-java: [GraphQL](https://github.com/graphql/graphql-spec) Java implementation.
GraphQL SPQR: GraphQL Schema Publisher & Query Resolver
graphql-spqr-spring-boot-starter: SPQR-powered [Spring Boot starter](https://github.com/leangen/graphql-spqr-spring-boot-starter).
- aims to make it dead simple to add a GraphQL API to any Spring Boot project.

```
We're working on a SPQR-powered [Spring Boot starter](https://github.com/leangen/graphql-spqr-spring-boot-starter). The project is still very young, but already functional.
```
이라고 멘션이 있긴하나 Apr 8, 2018 시작 프로젝트

https://github.com/leangen/graphql-spqr-spring-boot-starter/releases
- [1.0.0] - 2023-06-27

## dependency

```kts
implementation("org.springframework.boot:spring-boot-starter-web:3.1.6")
implementation("io.leangen.graphql:graphql-spqr-spring-boot-starter:1.0.0")
```
graphql-spqr-spring-boot-starter 만 추가하면 graphql-java, graphql-spqr 의존성이 적용되어 있는 상태
spring-boot-starter-web:3.2.1 에서 동작 하지 않으나 동일 날짜 release 된 3.1.7 에서는 정상 동작 합니다.(Dec 21, 2023)
- 동일 문제로 issue 등록 된 상태

## code

```kotlin
@GraphQLApi
@Controller
class GraphqlSpqrService(
    val boardRepository: BoardRepository,
    val commentRepository: CommentRepository,
) {
    @GraphQLQuery
    fun board(boardId: Long): Board {
        return boardRepository.findById(boardId).orElseThrow()
    }

    @GraphQLQuery
    fun comments(@GraphQLContext board: Board): List<Comment> {
        return commentRepository.findByBoard(board)
    }

    @GraphQLMutation
    fun board(board: Board): Long {
        return boardRepository.save(board).id!!
    }
}
```

@GraphQLApi
- `All beans in Spring's application context annotated with @GraphqlApi are considered to be operation sources`
- @Controller/@Component/@Service/@Repository or @Bean 에 모두 적용 할 수 있다고 되어있으나 generic type 에 대해서는 schemaGenerator 로 적용 필요
  - https://github.com/leangen/graphql-spqr/wiki/Errors#generic-top-level-singletons


# data loader

# relay

# 테스트코드

---

star
- graphql-java: 6k
- dgs-framework: 2.9k
- graphql-spqr: 1.1k
- graphql-spqr-spring-boot-starter: 268
- spring-graphql: 1.5k
- graphql-kotlin: 1.7k

link
- https://github.com/graphql-java/graphql-java
- https://github.com/spring-projects/spring-graphql
- https://github.com/Netflix/dgs-framework
- https://github.com/leangen/graphql-spqr
- https://github.com/leangen/graphql-spqr-spring-boot-starter
- https://github.com/ExpediaGroup/graphql-kotlin
