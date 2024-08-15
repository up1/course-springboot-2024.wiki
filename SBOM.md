## Spring Boot SBOM (Software Bill of Materials)
* https://spring.io/blog/2024/05/24/sbom-support-in-spring-boot-3-3

## Add dependencies to project
* Spring Boot Actuator 
* CycloneDX SBOM support 

## Enable actuator and SBOM
* application.properties

```
management.endpoints.web.exposure.include=health,sbom
```

## Build your project
```
$mvnw clean package
```

## Start server
Access to url of actuator
* http://localhost:8080/actuator





