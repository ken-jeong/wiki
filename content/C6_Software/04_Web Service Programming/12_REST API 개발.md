---
aliases: []
type:
  - Lecture
tags:
  - 3-2/웹서비스프로그래밍
draft: false
date: 2026-10-30
prev:
  - "[[11_리스너와 필터]]"
next:
  - "[[13_스프링 프레임워크]]"
---
## 요약
### 1. REST
**REST 구성 요소**
- **자원**: URI
- **행위**: HTTP 메서드 (GET 조회, POST 생성, PUT/PATCH 수정, DELETE 삭제 등)
- **표현**: JSON 등

### 2. JAX-RS
**JAX-RS** (RESTful 웹 서비스를 위한 Java API)
- 애너테이션 기반의 선언적 프로그래밍을 제공한다.
- **구현체**: Jersey (`import jakarta.ws.rs.*`)

| 서블릿                    | JAX-RS 애너테이션                | -                                                |
| ---------------------- | --------------------------- | ------------------------------------------------ |
| -                      | `@ApplicationPath("/path")` | API 기본 경로                                        |
| `@WebServlet("/path")` | `@Path("/path")`            | 리소스 클래스나 메서드가 매핑될 상대 경로(URI)를 지정                 |
| -                      | `@PathParam("path")`        | URI 경로의 가변 변수를 메서드 파라미터로 바인딩<br>(예: /users/{id}) |
| `getParameter("msg")`  | `@QueryParam("msg")`        | ? 뒤의 값URI 쿼리스트링 파라미터를 바인딩<br>(예: /users?page=1)  |
| -                      | `@Consumes(MediaType)`      | 요청 데이터 포맷 지정                                     |
| -                      | `@Produces(MediaType)`      | 응답 데이터 포맷 지정                                     |

## 1. REST API 개요
### 1.1. REST / RESTful의 개념
**기존 웹 방식과의 차이**
- 기존 웹(JSP/서블릿 등)은 URL 요청 시 화면(HTML)을 응답하지만,
- **REST API**는 화면 없이 **데이터(JSON, XML 등)만 전달**한다.

**기원**
- 2000년 로이 필딩(Roy Fielding)의 박사 학위 논문에서 네트워크상 클라이언트와 서버 간의 통신 구현 아이디어로 처음 제안되었다.

**핵심 원리**
1. **자원**(Resource) - URI
	- 다루고자 하는 대상
		- 서버에 존재하는 파일, 프로그램 호출, 데이터 단위
	- 예: /users, /posts/1
2. **행위**(Verb) - HTTP 메서드
	- 자원에 대한 행동
		- 자원에 대해 수행하고자 하는 동작이나 요청 방식
	- 예: GET 조회, POST 생성, PUT/PATCH 수정, DELETE 삭제 등
3. **표현**(Representation) - JSON 등
	- 주고받는 데이터의 형태
		- 클라이언트 요청에 대해 서버가 응답으로 보내주는 자원의 상태 형식
		- ==하나의 자원(Resource)을 여러 형태의 표현(Representation)으로 전달할 수 있다==는 개념이다.
	- 예: JSON, XML, Text, RSS 등 (동일한 6번 뉴스 기사를 JSON / XML로 표현)

```json
{
  "aid": 6,
  "title": "손흥민 또 멀티골"
}
```

```xml
<news>
  <aid>6</aid>
  <title>손흥민 또 멀티골</title>
</news>
```

