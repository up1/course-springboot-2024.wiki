# Application metric with Spring Boot
* [Actuator](https://docs.spring.io/spring-boot/docs/2.0.x/reference/html/production-ready.html)
* [Micrometer](https://micrometer.io/)
* [Prometheus](https://prometheus.io/)
* [Grafana](https://grafana.com/)

## Step for Application metric

### 1. Add dependency to file `pom.xml`
* Actuator
* Micrometer + Prometheus

```
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
	<groupId>io.micrometer</groupId>
	<artifactId>micrometer-registry-prometheus</artifactId>
	<scope>runtime</scope>
</dependency>
```

### 2. Expose prometheus via Management endpoint for web in file `application.properties`
* Healthcheck
* Info
* Prometheus

```
info.app.name=My demo service
info.app.description=My demo service description
info.app.version=1.0.0
management.endpoints.web.exposure.include=health,info,prometheus

```

### 3. Start the spring boot server
* Check result in URL = `http://localhost:8080/actuator`

