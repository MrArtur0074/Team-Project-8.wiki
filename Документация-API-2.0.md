## 26.02.2025

```bash
anonimo/
└── src/main/java/com/anonimo/
    ├── controller/        
    │   ├── AuthController.java
    │   ├── UserController.java
    │   ├── ManagerController.java
    │   ├── SurveyController.java
    │   └── ChatController.java
    ├── model/             
    │   ├── User.java
    │   ├── Manager.java
    │   ├── Survey.java
    │   ├── Chat.java
    │   └── Response.java
    ├── repository/         
    │   ├── UserRepository.java
    │   ├── ManagerRepository.java
    │   ├── SurveyRepository.java
    │   ├── ChatRepository.java
    │   └── ResponseRepository.java
    ├── service/            
    │   ├── UserService.java
    │   ├── ManagerService.java
    │   ├── SurveyService.java
    │   ├── ChatService.java
    │   └── AIService.java  
    ├── security/           
    │   ├── JWTAuthFilter.java
    │   ├── JWTUtil.java
    │   └── SecurityConfig.java
    ├── dto/                
    │   ├── UserDTO.java
    │   ├── LoginDTO.java
    │   ├── SurveyDTO.java
    │   └── ChatDTO.java
    └── exception/         
        ├── CustomException.java
        └── ErrorResponse.java
└── resources/
    ├── application.properties
    └── static/
        └── index.html
├── pom.xml
└── README.md
```

## API эндпоинты

### Аутентификация и регистрация пользователей
```
POST /auth/register  - Регистрация нового пользователя
POST /auth/login     - Вход пользователя, возвращает JWT токен
GET  /auth/refresh   - Обновление JWT токена
```

### Управление профилями пользователей
```
GET    /users/{id}   - Получение профиля пользователя
PUT    /users/{id}   - Обновление профиля пользователя
DELETE /users/{id}   - Удаление профиля пользователя
```

### Управление опросниками (для менеджеров)
```
POST   /surveys       - Создание нового опросника
GET    /surveys       - Список всех опросников
GET    /surveys/{id}  - Получение конкретного опросника
PUT    /surveys/{id}  - Обновление опросника
DELETE /surveys/{id}  - Удаление опросника
```

### Прохождение опросников (для пользователей)
```
GET  /surveys/{id}/questions  - Получение вопросов опросника
POST /surveys/{id}/submit     - Отправка ответов на опросник
```

### Чаты
```
POST /chats                  - Создание нового чата (для менеджеров)
GET  /chats/{chatId}/messages - Получение сообщений в чате
POST /chats/{chatId}/messages - Отправка сообщения в чат
```

### Анализ данных (искусственный интеллект)
```
POST /ai/analyze    - Отправка данных для анализа и получения решения
GET  /ai/results/{id} - Получение результатов анализа
```
