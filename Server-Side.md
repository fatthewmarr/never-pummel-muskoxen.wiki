## Architecture and Development

**GetIt**'s server-side application is a Java application using Spring Boot, Web, and Data. The Java application consists of five separate packages: `model`, `controllers`, `repository`, `service`, and `app`

The `model` package contains classes which model objects that are persisted into the database. Classes inside `model` use annotations from the Java Persistence API to describe how their fields map to relational database columns. Model classes use the `@Entity` and `@Table` annotations to mark the classes as relational database tables, and the `@Column` annotation for the fields to define their types and any constraints in the database. Model classes also use the Spring `@Component` annotation to mark them as beans to be managed by Spring.

The `controllers` package exposes endpoints which are used to access and modify data from the Angular web application. Classes in `controllers` use the Spring Web `@RequestMapping` annotation to map URL patterns to controller classes, and also to map URL patterns to specific methods. Each controller class also uses the Spring Web `@RestController` annotation to mark itself as a controller, and the `@CrossOrigin` annotation to allow requests from the Angular web application.

The `repository` package consists of interfaces which extend `JpaRepository`, which are used to define methods for accessing data from the database. These interfaces define query methods for accessing data from the database according to the [JPA Repository query syntax](https://docs.spring.io/spring-data/jpa/docs/1.4.2.RELEASE/reference/html/jpa.repositories.html). Repository classes also use the Spring `@Repository` annotation, which allows the exceptions their methods throw to be translated into Spring `DataAccessException`s.

The `service` package classes defines methods which are used by the controller classes. Service classes contain a reference to a repository interface for a model class. The service class methods call repository methods to perform operations on the database. Service classes include the Spring framework `@Service` annotation to mark themselves as services, and the `@Transactional` annotation, which automates much of the boilerplate code involved in database transactions.

Finally, the `app` package contains the `App.java` class. It uses the `@SpringApplication` annotation, which allows the class to do all of the setup involved in running the application in a single method, `SpringApplication.run(App.class, args);`, which is the most magical thing in the entire Spring framework.

## Technologies
* Java 8
* ojdbc7
* Spring Boot
* Spring Web
* Spring Data