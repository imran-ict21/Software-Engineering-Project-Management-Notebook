# Spring Boot Cognitive Skills Assessment

**GitHub Repository:**  
https://github.com/imran-ict21/Software-Engineering-Project-Management-Notebook/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT

## Student Information

| Field | Details |
|---|---|
| Name | Imran Hossen |
| Student ID | IT24063 |
| Department | Information and Communication Technology (ICT) |
| University | Mawlana Bhashani Science and Technology University (MBSTU) |
| Assessment | Spring Boot Cognitive Skills Assessment |
| Total Marks | 5 (10 questions × 0.5) |

---

## Introduction

In this assessment, I worked with some common mistakes that can happen while developing applications with Java and Spring Boot. The questions cover the main application class, annotations, dependency injection, IoC, JPA, JDBC and REST APIs.

For every question, I have pointed out the problems in the given code, explained why they can cause an issue, and shown one way to correct them. The code examples are focused on the problem in each question, so the required imports and project configuration should be included when using them in a complete application.

**Version note:** The JPA examples use `jakarta.persistence`, which is used in Spring Boot 3.x. For Spring Boot 2.x, use the matching `javax.persistence` imports. The `@PostConstruct` import also depends on the Spring Boot version.

---

## Q1. Framework Basics (Main Class)

### Given code

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

### Errors found

1. The class is missing `@SpringBootApplication`. This annotation provides the usual Spring Boot configuration, auto-configuration and component scanning.
2. `SpringApplication` has not been imported.
3. The `args` parameter should be passed to `SpringApplication.run()` so that command-line arguments are available to the application.

### Why it is a problem

Without the Spring Boot application annotation, the class does not provide the standard setup expected from a typical Spring Boot entry point. Also, without the import, Java cannot find `SpringApplication`. The one-argument call can compile because the arguments parameter is variable-length, but it does not pass the `args` received by `main`.

### Corrected code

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

`@SpringBootApplication` combines `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`. The `run()` method starts the Spring application context. Passing `args` also forwards the command-line arguments.

---

## Q2. Annotation: Stereotypes

### Given code

```java
@Repository
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

### Errors found

1. `OrderService` uses `@Repository`, but it belongs to the service layer. It should use `@Service`.
2. `OrderRepository` is not registered as a Spring bean. It has no stereotype annotation and is not created through a `@Bean` method.
3. If the intention is to use Spring Data JPA, the repository would normally be an interface extending `JpaRepository`.

### Why it is a problem

Spring can inject a dependency only when it can find a suitable bean in its application context. Since the given `OrderRepository` is not registered as a bean, Spring cannot inject it into `OrderService`. This can cause an unsatisfied dependency during startup.

### Corrected code (simple repository class)

```java
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;
import java.util.ArrayList;
import java.util.List;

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

`@Service` is used for the business logic layer, while `@Repository` is used for data access. Both classes can then be found by component scanning. I used constructor injection so that the required repository is provided when the service is created.

---

## Q3. Dependency Injection

### Given code

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```

### Errors found

1. The constructor calls `gateway.init()` before Spring injects the field.
2. At that point, `gateway` is still `null`.
3. As a result, the constructor can throw a `NullPointerException`, and Spring cannot finish creating the bean.

### Fix 1: Constructor injection

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Explanation:** Spring passes the `PaymentGateway` bean into the constructor. This means the service receives the dependency before using it. The gateway must itself be a Spring bean.

### Fix 2: Use a lifecycle callback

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

**Explanation:** `@PostConstruct` runs after Spring has injected the fields. Therefore, the gateway is available when `initialize()` is called. In a Spring Boot 2.x project, the appropriate `javax.annotation.PostConstruct` import may be needed.

---

## Q4. Dependency Injection: Ambiguity

### Given code

```java
public interface Notifier {
    void send(String msg);
}

@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}

@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) { /* sms */ }
}

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

### Error found

Both `EmailNotifier` and `SmsNotifier` are Spring beans that implement `Notifier`. When Spring tries to inject one `Notifier` into `AlertService`, it finds two matching beans and cannot choose one automatically.

