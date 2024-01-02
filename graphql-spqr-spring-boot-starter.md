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
@Service
class GraphqlSpqrService(
    val boardRepository: BoardRepository,
    val boardRepository2: BoardRepository2,
    val commentRepository: CommentRepository,
) {
    @GraphQLQuery(description = "get board by id")
    fun board(boardId: Long): Board {
        return boardRepository.findById(boardId).orElseThrow()
    }

    @GraphQLQuery(description = "get board2 with dummy input")
    fun board2s(board2: Board2): List<Board2> {
        return boardRepository2.findAll()
    }

    @GraphQLQuery(description = "comments context by board")
    fun comments(@GraphQLContext board: Board): List<Comment> {
        return commentRepository.findByBoard(board)
    }

    @GraphQLMutation(description = "save board")
    fun board(board: Board): Long {
        return boardRepository.save(board).id!!
    }
}
```

```kotlin
@GraphQLType(description = "Board2")
@Entity(name = "`board2`")
class Board2 : PrimaryKeyEntity() {
    @GraphQLQuery(description = "title")
    var title: String = ""

    @GraphQLQuery(description = "content")
    var content: String = ""


    @Embedded
    var audit: Audit = Audit()

    fun isNew(): Boolean = id == null
}
```

GraphQLType, GraphQLQuery annotation 으로 스키마 주석 추가
input 으로 생성된 schema 에 주석 GraphQLType 외 주석 추가 되지 않음.

자동생성된 스키마
```graphql

// ...

#
type Board {
  audit: Audit

  # comments context by board
  comments: [Comment]
  content: String
  id: Long
  new: Boolean!
  title: String
}

# Board2
type Board2 {
  audit: Audit

  # content
  content: String
  id: Long
  new: Boolean!

  # title
  title: String
}

# Board2
input Board2Input {
  audit: AuditInput
  content: String
  id: Long
  title: String
}

// ...

# Built-in scalar representing a local date-time
scalar LocalDateTime

# A 64-bit signed integer
scalar Long

# Mutation root
type Mutation {
  # save board
  board(board: Board2Input): Long!
}

# Query root
type Query {
  # get board by id
  board(boardId: Long!): Board

  # get board2 with dummy input
  board2s(board2: Board2Input): [Board2]
}
```

---

@GraphQLApi
- `All beans in Spring's application context annotated with @GraphqlApi are considered to be operation sources`
- @Controller/@Component/@Service/@Repository or @Bean 에 모두 적용 할 수 있다고 되어있으나 generic type 에 대해서는 schemaGenerator 로 적용 필요
  - https://github.com/leangen/graphql-spqr/wiki/Errors#generic-top-level-singletons

---

동일 query, mutation 을 사용하는 경우 정상동작..
먼저 등록된 endpoint 로 사용되는걸로 보임 (Controller, Service 각각에 같은 메소드명으로 적용한 경우 Service 로직이 동작)

---

문서에는 playground 주소가 /ide 라고 되어있지만 실제로는 /gui 입니다.

데모: http://localhost:8080/gui

---

post man 에서 graphql endpoint 를 입력하면 query/mutation 을 클릭해 작성 할 수 있습니다.

<img src="https://github.com/ignite-jihyun/framework-research-solarb/assets/122667381/bd9a19c9-9583-4437-8e25-dd7817f00a4a" width="500px"/>

<img src="https://github.com/ignite-jihyun/framework-research-solarb/assets/122667381/d680b8d2-44b6-4330-9b01-507111fe6a0a" width="500px"/>

---

# data loader

