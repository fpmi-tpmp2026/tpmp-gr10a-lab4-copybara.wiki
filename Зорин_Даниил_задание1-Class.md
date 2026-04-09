<img width="871" alt="3 1 - классы вход (инд)" src="https://github.com/user-attachments/assets/31f0fc99-ca21-46bf-b3f4-0452eb4b32b2" />

## Диаграмма класса(вход)

### Назначение
Диаграмма описывает структуру классов, отвечающих за аутентификацию и управление пользователями.

### Классы

| Класс | Описание | Атрибуты | Методы |
|-------|----------|----------|--------|
| **User** | Пользователь системы | login, email, server | reset_password(), authorize(), quit(), makeRequest() |
| **Administrator** | Администратор (наследует User) | accessLevel | makeRequest() |
| **Client** | Клиент (наследует User) | — | makeRequest() |
| **Server** | Сервер аутентификации | userDB | processRequest(), authorization() |
| **UserManager** | Управление пользователями | users, userDB | createUser(), getUser(), changeUserPassword() и др. |

### Связи

| Связь | Тип | Описание |
|-------|-----|----------|
| Administrator → User | Наследование | Администратор наследует свойства пользователя |
| Client → User | Наследование | Клиент наследует свойства пользователя |
| User → Server | Ассоциация (1 → *) | Пользователь обращается к серверу |
| UserManager → User | Ассоциация (1 → *) | UserManager управляет пользователями |

<img width="771" alt="3 2 - классы CRUD (инд)" src="https://github.com/user-attachments/assets/423cad26-664f-4f1a-a180-6e0de0367df6" />

## диаграмма класса(CRUD)

### Назначение
Диаграмма описывает структуру классов для выполнения операций Create, Read, Update, Delete над сущностями «Рабочий» и «Департамент».

### Классы

| Класс | Описание | Атрибуты | Методы |
|-------|----------|----------|--------|
| **Worker** | Сущность «Рабочий» | id, surname, name, father, adress, nation, date, tabelNum, education, yearEmploy, salary, department_id | — |
| **Department** | Сущность «Департамент» | id, dep_name, dep_desc | — |
| **User** | Пользователь (интерфейс) | dbManager | create(), read(), update(), delete() |
| **Administrator** | Администратор (наследует User) | — | CRUD методы |
| **Client** | Клиент (наследует User) | — | CRUD методы |
| **DataBaseManager** | Управление БД | db | create(), read(), update(), delete() |

### Связи

| Связь | Тип | Множественность | Описание |
|-------|-----|-----------------|----------|
| Worker → Department | Ассоциация | * → 1 | Много рабочих в одном департаменте |
| User → DataBaseManager | Ассоциация | 1 → * | Пользователь управляет БД |
| Administrator → User | Наследование | — | Администратор наследует User |
| Client → User | Наследование | — | Клиент наследует User |