### Exception

The bean selection problem is represented by `NoUniqueBeanDefinitionException`. During application startup, it is commonly reported as part of an `UnsatisfiedDependencyException`.

### Fix 1: Use `@Primary`

```java
@Component
@Primary
public class EmailNotifier implements Notifier {

    @Override
    public void send(String msg) {
        // Send email
    }
}
```

**Explanation:** `@Primary` tells Spring to choose `EmailNotifier` by default when one `Notifier` is needed and no specific qualifier is given.

### Fix 2: Use `@Qualifier`

```java
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(
            @Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Explanation:** `@Qualifier` selects the required bean by name. By default, the component name for `SmsNotifier` is `smsNotifier`.

---

## Q5. IoC: Bean Configuration

### Given code

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {

    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```

### Errors found

1. `new AppConfig()` manually creates a configuration object instead of using the one managed by Spring.
2. `ReportService` creates its own dependency. This goes against the IoC principle, where Spring should manage and provide dependencies.
3. Calling the method on a manually created configuration object can create a new `DataSource` each time. It bypasses the Spring-managed bean lifecycle and configuration proxy.
4. The new `HikariDataSource` has no database connection settings in the given code.

### Corrected code

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/my_database");
        config.setUsername("root");
        config.setPassword("your_password");

        return new HikariDataSource(config);
    }
}
```

```java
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

### Explanation

With IoC, the Spring container creates and manages objects instead of application classes creating their dependencies themselves. The `@Bean` method registers the `DataSource`, and Spring provides it to `ReportService` through constructor injection. In a real project, database settings should normally come from external configuration rather than hardcoded credentials.

---

## Q6. JPA: Entity Mapping

### Given code

```java
@Entity
public class Student {

    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```

### Errors found

1. There is no `@Id` annotation. A JPA entity needs a primary key.
2. The `email` field is missing a semicolon, which is a Java syntax error.
3. The persistence annotations need the correct imports.
4. Getters and setters are not always required for field-access JPA mapping, but they are useful for normal application code and data access.

### Corrected code

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

### Explanation

`@Entity` marks the class as a database entity. `@Id` identifies the primary key, and `@GeneratedValue` configures automatic ID generation. `@Column` maps the email field to the `email` column. JPA also requires a public or protected no-argument constructor; this example has a public one.

---

## Q7. JPA: Repository

