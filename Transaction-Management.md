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


## Programatic transaction management