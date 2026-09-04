# Working with Gateway
* Call API from `https://jsonplaceholder.typicode.com/posts/{id}`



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


## Working with [RestClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
```
@Component
public class PostGateway {

    private final RestClient restClient;

    public PostGateway(RestClient.Builder restClientBuilder,
                       @Value("${post.api.url}") final String baseUrl) {
        HttpClient httpClient = HttpClient.newBuilder().version(HttpClient.Version.HTTP_1_1).build();
        this.restClient = restClientBuilder.baseUrl(baseUrl)
                .requestFactory(new JdkClientHttpRequestFactory(httpClient))
                .build();
    }

    public Optional<PostResponse> getPostById(int id) {
        PostResponse response = restClient.get()
                .uri("/posts/" + id)
                .retrieve()
                .body(PostResponse.class);
        return Optional.ofNullable(response);
    }

}
```

Testing
```
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class PostGatewayTest {

    @Autowired
    private PostGateway postGateway;

    @Test
    void getPostById() {
        Optional<PostResponse> result = postGateway.getPostById(1);
        assertTrue(result.isPresent());
        PostResponse post = result.get();
        assertNotNull(post);
    }
}
```