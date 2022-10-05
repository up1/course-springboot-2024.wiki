## Distributed tracing with Spring Boot
* [Spring Cloud Sleuth](https://spring.io/projects/spring-cloud-sleuth)
    * [OpenTelemetry](https://opentelemetry.io/)
    * Tools
      * [Zipkin](https://zipkin.io/)
      * [Jaeger](https://www.jaegertracing.io/)


### 1. Add dependency in file `pom.xml`
* Spring Cloud Sleuth
* Zipkin client
```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
```

### 2. Start Zipkin and Jaeger

Zipkin
```
$curl -sSL https://zipkin.io/quickstart.sh | bash -s
$java -jar zipkin.jar
```
Access to Zipkin server with URL=http://localhost:9411

### 3. Config Zipkin server  in file `application.properties`

```
spring.application.name=service-1

# Zipkin
spring.zipkin.baseUrl=http://localhost:9411
```

### 4. Start Spring boot service
* service1 (port=8081) -> service2 (port=8082)

```
$mvnw spring-boot:run
```


 

