Это руководство предназначено для разработчиков, работающих над проектом Anonimo, который состоит из серверной части на Java с использованием Spring Boot и клиентской части на React. В документе описаны шаги по установке, настройке, принципам разработки и лучшим практикам для обеих частей.

## Структура проекта

Проект состоит из двух основных компонентов:

- **Backend**: серверная часть на Java с Spring Boot, использующая PostgreSQL и управляемая через REST API.
- **Frontend**: клиентская часть на React, использующая Vite, TypeScript, и библиотеки для UI, такие как Mantine и Axios.

### Структура каталогов

#### Backend
```
/src/main/java/com/anonimo
  ├── controller     # Контроллеры для обработки HTTP-запросов
  ├── service        # Логика обработки запросов
  ├── repository     # Доступ к данным через Spring Data JPA
  └── model          # Сущности для взаимодействия с базой данных

/src/main/resources
  └── application.properties  # Конфигурация базы данных и прочие настройки
```

#### Frontend
```
/src
  ├── components    # Переиспользуемые UI компоненты
  ├── pages         # Страницы приложения
  ├── hooks         # Кастомные хуки для бизнес-логики
  └── assets        # Медиа-файлы, используемые в клиентской части

/public
  └── статичные файлы (изображения, иконки)
```

## Разработка серверной части

### Установка и настройка

#### 1. Клонирование репозитория
```bash
git clone https://github.com/MrArtur0074/Team-Project-8
cd backend
```

#### 2. Установка зависимостей
Убедитесь, что у вас установлены следующие компоненты:
- Java 17 или выше
- Maven

```bash
mvn clean install
```

#### 3. Настройка подключения к базе данных
Откройте файл `application.properties` и настройте параметры подключения:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/anonimo
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

#### 4. Запуск приложения
```bash
mvn spring-boot:run
```
Сервер будет доступен по адресу: `http://localhost:8080`.

### Работа с API
Пример контроллера для получения списка пользователей:
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService userService;

    @GetMapping
    public List<User> getUsers(@RequestParam(required = false) String role, @RequestParam(required = false) String status) {
        return userService.getUsers(role, status);
    }
}
```

Пример сервиса:
```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;

    public List<User> getUsers(String role, String status) {
        if (role != null && status != null) {
            return userRepository.findByRoleAndStatus(role, status);
        }
        return userRepository.findAll();
    }
}
```

Пример репозитория:
```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByRoleAndStatus(String role, String status);
}
```

## Разработка клиентской части

### Установка и настройка

#### 1. Клонирование репозитория
```bash
git clone https://github.com/MrArtur0074/Team-Project-8
cd frontend
```

#### 2. Установка зависимостей
```bash
npm install
```

#### 3. Запуск приложения
```bash
npm run dev
```
Клиент будет доступен по адресу: `http://localhost:3000`.

### Работа с API
Пример запроса для получения списка пользователей:
```tsx
import axios from 'axios';

export const getUsers = async () => {
    const response = await axios.get('/api/users');
    return response.data;
};
```

Пример компонента:
```tsx
import React, { useEffect, useState } from 'react';
import { getUsers } from '../api/userService';

const UserList = () => {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        getUsers().then(setUsers);
    }, []);

    return (
        <div>
            <h2>Users</h2>
            <ul>
                {users.map(user => (
                    <li key={user.id}>{user.name}</li>
                ))}
            </ul>
        </div>
    );
};

export default UserList;
```

## Лучшие практики

- **Использование DTO**: Используйте DTO для обмена данными между сервером и клиентом.
- **Валидация данных**: На сервере используйте аннотации валидации (`@NotNull`, `@Size`).
- **Обработка ошибок**: Используйте `@ControllerAdvice` для централизованной обработки ошибок:

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse("Not Found", ex.getMessage());
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
}
```

- **Документация API**: Используйте Swagger или Spring Rest Docs для автоматической генерации документации.

## Заключение

Соблюдая рекомендации из этого руководства, вы сможете эффективно настроить среду разработки и следовать лучшим практикам при работе над проектом Anonimo. Разделение на серверную и клиентскую части упрощает масштабирование и поддержку приложения.

