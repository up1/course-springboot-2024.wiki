# Working with External API with [OpenFeign](https://spring.io/projects/spring-cloud-openfeign)
* Call API from `https://jsonplaceholder.typicode.com/users/{id}`

## Add dependency in `pom.xml`
* OpenFeign from Spring Cloud

```
<properties>
    <spring-cloud.version>2021.0.4</spring-cloud.version>
</properties>

<dependencies>
    <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-starter-openfeign</artifactId>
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

```


## Create file UserApi.java
```
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(value = "USER-API", url = "https://jsonplaceholder.typicode.com")
public interface UserApi {
    @GetMapping(value = "/users/{id}")
    UserResponse getUserById(@PathVariable("id") int id);
}
```

## Create file UserResponse.java
```
public class UserResponse {
    private int id;
    private String name;
    private String username;

    // Setter/Getter methods
```

## Enable OpenFeign Clients
```
@SpringBootApplication
@EnableFeignClients
public class Day01Application {
}
```

## Call UserApi from Gateway class
```
@Component
public class UserGateway {

    @Autowired
    private UserApi userApi;

    public UserResponse getById(int id) {
        return userApi.getUserById(id);
    }

}
```

## Testing with Gateway class
```
@SpringBootTest
public class UserGatewayTest {

    @Autowired
    private UserGateway userGateway;

    @Test
    public void getById() {
        UserResponse response = userGateway.getById(1);
        assertEquals(1,response.getId());
    }
}
```

### Reference Websites
* https://www.baeldung.com/spring-cloud-feign-integration-tests