### Given code

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {

    List<Student> findByNameAndAge(String name);
}
```

### Errors found

1. A Spring Data JPA repository should normally be declared as an interface, not a class.
2. `JpaRepository` needs two generic types: the entity type and the primary-key type.
3. The method name contains both `Name` and `Age`, but the method accepts only one argument.
4. The `Student` entity must have properties named `name` and `age` for this derived query to work.

### Corrected code

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface StudentRepository
        extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

The entity should contain matching properties, for example:

```java
private String name;
private Integer age;
```

### Explanation

`JpaRepository<Student, Long>` means this repository works with the `Student` entity and its ID type is `Long`. Spring Data JPA provides common CRUD methods automatically. It can also create the query for `findByNameAndAge` from the method name, provided the entity has both properties.

---

## Q8. JDBC

### Given code

```java
public List<String> getNames(String city) throws SQLException {
    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'");

    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    return names;
}
```

### Two main problems

**1. SQL injection**

The `city` value is added directly to the SQL string. Someone could provide specially written input that changes the query. This is a security risk.

**2. Resources are not closed**

The connection, statement and result set are left open. If this happens repeatedly, the application may run out of database resources.

### Corrected code using PreparedStatement

```java
public List<String> getNames(String city) throws SQLException {

    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn =
                 DriverManager.getConnection(url, user, pass);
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

The `?` placeholder keeps the user input separate from the SQL command. `PreparedStatement` helps prevent SQL injection. The try-with-resources blocks close the connection, statement and result set automatically, including when an exception occurs.

### Alternative using Spring JdbcTemplate

```java
@Repository
public class UserRepository {

    private final JdbcTemplate jdbcTemplate;

    public UserRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {

        String sql = "SELECT name FROM users WHERE city = ?";

        return jdbcTemplate.query(
            sql,
            (rs, rowNum) -> rs.getString("name"),
            city
        );
    }
}
```

`JdbcTemplate` handles the usual JDBC resource cleanup. It also supports parameterized queries.

---

## Q9. REST API: Controller

### Given code

```java
@Controller
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```

### Errors found

1. `@Controller` is not the usual choice for a REST API. `@RestController` is more suitable because it writes returned objects to the response body.
2. The `id` parameter needs `@PathVariable` to bind it to the `{id}` part of the URL.
3. The `user` parameter needs `@RequestBody` so Spring can read the JSON request body and convert it into a Java object.
4. Constructor injection is a clearer option for the required `UserService` dependency.

### Why the requests do not work as expected

For `GET /api/users/5`, Spring needs `@PathVariable` to read `5` from the URL. For `POST /api/users` with JSON, `@RequestBody` tells Spring to deserialize the request body into a `User`. Without `@RestController`, the returned object may also be treated as a view-related result rather than a JSON response body.

### Corrected code

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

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
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

### Explanation

`@RestController` makes the returned object part of the HTTP response body. `@PathVariable` reads the ID from the URL, while `@RequestBody` reads the JSON body. `201 Created` is a suitable status for a successful create request. The service should also handle a user that does not exist and return an appropriate 404 response.

---

## Q10. REST API: HTTP Semantics and Error Handling

### Given code

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }

    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```

### Three main problems

**1. Unsafe Optional handling**

`findById()` returns an `Optional<Product>`. Calling `.get()` without checking it can throw `NoSuchElementException` if the product does not exist. The controller should return a 404 response in that case.

**2. Wrong HTTP method and URL style**

The code uses POST with `/delete/{id}`. For a REST API, deleting a product should use the HTTP DELETE method and the resource URL `/api/products/{id}`.

**3. Response status is not clear**

The delete method returns the text `"deleted"` with a normal success response. A successful deletion is commonly represented by HTTP 204 No Content. If the product is missing, the API should return HTTP 404.

### Corrected code

```java
import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {

        Product product = repo.findById(id)
                .orElseThrow(() ->
                    new ResponseStatusException(
                        HttpStatus.NOT_FOUND,
                        "Product not found"
                    )
                );

        return ResponseEntity.ok(product);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {

        if (!repo.existsById(id)) {
            throw new ResponseStatusException(
                HttpStatus.NOT_FOUND,
                "Product not found"
            );
        }

        repo.deleteById(id);

        return ResponseEntity.noContent().build();
    }
}
```

### Explanation

`orElseThrow()` handles the case where the product is not found and returns HTTP 404. `@DeleteMapping` uses the correct HTTP method and resource URL. `ResponseEntity.ok()` returns HTTP 200 with the product, while `noContent()` returns HTTP 204 after deletion.

The `existsById()` check makes the example easy to follow. In an application with many simultaneous requests, a product could be deleted between the check and the delete operation, so production code should handle that possibility as well.

---

## Summary

| Topic | What I learned |
|---|---|
| Spring Boot main class | How to configure and start a Spring Boot application |
| Stereotype annotations | The different roles of `@Service` and `@Repository` |
| Dependency injection | Why a dependency must be available before it is used |
| Bean ambiguity | How `@Primary` and `@Qualifier` select a bean |
| IoC | Why dependencies should be managed by the Spring container |
| JPA entity | How to define an entity and its primary key |
| JPA repository | How to use `JpaRepository` and derived query methods |
| JDBC | How to avoid SQL injection and close resources |
| REST controller | How to map path variables and JSON request bodies |
| HTTP semantics | How to use suitable HTTP methods and response status codes |

## Conclusion

While working through these questions, I reviewed several important parts of Spring Boot development. I learned why Spring-managed beans are needed for dependency injection, how JPA entities and repositories are structured, and why JDBC code needs safe query handling and proper resource cleanup. The REST API questions also helped me understand the use of path variables, request bodies, HTTP methods and response status codes.

These are useful basics to understand before building larger Spring Boot applications.

---

**End of Assessment**
