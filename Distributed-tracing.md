## Distributed tracing with Spring Boot
* [Spring Cloud Sleuth](https://spring.io/projects/spring-cloud-sleuth)
    * [OpenTelemetry](https://opentelemetry.io/)
    * Tools
      * [Zipkin](https://zipkin.io/)
      * [Jaeger](https://www.jaegertracing.io/)


### 1. Add dependency in file `pom.xml`
* Spring Cloud Sleuth
* Zipkin client
* Jaeger client
```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
<dependency>
	<groupId>io.jaegertracing</groupId>
	<artifactId>jaeger-client</artifactId>
	<version>1.8.1</version>
</dependency>
```