## Введение

Серверная часть проекта **Anonimo** реализована на основе **Spring Boot**, с использованием **PostgreSQL** как системы управления базами данных. Для управления зависимостями используется **Maven**. Архитектура приложения включает многослойную структуру: контроллеры, сервисы, репозитории и модели, что способствует четкому разделению логики и улучшению масштабируемости. Взаимодействие с базой данных осуществляется через **Spring Data JPA** для удобного и безопасного выполнения операций с данными.

## Структура проекта

Проект организован по следующей структуре:
```
/src
  /main
    /java/com/anonimo
      /controller       - Контроллеры для обработки HTTP-запросов
      /model            - Модели (сущности) для работы с базой данных
      /repository       - Репозитории для работы с базой данных через JPA
      /service          - Сервисы для бизнес-логики
      /dto              - Объекты передачи данных (DTO) для взаимодействия с API
      /config           - Конфигурации проекта
      /security         - Конфигурации безопасности (OAuth, JWT)
    /resources
      /application.properties  - Конфигурация базы данных и других параметров
```

## Основные компоненты

### 1. Контроллеры (Controllers)
Контроллеры принимают HTTP-запросы и перенаправляют их на соответствующие сервисы для обработки.

#### Пример контроллера для пользователей
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService userService;

    @GetMapping
    public List<UserDTO> getUsers(@RequestParam(required = false) String role,
                                  @RequestParam(required = false) String status) {
        return userService.getUsers(role, status);
    }

    @GetMapping("/{id}")
    public UserDTO getUser(@PathVariable Long id) {
        return userService.getUserById(id);
    }

    @PostMapping
    public UserDTO createUser(@RequestBody User user) {
        return userService.createUser(user);
    }
}
```

### 2. Сервисы (Services)
Сервисы инкапсулируют бизнес-логику приложения.

#### Пример сервиса для пользователей
```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;

    public List<UserDTO> getUsers(String role, String status) {
        List<User> users = (role != null && status != null)
            ? userRepository.findByRoleAndStatus(role, status)
            : userRepository.findAll();
        return users.stream()
                    .map(user -> new UserDTO(user.getId(), user.getName(), user.getRole()))
                    .collect(Collectors.toList());
    }

    public UserDTO getUserById(Long id) {
        return userRepository.findById(id)
                .map(user -> new UserDTO(user.getId(), user.getName(), user.getRole()))
                .orElseThrow(() -> new RuntimeException("User not found"));
    }

    public UserDTO createUser(User user) {
        User savedUser = userRepository.save(user);
        return new UserDTO(savedUser.getId(), savedUser.getName(), savedUser.getRole());
    }
}
```

### 3. Репозитории (Repositories)

#### Пример репозитория для пользователей
```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByRoleAndStatus(String role, String status);
}
```

### 4. Модели (Models)

#### Пример модели пользователя
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String role;
    private String status;

    // Геттеры и сеттеры
}
```

### 5. DTO (Data Transfer Objects)

#### Пример DTO для пользователя
```java
public class UserDTO {
    private Long id;
    private String name;
    private String role;

    public UserDTO(Long id, String name, String role) {
        this.id = id;
        this.name = name;
        this.role = role;
    }
    // Геттеры и сеттеры
}
```

## 6. Конфигурация базы данных

Пример **application.properties**:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/anonimo
spring.datasource.username=postgres
spring.datasource.password=password
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## 7. Конфигурация безопасности (Security)

#### Пример конфигурации безопасности с использованием JWT
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/api/auth/**").permitAll()
            .anyRequest().authenticated()
            .and()
            .cors().and().csrf().disable();
    }

    @Override
    @Bean
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
}
```

## Заключение

Серверная часть проекта **Anonimo** использует архитектуру с разделением на слои: **контроллеры, сервисы, репозитории и модели**, что способствует поддерживаемости и расширяемости проекта. Взаимодействие с базой данных осуществляется через **Spring Data JPA**, а для безопасности и аутентификации используется **JWT**. Структура приложения обеспечивает гибкость, позволяя легко добавлять новые функции и поддерживать проект на длительную перспективу.

