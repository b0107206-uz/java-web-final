# code-with-quarkus

This project uses Quarkus, the Supersonic Subatomic Java Framework.

If you want to learn more about Quarkus, please visit its website: <https://quarkus.io/>.

## Running the application in dev mode

You can run your application in dev mode that enables live coding using:

```shell script
./mvnw quarkus:dev
```

> **_NOTE:_**  Quarkus now ships with a Dev UI, which is available in dev mode only at <http://localhost:8080/q/dev/>.

## Packaging and running the application

The application can be packaged using:

```shell script
./mvnw package
```

It produces the `quarkus-run.jar` file in the `target/quarkus-app/` directory.
Be aware that it’s not an _über-jar_ as the dependencies are copied into the `target/quarkus-app/lib/` directory.

The application is now runnable using `java -jar target/quarkus-app/quarkus-run.jar`.

If you want to build an _über-jar_, execute the following command:

```shell script
./mvnw package -Dquarkus.package.jar.type=uber-jar
```

The application, packaged as an _über-jar_, is now runnable using `java -jar target/*-runner.jar`.

## Creating a native executable

You can create a native executable using:

```shell script
./mvnw package -Dnative
```

Or, if you don't have GraalVM installed, you can run the native executable build in a container using:

```shell script
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

You can then execute your native executable with: `./target/code-with-quarkus-1.0.0-SNAPSHOT-runner`

If you want to learn more about building native executables, please consult <https://quarkus.io/guides/maven-tooling>.

## Related Guides

- REST ([guide](https://quarkus.io/guides/rest)): A Jakarta REST implementation utilizing build time processing and Vert.x. This extension is not compatible with the quarkus-resteasy extension, or any of the extensions that depend on it.
- Qute Web ([guide](https://quarkiverse.github.io/quarkiverse-docs/quarkus-qute-web/dev/index.html)): Serves Qute templates directly over HTTP.
- Qute ([guide](https://quarkus.io/guides/qute)): Offer templating support for web, email, etc in a build time, type-safe way
- OpenID Connect ([guide](https://quarkus.io/guides/security-openid-connect)): Verify Bearer access tokens and authenticate users with Authorization Code Flow
- WebSockets ([guide](https://quarkus.io/guides/websockets)): WebSocket communication channel support

## Provided Code

### Qute Web

Qute templates like `some-page.html` served via HTTP automatically by Quarkus from the `src/main/resource/templates/pub` directory. No controllers needed. Once the quarkus app is started visit the generated page at http://localhost:8080/some-page?name=World

[Related guide section...](https://docs.quarkiverse.io/quarkus-qute-web/dev/index.html)

### REST

Easily start your REST Web Services

[Related guide section...](https://quarkus.io/guides/getting-started-reactive#reactive-jax-rs-resources)

### WebSockets

WebSocket communication channel starter code

[Related guide section...](https://quarkus.io/guides/websockets)
##6주차 수업 내용
 자바스크립트와 HTML과 연동하는 법을 배움
 선언하지 않으면 연동이 되지 않음
 js을 통해서 search.js, test.js, bootstrap.bundle.min.js를 추가했음
실행할때 오류가 일어나면 그 자리에서 멈춘다는 것을 배움
개발자 모드에서 확인 법 배움 

##9주차 classList.toggle('light-mode') 메서드를 활용해 단 한 줄로 배경과 네비게이션 바의 스타일을 전환가능하게 한다는 것을 알게되었다.
@Entity 클래스에 데이터베이스 테이블을 매핑한다.
transactional 데이터의 내용을 변경한다
path 주소을 지정한다
get 내용을 조회한다
post 데이터를 전송하거나 저장한다
자바와 자바스크립트의 차이점
자바 1.정적 선언 객체를 생성해줘야 하는 반면 스크립트는 동적으로 선언을 안해줘도 된다
2.컴파일과 jym으로 하지만 스크립트는 인터프리터 방식으로 한다
3.main()같은 메서드가 있어야 되는 반면 스크립트는 필요없다
4.백엔드로 데이터베이스 등이라면 스크립트는 웹페이지 같은 프론트엔드이다

##10주차
자바에서 쓰는 어노테이션과 스크립트에서 쓰는 어노테이션이 이름은 같아도 약간씩 역할이 다르다는 사실 깨달았다.
produces 서버에서 브라우저로 미리 데이터를 지정해주는 역할을 한다
get 자바에서는 내용을 조회했다면 여기서는 접근 방식을 처리한다
post 저장은 하지 않고 데이터를 전송하는 역할을 한다
formparam 전송된 데이터를 꺼내쓰는 역할을 한다  post와 한 쌍을 이룬다

inject 객체를 주입한다 클래스에 포함된다 필드에 위치하고 수동이다
observer 감지를 할때 쓴다 이벤트를 감지하고 파라미터에 위치하며 능동이다

actiom = "/~"주소 지정
 method = "post" 주소창에 비밀번호를 노출하지 않기 위해 사용한다
 session().destroy() 로그아웃이나 세션이 다 되었을때 데이터베이스에는 이력이 남아있지만 화면에 정보는 다 삭제한다
 unique = ture 중복가입 방지
 required가 없으면 404에러가 일어난다.
 
 async/await 자바스크립트는 한줄 씩 동기적으로 하는 반면 해시태그 작업는 비동기적인 작업이라서 끝내기 전에 넘어가는 문제가 발생한다
 이를 막기 위해 await를 사용하여 해시태그 작업이 완료될 때까지 대기시킨다

 LOWER은 대소문자를 확인하는데 쓰인다
 hidden을 활용하여 우리 눈에는 보이지 않는 투명한 상자에 해시태그로 가려진 비밀번호를 넣어 안전하게 데이터베이스까지 운송한다는 것을 알게 되었다
 그리고 해시태그의 중요성을 깨달았다 비번이 털렸더라도 해시태그는 비번을 가려주기 때문에 해커 비번을  풀 동안 비번을 바꾸거나 대처할 수 있는 시간을 벌 수 있기 때문이다

 