### 1.2. REST API의 등장 배경
> 참고: [REST API 제대로 알고 사용하기](https://meetup.nhncloud.com/posts/92)

**REST 5대 제약조건**
1. **클라이언트-서버 구조**(Client-Server): UI 영역과 데이터 저장·처리 영역 분리
2. **무상태성**(Stateless): 서버는 클라이언트 상태를 기억하지 않고 각 요청이 필요한 모든 정보를 포함
3. **캐시 가능**(Cacheable): HTTP 캐싱으로 서버 부하 절감 및 응답 속도 향상
4. **계층화 시스템**(Layered System): 프록시·게이트웨이 등 중간 계층 유무와 무관하게 동작
5. **통일된 인터페이스**(Uniform Interface): URI로 자원 식별, 표준화된 방식으로 조작

1. **기존 클라이언트-서버 프로그램 구조의 한계**
	- 동시 다중 접속의 안정성, 보안, 백업, 장애 대응, 이중화 등을 자체 해결해야 하므로 높은 개발·운영 역량이 필요하다.
	- 요청·응답·메시지 규격 등 전용 프로토콜을 직접 정의해야 한다.
	- 전용 프로토콜 사용으로 인해 서비스 간 호환성이 떨어진다.

2. **웹(HTTP)의 활용과 한계**
	- 웹은 오랜 기간 검증된 서버 소프트웨어를 통해 안정성·보안·백업 솔루션을 갖추고 있으며, HTTP 표준으로 호환성이 높고 기존 서버 기술(Java, 서블릿 등)을 그대로 활용할 수 있다.
	- 그러나 웹은 기본적으로 **화면 중심의 HTML**을 응답하는 구조여서 단순 데이터 송수신 목적의 서비스에는 적합하지 않다.

3. **JSON의 부상과 RESTful의 재조명**
	- 경량이며 확장성이 뛰어난 **JSON**(JavaScript Object Notation)이 주목받았다.
		- 자체적으로 JavaScript 객체 구조를 가져 웹 브라우저에서 즉시 이해하고 처리 가능
	- JSON과 함께 RESTful 개념이 본격 적용되면서, 웹 브라우저·스마트폰 앱 등 다양한 클라이언트에 데이터를 공급하는 **프런트엔드 중심 개발**로 발전했다.

### 1.3. REST API 설계 원칙
1. **동사 대신 명사 사용**
	- URI에는 행위(동사)가 아닌 리소스(명사)를 표현한다.
	- 예: `/getProductList` → `/products`, `/getAllStudent` → `/students`

2. **상태 변경 시 `GET` 메서드와 쿼리 파라미터 사용 금지**
	- 수정(`PUT`, `PATCH`), 삭제(`DELETE`) 등 데이터 상태를 변경하는 작업은 쿼리 파라미터가 아니라 적절한 HTTP 메서드와 경로로 처리한다.
	- 예: `GET /api/products?action=delete&id=1021` → `DELETE /api/products/1021`

3. **복수 명사 사용**
	- 집합형 데이터를 다루는 리소스는 단수형보다 복수형 사용을 권장한다.
	- 예: `GET /product` → `GET /products`

4. **관계 표현에 하위 리소스 사용 및 표기 규칙**
	- 리소스 간 계층·소속 관계는 하위 경로(`/`)로 표현한다(예: `GET /depts/CE/students/홍길동`).
	- URI 마지막에는 슬래시(`/`)를 붙이지 않고(`/users/` → `/users`), 단어 구분에는 언더바(`_`) 대신 하이픈(`-`)을 권장한다(`/user-profiles`).

5. **구체적인 에러 정보 제공**
	- 오류 발생 시 단순 `500` 서버 에러만 반환하지 않고 상황에 맞는 다양한 [[02-2_웹, HTTP#4.4. 강의에 등장하는 상태 코드|HTTP 상태 코드]]를 활용한다.
	- 응답 본문에 사용자 메시지(`userMessage`), 내부 메시지(`internalMessage`), 에러 코드(`code`), 상세 안내 링크(`more info`) 등 구조화된 에러 정보를 함께 제공한다.

```json
{
  "errors": [
    {
      "userMessage": "요청 데이터를 찾을 수 없습니다!!",
      "internalMessage": "데이터베이스 검색 오류",
      "code": 211,
      "more info": "http://xxx.xxx.com/api/v1/errors/12345"
    }
  ]
}
```

## 2. JAX-RS
### 2.1. 개념 및 등장 배경
**JAX-RS (Java API for RESTful Web Services)**
- REST 원칙에 기반한 개발 메커니즘을 제공하는 **Java 표준 API**로,
- 서비스 측 REST 애플리케이션 개발을 단순화하는 인터페이스와 Java 애너테이션(`jakarta.ws.rs.*`)의 집합체이다.

**등장 배경**
- REST 서비스는 다양한 HTTP 메서드와 URI 요청을 처리해야 한다.
- 서블릿만으로도 구현은 가능하지만, 여러 URI 요청을 구조적이고 손쉽게 처리하기 위해 Java 표준 규격인 JAX-RS가 만들어졌다.

### 2.2. HTTP 메서드와 CRUD 매핑
| HTTP 메서드 | 의미 | SQL 대응 | 예시 (뉴스 서비스) |
| :--- | :--- | :--- | :--- |
| `GET` | 조회 | `SELECT` | 뉴스 목록/상세 보기 |
| `POST` | 생성 | `INSERT` | 뉴스 등록 |
| `PUT` / `PATCH` | 수정 (전체 / 일부) | `UPDATE` | 뉴스 수정 |
| `DELETE` | 삭제 | `DELETE` | 뉴스 삭제 |

### 2.3. 서블릿 vs. JAX-RS 비교
| 기능              | 서블릿(Servlet)                     | JAX-RS                          |
| :-------------- | :-------------------------------- | :------------------------------ |
| **주소 지정**       | `@WebServlet("/news")`            | `@Path("/news")`                |
| **HTTP 메서드 구분** | `doGet()`, `doPost()` 재정의         | 메서드 위에 `@GET`, `@POST` 등 선언     |
| **파라미터 받기**     | `request.getParameter("msg")`     | `@QueryParam("msg") String msg` |
| **응답 보내기**      | `response.getWriter().print(...)` | 단순 `return`                     |
| **JSON 변환**     | 문자열을 직접 생성해야 한다                    | 객체나 `List`를 `return`하면 자동 변환    |

### 2.4. JAX-RS의 기본 구조와 사용 과정
1. **API 서비스 등록 (설정 클래스)**
	- 컨테이너에 API 서비스 정보를 전달하는 단계
	- 표준 추상 클래스 `jakarta.ws.rs.core.Application`을 상속하고 `@ApplicationPath`로 기본 시작 URL(예: `/api`)을 지정
	- `getProperties()`를 오버라이딩하여 REST API 구현 클래스가 위치한 패키지를 등록 (등록된 패키지 내 클래스만 REST API로 동작)

```java
@ApplicationPath("/api") // 모든 REST API 요청의 기본 시작 URL 지정
public class RestConfig extends Application {
    public Map<String, Object> getProperties() {
        Map<String, Object> properties = new HashMap<String, Object>();
        properties.put("jersey.config.server.provider.packages", "ch12"); // REST API 클래스 패키지 등록
        return properties;
    }
}
```

2. **API 클래스 구현**
	- 서블릿과 달리 **별도의 클래스 상속 없이 일반 Java 클래스**로 작성
	- 특정 HTTP 메서드 + 특정 URI 요청에 동작할 메서드를 정의하고, 요청 파라미터를 처리해 원하는 형식으로 결과를 반환

```java
@Path("/test") // 전체 요청 경로: /jspbook/api/test
public class RestApiExample {
    @GET
    @Produces(MediaType.TEXT_PLAIN) // 응답 미디어 타입: 텍스트
    public String sayHello() {
        return "Hello API Service";
    }

    @POST
    public String sayHello(@QueryParam("msg") String msg) { // 쿼리 스트링(?msg=...) 바인딩
        return msg + " API Service";
    }
}
```

3. **REST API 클래스 구현의 4가지 핵심 구성 요소**
	- **메서드**: 처리할 HTTP 메서드 지정 (`@GET`, `@POST`, `@PUT`, `@PATCH`, `@DELETE`)
	- **요청 경로**: 동작할 URI 지정 (`@Path`)
	- **콘텐트 타입**(MIME): 응답 데이터 형식(`@Produces`) 및 요청 수신 데이터 형식(`@Consumes`) 지정 (Text, HTML, JSON, XML 등)
	- **파라미터**: 쿼리 스트링 파라미터(`@QueryParam`) 및 URI 경로 파라미터(`@PathParam`)를 메서드 인자로 전달

```java
@Path("/news")
public class NewsApiService {
    NewsDAO dao = new NewsDAO();

    // 뉴스 등록: POST /api/news (요청 Body의 JSON을 NewsDO로 수신)
    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    public String addNews(NewsDO news) {
        dao.addNews(news); // 예외 처리(try-catch) 생략
        return "News API: 뉴스 등록됨!!";
    }

    // 뉴스 삭제: DELETE /api/news/{aid}
    @DELETE
    @Path("{aid}")
    public String delNews(@PathParam("aid") int aid) {
        dao.delNews(aid);
        return "News API: 뉴스 삭제됨!! - " + aid;
    }

    // 뉴스 목록 조회: GET /api/news (List 반환 시 JSON 배열로 자동 변환)
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public List<NewsDO> getNewsList() {
        return dao.getAll();
    }

    // 뉴스 상세 조회: GET /api/news/{aid}
    @GET
    @Path("{aid}")
    @Produces(MediaType.APPLICATION_JSON)
    public NewsDO getNews(@PathParam("aid") int aid) {
        return dao.getNews(aid);
    }
}
```

## 3. REST 클라이언트 및 테스트 도구
### 3.1. REST 클라이언트의 개념과 특징
**정의**
- REST API를 호출하여 사용하는 프로그램

**범용성**
- REST API가 HTTP를 기반으로 하므로 HTTP를 지원하는 모든 프로그램(웹 브라우저, 모바일 앱 등)이 클라이언트가 될 수 있다.

**언어 중립성**
- Java, JavaScript, Python, C/C++ 등 특정 언어에 종속되지 않고 구현 가능

**핵심 역할**
1. HTTP 프로토콜에 따라 서버와 통신
2. 수신한 JSON 메시지를 프로그램에서 사용할 수 있는 객체로 변환

### 3.2. Java에서의 REST 클라이언트 구현 방식
**기본 라이브러리 (`URLConnection` / `HttpURLConnection`)**
- 별도 의존성 없이 사용 가능하지만 코드가 길어지고 처리 과정이 복잡하다.

```java
URL url = new URL(strUrl);
HttpURLConnection con = (HttpURLConnection) url.openConnection();
con.setConnectTimeout(5000);
con.setReadTimeout(5000);
con.addRequestProperty("Accept", "text/html");
con.setRequestMethod("GET");

StringBuilder sb = new StringBuilder();
BufferedReader br = new BufferedReader(new InputStreamReader(con.getInputStream(), "utf-8"));
String line;
while ((line = br.readLine()) != null) {
    sb.append(line).append("\n");
}
br.close();
```

**외부 라이브러리 (Apache `HttpClient` 등)**
- 요청 생성·헤더 설정·실행·응답 처리를 비교적 간결하게 작성 가능

```java
HttpClient client = HttpClientBuilder.create().build(); // HttpClient 객체 생성
HttpGet getRequest = new HttpGet(requestURL);           // GET 요청 객체 생성
getRequest.addHeader("Accept", "text/html");            // 헤더 정보 설정
HttpResponse response = client.execute(getRequest);     // 요청 실행 및 응답 객체 생성
String body = handler.handleResponse(response);         // 응답 메시지 처리
```

### 3.3. REST API 테스트 도구
`GET` 요청은 웹 브라우저에서도 바로 테스트할 수 있으나,
`POST`·`PUT`·`DELETE` 등 다양한 메서드와 본문(Body) 규격을 검증하려면 전용 도구가 필요하다.

- **CLI 환경**: `curl`
- **GUI 환경**: `Postman` (그 외 IDE 플러그인, 크롬 확장 프로그램, 웹 기반 도구 등)
