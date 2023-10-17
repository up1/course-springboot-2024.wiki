# Working with Spring Security
  * [Spring Security](https://spring.io/projects/spring-security)
    * Use username and password for authentication process
    * [JWT-JSON Web Tokens](https://jwt.io/)
    * Session storage with Redis or Memmory-based

## Step 1 :: Add Spring Security library

build.gradle
```
implementation 'io.jsonwebtoken:jjwt-api:0.12.2'
implementation 'io.jsonwebtoken:jjwt-impl:0.12.2'
implementation 'io.jsonwebtoken:jjwt-jackson:0.12.2'
implementation 'org.springframework.boot:spring-boot-starter-security'
testImplementation 'org.springframework.security:spring-security-test'
```

pom.xml
```

```

## Step 2 :: Flow of authentication and authorization
* Sign up
* Sign in
* Access to protected resources with JWT Token

