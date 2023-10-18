# API Document with [Swagger](https://swagger.io/) or [SpringDoc](https://springdoc.org/)


Edit file `pom.xml`

For Spring Boot 2
```
<dependency>
      <groupId>org.springdoc</groupId>
      <artifactId>springdoc-openapi-ui</artifactId>
      <version>1.6.9</version>
</dependency>
```


For Spring Boot 3+
```
<dependency>
	<groupId>org.springdoc</groupId>
	<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
	<version>2.1.0</version>
</dependency>
```

URL of Swagger UI
* http://localhost:8080/swagger-ui.html