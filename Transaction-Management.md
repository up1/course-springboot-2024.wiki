## Transaction Management in Spring Boot
* Declarative
* Programatic

## Enable logs of database

File `application.properties`
```
spring.jpa.show-sql=true
logging.level.org.hibernate.engine.transaction.internal.TransactionImpl=DEBUG
```

## Declarative transaction management
* Enable transaction manager with `@EnableTransactionManagement`

```
@SpringBootApplication
@EnableTransactionManagement
public class Application {
  public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
  }
}
```


## Programatic transaction management