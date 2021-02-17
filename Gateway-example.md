# Working with Gateway
* Call API from `https://jsonplaceholder.typicode.com//posts/{id}`

## Add dependency in `pom.xml`
* Contract Stub Runner

```
<properties>
    <java.version>11</java.version>
    <spring-cloud.version>2020.0.0</spring-cloud.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-contract-stub-runner</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
    </repository>
</repositories>
```

## 1. Edit file `application.properties`
```
post.api.url=https://jsonplaceholder.typicode.com
```

## 2. Create file PostGateway.java
```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClientException;
import org.springframework.web.client.RestTemplate;

import java.util.Optional;

@Component
public class PostGateway {

    private final RestTemplate restTemplate;
    private final String postApiUrl;

    @Autowired
    public PostGateway(final RestTemplate restTemplate,
                       @Value("${post.api.url}") final String postApiUrl) {
        this.restTemplate = restTemplate;
        this.postApiUrl = postApiUrl;
    }

    public Optional<PostResponse> getPostById(int id) {
        String url = String.format("%s/posts/%d", postApiUrl, id);

        try {
            return Optional.ofNullable(
                    restTemplate.getForObject(url, PostResponse.class));
        } catch (RestClientException e) {
            return Optional.empty();
        }
    }

}
```

## 3. Create file PostResponse.java
```
public class PostResponse {
    private int id;
    private int userId;
    private String title;
    private String body;

    // Setter/Getter methods
```

## 4. Create bean of RestTemplate
```
@Bean
public RestTemplate restTemplate() {
    return new RestTemplateBuilder().build();
}
```