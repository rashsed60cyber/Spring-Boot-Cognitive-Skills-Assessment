# GitHub Repository: [[PASTE YOUR GITHUB REPOSITORY URL HERE]](https://github.com/rashsed60cyber/Spring-Boot-Cognitive-Skills-Assessment)

# Spring Boot Cognitive Skills Assessment — Solutions

**Topics:** Spring Boot Framework, JPA, Annotations, Dependency Injection, IoC, JDBC and REST API  
**Total:** 10 questions × 0.5 = 5 marks

> **Submission note:** Replace the repository URL placeholder on the first line with your actual GitHub repository URL before submitting this README.

---

## Q1. Framework Basics — Main Class

### Errors
1. `SpringApplication` is used without importing it.
2. The class is missing `@SpringBootApplication`. This annotation enables Spring Boot auto-configuration and component scanning, and marks the application configuration.
3. `SpringApplication.run()` should receive the application class and the command-line arguments (`args`).

### Correct code

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### Explanation
`@SpringBootApplication` is the main annotation used by a typical Spring Boot application. Without it, Spring Boot does not get the usual application configuration, auto-configuration and component-scanning setup. The `args` parameter passes command-line arguments to the application.

---

## Q2. Annotation — Stereotypes

### Errors
1. `@Repository` is incorrectly placed on `OrderService`. A service-layer class should normally use `@Service`.
2. `OrderRepository` is a plain class without a Spring stereotype annotation or a `@Bean` declaration. Therefore, Spring does not automatically create it as a bean, so it cannot be injected.
3. The required imports and the `Order` class are assumed to exist.

### Correct code — simple class-based example

```java
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

### Explanation
`@Service` identifies business-logic classes, while `@Repository` identifies data-access classes. Both make their classes eligible for component scanning when they are inside the scanned package. Constructor injection is used here because it makes the dependency explicit and supports a `final` field.

---

## Q3. Dependency Injection — Initialization Order

### Error
The code calls `gateway.init()` inside the no-argument constructor. However, `gateway` is populated by field injection only after the constructor has finished. At constructor execution time, `gateway` is `null`, so the application can throw a `NullPointerException` while creating the bean.

### Fix 1 — Constructor injection

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

The dependency is provided as a constructor argument, so it is available when the constructor runs. This example assumes calling `init()` there is safe; initialization that depends on the fully constructed Spring context is better placed in a lifecycle callback.

### Fix 2 — Use `@PostConstruct`

```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

`@PostConstruct` runs after dependency injection has completed, so `gateway` is available. In modern Spring Boot versions, use `jakarta.annotation.PostConstruct`; older Spring Boot 2 projects commonly use `javax.annotation.PostConstruct`.

---

## Q4. Dependency Injection — Ambiguous Beans

### Error
Both `EmailNotifier` and `SmsNotifier` implement `Notifier` and are registered as Spring components. When Spring creates `AlertService`, it finds two matching beans for the constructor parameter. Spring throws `NoUniqueBeanDefinitionException` because it cannot decide which one to inject.

### Fix 1 — Use `@Primary`

```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
public class EmailNotifier implements Notifier {
    @Override
    public void send(String msg) {
        // Send email
    }
}
```

`@Primary` tells Spring to prefer `EmailNotifier` when a single `Notifier` bean is required and no qualifier is specified.

### Fix 2 — Use `@Qualifier`

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

The default bean name for `SmsNotifier` is `smsNotifier`. `@Qualifier` explicitly selects that bean. Either fix can resolve the ambiguity; use the one that matches the intended design.

---

## Q5. IoC — Bean Configuration

### Error
`ReportService` creates the configuration class manually using `new AppConfig()` and directly calls its `dataSource()` method. This bypasses Spring's container-managed dependency injection and lifecycle. The manually created configuration object is not the Spring-managed configuration bean. Its `dataSource()` call can create a separate `DataSource` instead of using the managed singleton bean.

### Correct code

```java
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use the injected DataSource
    }
}
```

The `AppConfig` class can continue to declare the bean:

```java
import javax.sql.DataSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.zaxxer.hikari.HikariDataSource;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

### Explanation
Inversion of Control (IoC) means that Spring, rather than application code, manages object creation and dependencies. The Spring container creates the `DataSource` bean and injects it into `ReportService`. Do not manually instantiate Spring configuration classes or managed dependencies with `new`.

---

## Q6. JPA — Entity Mapping

### Errors
1. The `email` field declaration is missing a semicolon.
2. The entity has no field marked with `@Id`. JPA requires every entity to have a primary-key field.
3. The `id` field has no generation strategy. If the database should generate IDs, use `@GeneratedValue`.
4. The entity should have a public or protected no-argument constructor. The shown constructor is public, which is acceptable.
5. Required JPA annotations are assumed to be imported.

### Correct code

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    // Getters and setters can be added here.
}
```

