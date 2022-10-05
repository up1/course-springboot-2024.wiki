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