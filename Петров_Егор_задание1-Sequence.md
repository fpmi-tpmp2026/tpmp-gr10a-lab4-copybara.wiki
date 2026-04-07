
<img width="631" height="961" alt="Global companies-Sequence Diagram(login) drawio" src="https://github.com/user-attachments/assets/d1abbf26-7902-402a-8c95-678cc45a2cf4" />


## Диаграмма последовательности для аутентификации («Вход в систему»)

### Назначение
Диаграмма показывает временной порядок взаимодействия объектов при входе пользователя в систему.

### Участники

| Участник | Тип | Роль |
|----------|-----|------|
| `:User` | Actor | Пользователь, инициирует вход |
| `:AuthService` | Control | Сервис аутентификации |
| `:DatabaseService` | Control | Сервис работы с БД |
| `:Database` | Entity | База данных SQLite |

### Основные потоки

| Блок | Условие | Действия |
|------|---------|----------|
| **loop** | `[login!=valid||pass!=valid]` | Повтор при неверном формате |
| **loop** | `[login not in DB]` | Повтор при отсутствии логина |
| **loop** | `[попыток осталось>0]` | Повтор при неверном пароле |
| **alt** | `[пароль не верный]` | incrementAttempts() → возврат ошибки |
| **alt** | `[пароль верный]` | resetAttempts() → возврат успеха |

### Последовательность вызовов

1. `authentificate(login, pass)` — инициализация входа
2. `validateFormat(login, pass)` — проверка формата
3. `executeQuery(sql)` — запрос к БД
4. `SQL SELECT` — выполнение SQL
5. `ResultSet` — получение данных
6. `сравнение пароля` — проверка соответствия
7. `incrementAttempts()` / `resetAttempts()` — управление счётчиком
8. `Возврат ошибки/успеха` — результат аутентификации

### Результат
- **Успех** — пользователь аутентифицирован, счётчик сброшен
- **Неуспех** — ошибка входа, счётчик увеличен (блокировка после 3 попыток)

<img width="571" height="911" alt="Global companies-Sequence Diagram(CRUD) drawio" src="https://github.com/user-attachments/assets/8485038f-58cf-4fcb-a03e-4ad6dac31acf" />

## Диаграмма последовательности для CRUD компании

### Назначение
Диаграмма показывает временной порядок взаимодействия объектов при выполнении операций CRUD (Create, Read, Update, Delete) над международными компаниями.

### Участники

| Участник | Тип | Роль |
|----------|-----|------|
| `:User` | Actor | Администратор, инициирует операции |
| `:InternationalCompany` | Control | Объект компании (бизнес-логика) |
| `:DatabaseService` | Control | Сервис работы с БД |
| `:Database` | Entity | База данных SQLite |

### Операции

| Операция | Блок | Действия |
|----------|------|----------|
| **CREATE** | alt [CREATE] | create() → validate() → isNameUnique() → executeQuery() → SQL SELECT → ResultSet → executeUpdate() → SQL INSERT → сообщение об успехе/ошибке |
| **READ** | alt [READ] | read() → executeQuery() → SQL SELECT → ResultSet → возврат данных |
| **UPDATE** | alt [UPDATE] | update() → validate() → executeUpdate() → SQL UPDATE → сообщение об успехе/ошибке |
| **DELETE** | alt [DELETE] | delete() → executeUpdate() → SQL DELETE → сообщение об успехе |

### Альтернативные потоки

| Условие | Действие |
|---------|----------|
| `[not valid]` | Сообщение об ошибке валидации |
| `[not unique]` | Сообщение об ошибке уникальности названия |

### Результат
- **Успех** — компания создана/прочитана/обновлена/удалена, данные сохранены в БД
- **Ошибка** — нарушение валидации или уникальности названия