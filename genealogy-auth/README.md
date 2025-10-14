🔐 genealogy-auth — сервис аутентификации и авторизации  
🎯 Назначение  

Отвечает за:  
- регистрацию и вход пользователей,
- выдачу и обновление JWT-токенов,
- управление ролями,
- интеграцию с другими сервисами через REST + токены.

⚙️ Технологии
- Spring Boot 3.3+
- Spring Security 6+
- Spring Data JPA
- PostgreSQL
- JWT (jjwt или java-jwt)
- Lombok
- MapStruct (для DTO)
- Validation API
- Testcontainers / JUnit 5 (в тестах)
- Gradle (Kotlin DSL или Groovy — по желанию)


📂 Структура модуля

genealogy-auth/  
  ├── build.gradle  
  ├── src/  
  │   ├── main/  
  │   │   ├── java/com/genealogy/auth/  
  │   │   │   ├── config/  
  │   │   │   ├── controller/  
  │   │   │   ├── dto/  
  │   │   │   ├── entity/  
  │   │   │   ├── repository/  
  │   │   │   ├── security/  
  │   │   │   ├── service/  
  │   │   │   └── GenealogyAuthApplication.java  
  │   │   └── resources/  
  │   │       ├── application.yml  
  │   │       └── schema.sql / data.sql (опционально)  
  │   └── test/  
  │       └── java/com/genealogy/auth/  
  └── Dockerfile  

🧩 Основные компоненты
**AuthController** `/api/v1/auth` — регистрация, логин, refresh  
**User / Role**	 JPA-сущности для таблиц users, roles  
**AuthService**	Логика входа/регистрации  
**JwtTokenProvider**	Генерация и валидация JWT  
**JwtAuthenticationFilter**	Перехват запросов и проверка токена  
**SecurityConfig**	Конфигурация Spring Security  
**UserRepository, RoleRepository**	Доступ к БД  
**RefreshTokenService**	Работа с обновлением токенов (опционально)  

🗄️ PostgreSQL

Таблицы:  
users (id, username, email, password, enabled, role_id, created_at)  
roles (id, name)  
refresh_tokens (id, user_id, token, expiry_date) — если используем refresh-токены.  

🚀 REST API (черновик)

Метод	URL	Назначение
POST /api/v1/auth/register	Регистрация  
POST /api/v1/auth/login	Логин, получение JWT  
POST /api/v1/auth/refresh	Обновление токена  
GET /api/v1/auth/me	Проверка текущего пользователя  