![image](https://github.com/ignite-jihyun/framework-research-solarb/assets/122667381/b3e1fb3a-387a-4e96-a6ed-d77fce71705b)

board:comment = 1:N

<img src="https://github.com/ignite-jihyun/framework-research-solarb/assets/122667381/9e035520-ec99-4df7-bd82-79323d7845a5" width="500px"/>
<img src="https://github.com/ignite-jihyun/framework-research-solarb/assets/122667381/c2fc037f-c036-43f9-b9e3-68eb478d8b90" width="500px"/>

```graphql
type Board {
  audit: Audit

  # comments context by board
  comments: [Comment]
  commentsByDataLoader: [Comment]
  commentsByDataLoaderByBoardId: [Comment]
  content: String
  id: Long
  lastThreeComments: [Comment]
  lastThreeCommentsByBoardId: [Comment]
  new: Boolean!
  title: String
}
```

comments: @OneToMany 조회 또는 @GraphQLContext 사용한 조회 동일 결과
- select board 1, select comment 3
commentsByDataLoader: dataloader 사용
- select board 1, select comment 1
commentsByDataLoaderByBoardId: @GraphQLContext 로 연결된 @GraphQLQuery 에서 id 만 추출 해서 전달
- select board 1, select comment 1
lastThreeComments: dataloader 사용 마지막 3개 comment 조회
- select board 1, select comment 1
lastThreeCommentsByBoardId: id 만 추출 해서 전달 마지막 3개 comment 조회
- select board 1, select comment 1

여러건의 board 가 조회 되었고 comment 를 추가로 조회 한 경우 @GraphQLContext 로 연결된 @GraphQLQuery 에서 건건이 조회 하지 않고
env.dataFetchingEnvironment.getDataLoader 통해서 검색조건을 취합 일괄 조회 후 맵핑

data loader 로 전달된 board 객체와 comment 일괄 조회에서 출력된 board 객체(lazy loading/id 만 있는 상태) 동등성 비교에 실패 맵핑 되지 않는 문제가 있었습니다.
- hashCode, equals 추가 필요
  - https://vmaks.github.io/2019/11/27/how-to-implement-equals-hashcode-for-kotlin-entity/
 
조회 구현 부는 ResearchDataLoaderRegistryFactory 에 작성


```kotlin
class GraphqlSpqrController(
// ...
    @GraphQLQuery
    fun commentsByDataLoader(@GraphQLContext board: Board, @GraphQLEnvironment env: ResolutionEnvironment): CompletableFuture<List<Comment>> {
        return env.dataFetchingEnvironment.getDataLoader<Board, List<Comment>>("commentsByDataLoader").load(board)
    }

    @GraphQLQuery
    fun lastThreeComments(@GraphQLContext board: Board, @GraphQLEnvironment env: ResolutionEnvironment): CompletableFuture<List<Comment>> {
        return env.dataFetchingEnvironment.getDataLoader<Board, List<Comment>>("lastThreeComments").load(board)
    }

    @GraphQLQuery
    fun commentsByDataLoaderByBoardId(@GraphQLContext board: Board, @GraphQLEnvironment env: ResolutionEnvironment): CompletableFuture<List<Comment>> {
        return env.dataFetchingEnvironment.getDataLoader<Long, List<Comment>>("commentsByDataLoaderByBoardId").load(board.id)
    }

    @GraphQLQuery
    fun lastThreeCommentsByBoardId(@GraphQLContext board: Board, @GraphQLEnvironment env: ResolutionEnvironment): CompletableFuture<List<Comment>> {
        return env.dataFetchingEnvironment.getDataLoader<Long, List<Comment>>("lastThreeCommentsByBoardId").load(board.id)
    }
```

```kotlin
@Component
class ResearchDataLoaderRegistryFactory(
    val commentRepository: CommentRepository,
) : DataLoaderRegistryFactory {
    override fun createDataLoaderRegistry(): DataLoaderRegistry {
        return DataLoaderRegistry()
            .register("commentsByDataLoader", DataLoaderFactory.newMappedDataLoader(commentsByDataLoader, DataLoaderOptions.newOptions()))
            .register("lastThreeComments", DataLoaderFactory.newMappedDataLoader(lastThreeComments, DataLoaderOptions.newOptions()))
            .register("commentsByDataLoaderByBoardId", DataLoaderFactory.newMappedDataLoader(commentsByDataLoaderByBoardId, DataLoaderOptions.newOptions()))
            .register("lastThreeCommentsByBoardId", DataLoaderFactory.newMappedDataLoader(lastThreeCommentsByBoardId, DataLoaderOptions.newOptions()))
    }

    val commentsByDataLoader: MappedBatchLoader<Board, List<Comment>> =
        MappedBatchLoader { boards ->
            CompletableFuture.supplyAsync {
                val commentsByBoardId = commentRepository.findByBoardIn(boards.toList()).groupBy { it.board.id }
                boards.associateWith { board -> commentsByBoardId[board.id] ?: emptyList() }
            }
        }

    val lastThreeComments: MappedBatchLoader<Board, List<Comment>> =
        MappedBatchLoader { boards ->
            CompletableFuture.supplyAsync {
                val commentsByBoardId: Map<Long, List<Comment>> = commentRepository.findLastThreeByPostIdIn(boards.mapNotNull { it.id }).groupBy { it.board.id!! }
                boards.associateWith { board -> commentsByBoardId[board.id] ?: emptyList() }
            }
        }

    val commentsByDataLoaderByBoardId: MappedBatchLoader<Long, List<Comment>> =
        MappedBatchLoader { boardIds ->
            CompletableFuture.supplyAsync {
                commentRepository.findByBoardIds(boardIds.toList()).groupBy { it.board.id }
            }
        }

    val lastThreeCommentsByBoardId: MappedBatchLoader<Long, List<Comment>> =
        MappedBatchLoader { boardIds ->
            CompletableFuture.supplyAsync {
                commentRepository.findLastThreeByPostIdIn(boardIds.toList()).groupBy { it.board.id }
            }
        }
}
```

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