### Explanation
`@Entity` marks the class as a JPA entity. `@Id` identifies its primary key, and `@GeneratedValue` configures automatic ID generation. `@Column` maps a field to a database column. The no-argument constructor allows JPA to instantiate the entity.

---

## Q7. JPA — Repository

### Errors
1. `JpaRepository` is an interface, so it should not be extended by a concrete class in this way.
2. `JpaRepository` requires two generic types: the entity type and the primary-key type.
3. `findByNameAndAge` refers to two entity properties (`name` and `age`), so the method must accept two parameters.
4. The `Student` entity must contain an `age` property for this derived query to work.

### Correct code

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

### Explanation
Spring Data JPA automatically implements repository interfaces at runtime. `Student` is the entity type and `Long` is the primary-key type. The derived query method name tells Spring Data to search by both `name` and `age`. The corresponding properties must exist in the `Student` entity.

---

## Q8. JDBC — Security and Resource Management

### Two major problems
1. **SQL Injection:** The query concatenates user input (`city`) directly into SQL. A malicious value could change the meaning of the query.
2. **Resource leak:** `Connection`, `Statement` and `ResultSet` are not closed. This can exhaust database resources.

### Correct code using `PreparedStatement` and try-with-resources

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {

    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

### Explanation
A `PreparedStatement` uses a placeholder (`?`) and binds the city value separately, helping prevent SQL injection. Try-with-resources automatically closes the connection, statement and result set, even if an exception occurs.

---

## Q9. REST API — Controller

### Errors
1. `@Controller` is primarily intended for MVC views. For a REST API that returns objects as JSON, use `@RestController` (or add `@ResponseBody` to each handler).
2. The `getUser` parameter is missing `@PathVariable`, so Spring does not explicitly bind `{id}` from the URL to the method parameter.
3. The `create` parameter is missing `@RequestBody`, so Spring does not read the incoming JSON request body as a `User` object.

### Correct code

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

### Explanation
`@RestController` combines `@Controller` and `@ResponseBody`, so returned objects are written to the HTTP response body, typically as JSON. `@PathVariable` reads the ID from the URL, while `@RequestBody` converts incoming JSON into a Java object.

---

## Q10. REST API — HTTP Semantics and Error Handling

### Three problems
1. **Unsafe Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` if the product does not exist. Handle the missing value and return HTTP 404.
2. **Incorrect HTTP method and URI convention:** Deletion should use `@DeleteMapping("/{id}")`, not `@PostMapping("/delete/{id}")`. The HTTP method should describe the operation.
3. **Incorrect response status:** Returning the text `"deleted"` normally produces HTTP 200. A successful deletion is commonly represented by HTTP 204 No Content. A missing product should produce 404.

### Correct code

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product not found"));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {

        if (!repo.existsById(id)) {
            throw new ResponseStatusException(
                    HttpStatus.NOT_FOUND, "Product not found");
        }

        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Explanation
`findById()` returns an `Optional<Product>`. `orElseThrow()` handles the case where no product exists and returns HTTP 404 through `ResponseStatusException`. `@DeleteMapping` follows REST conventions for deletion. `ResponseEntity.noContent()` returns HTTP 204 with no response body.

---

## Quick Revision — Important Concepts

| Concept | Meaning |
|---|---|
| `@SpringBootApplication` | Main Spring Boot application configuration |
| `@Component` | Registers a class as a Spring-managed bean |
| `@Service` | Marks a service/business-logic class |
| `@Repository` | Marks a data-access class |
| `@Autowired` | Requests dependency injection |
| Constructor Injection | Supplies dependencies through a constructor |
| `@Primary` | Selects a preferred bean when multiple candidates exist |
| `@Qualifier` | Selects a specific bean by name/qualifier |
| IoC | Spring container controls object creation and management |
| `@Entity` | Marks a JPA entity |
| `@Id` | Defines the entity primary key |
| `JpaRepository<T, ID>` | Provides standard JPA database operations |
| `PreparedStatement` | Safely binds SQL parameters |
| `@RestController` | Creates REST endpoints whose return values form the response body |
| `@PathVariable` | Reads a value from the URL path |
| `@RequestBody` | Reads JSON/XML request data into an object |
| `@GetMapping` | Handles HTTP GET requests |
| `@PostMapping` | Handles HTTP POST requests |
| `@DeleteMapping` | Handles HTTP DELETE requests |
| HTTP 200 | OK |
| HTTP 201 | Created |
| HTTP 204 | No Content |
| HTTP 404 | Not Found |

---

## Conclusion

This assessment demonstrates common mistakes in Spring Boot application setup, bean management, dependency injection, JPA repositories, JDBC security and REST API design. Correct annotations, constructor injection, container-managed beans, safe SQL parameter binding and appropriate HTTP methods/status codes help create reliable Spring Boot applications.

**End of Assignment**
