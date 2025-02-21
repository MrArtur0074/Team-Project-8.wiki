
## 1. Введение

Это руководство предназначено для разработчиков, которые хотят настроить платформу **Anonimo** в локальной среде. В нем описаны все шаги для настройки серверной и клиентской части приложения, а также интеграции с базой данных.

## 2. Предварительные требования

Перед началом установки убедитесь, что у вас установлены следующие компоненты:

- **Java** (версия 11 или выше) — для серверной части.
- **Node.js** (версия 14.x или выше) — для фронтенд-части.
- **Maven** (версия 3.x) — для сборки серверного приложения.
- **PostgreSQL** или **MongoDB** — для работы с базой данных.
- **Docker** (опционально) — для контейнеризации проекта.
- **Git** — для клонирования репозитория.

### 2.1. Установка Java

Убедитесь, что у вас установлена **Java 11** или выше. Для этого выполните команду:

```bash
java -version
```
Если Java не установлена, скачайте и установите её с официального сайта [(https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) или используйте пакетный менеджер (например, Homebrew или apt).

### 2.2. Установка Node.js

Для установки Node.js используйте [(https://nodejs.org/)](https://nodejs.org/). Убедитесь, что версия Node.js соответствует требованиям:

```bash
node -v
```

### 2.3. Установка PostgreSQL / MongoDB

**PostgreSQL:**
Установите PostgreSQL с [(https://www.postgresql.org/download/)](https://www.postgresql.org/download/).
После установки создайте базу данных:

```bash
psql -U postgres -c "CREATE DATABASE anonimo_db;"
```

**MongoDB (по желанию):**
Установите MongoDB с [(https://www.mongodb.com/try/download/community)](https://www.mongodb.com/try/download/community).
После установки запустите MongoDB:

```bash
mongod --dbpath /path/to/data
```

## 3. Клонирование репозитория

Клонируйте репозиторий проекта Anonimo:

```bash
git clone https://github.com/MrArtur0074/Team-Project-8
cd anonimo
```

## 4. Настройка серверной части

### 4.1. Установка зависимостей

Перейдите в каталог серверной части проекта и установите все необходимые зависимости с помощью Maven:

```bash
cd backend
mvn clean install
```

### 4.2. Настройка базы данных

Откройте файл `application.properties` (или `application.yml`) в каталоге `backend/src/main/resources` и настройте параметры подключения к базе данных:

**Для PostgreSQL:**
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/anonimo_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver
```

**Для MongoDB:**
```properties
spring.data.mongodb.uri=mongodb://localhost:27017/anonimo_db
```

### 4.3. Запуск серверной части

Запустите серверное приложение с помощью Maven:

```bash
mvn spring-boot:run
```
Сервер будет доступен по адресу `http://localhost:8080/`.

## 5. Настройка фронтенд-части

### 5.1. Установка зависимостей

Перейдите в каталог фронтенд-части и установите все зависимости с помощью npm:

```bash
cd frontend
npm install
```

### 5.2. Настройка API

Настройте URL для подключения к серверу в файле конфигурации фронтенда (например, в `src/config/api.js`):

```javascript
const API_URL = "http://localhost:8080/api";
```

### 5.3. Запуск фронтенда

Запустите фронтенд-приложение с помощью Vite:

```bash
npm run dev
```
Теперь фронтенд будет доступен по адресу `http://localhost:3000/`.

## 6. Запуск с использованием Docker (опционально)

Если вы хотите использовать контейнеризацию с Docker, выполните следующие шаги.

### 6.1. Создание Docker образов

Для серверной части:

```bash
docker build -t anonimo-backend ./backend
```

Для фронтенда:

```bash
docker build -t anonimo-frontend ./frontend
```

### 6.2. Запуск контейнеров

Используйте Docker Compose для запуска всех контейнеров. Создайте файл `docker-compose.yml` в корне проекта с такой конфигурацией:

```yaml
version: "3.8"
services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/anonimo_db
      - SPRING_DATASOURCE_USERNAME=your_username
      - SPRING_DATASOURCE_PASSWORD=your_password
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
```

Запустите контейнеры с помощью команды:

```bash
docker-compose up
```

## 7. Тестирование установки

После завершения установки и запуска серверной и фронтенд-части откройте браузер и перейдите по следующим адресам для проверки:

- **Сервер:** `http://localhost:8080/`
- **Фронтенд:** `http://localhost:3000/`

Проверьте, что все функциональные компоненты, такие как создание опросов, чаты и аналитика, работают корректно.

## 8. Частые проблемы и их решения

### Проблема: Не удается подключиться к базе данных
- Убедитесь, что база данных запущена и правильно настроена в `application.properties`.
- Проверьте, что указаны правильные параметры для подключения (URL, имя пользователя, пароль).

### Проблема: Сервер не запускается
- Проверьте логи сервера, чтобы увидеть, что именно вызывает ошибку.
- Убедитесь, что все зависимости установлены правильно, и в проекте нет ошибок компиляции.

### Проблема: Фронтенд не может подключиться к серверу
- Убедитесь, что сервер работает на порту `8080`.
- Проверьте настройки API в фронтенде (например, правильный URL для серверных запросов).

## 9. Заключение

Теперь **Anonimo** настроен и готов к использованию в вашей локальной среде. Следуйте приведенным инструкциям для разработки и тестирования, а также для интеграции с базой данных и другими компонентами системы. Если у вас возникнут дополнительные вопросы, ознакомьтесь с [[Документацией по API](https://github.com/MrArtur0074/Team-Project-8/wiki/_new#)] или обратитесь за помощью к разработчикам проекта.