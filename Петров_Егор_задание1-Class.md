<img width="100%" alt="Global companies-Class Diagram(Authentification) drawio" src="https://github.com/user-attachments/assets/d4da9a23-047f-4be0-9c7f-50b6f9561aac" />

## Диаграмма классов для аутентификации («Вход в систему»)

### Назначение
Диаграмма описывает классы, отвечающие за процесс входа пользователя в систему.

### Классы

| Класс | Описание | Атрибуты | Методы |
|-------|----------|----------|--------|
| **User** | Данные пользователя | id, login, passwordHash, role, fullName | login(), logout(), getRole() |
| **AuthService** | Сервис аутентификации | failedAttempts, maxAttempts | authenticate(), validateFormat(), incrementAttempts(), resetAttempts() |
| **DatabaseService** | Работа с БД | connection, config | connect(), disconnect(), executeQuery(), executeUpdate() |

### Связи

| Связь | Тип | Описание |
|-------|-----|----------|
| AuthService → DatabaseService | Зависимость | AuthService обращается к DatabaseService для выполнения SQL-запросов |
| DatabaseService → User | Зависимость | DatabaseService работает с таблицей users в базе данных |

### Как работает аутентификация

1. Пользователь вводит логин и пароль
2. AuthService проверяет формат данных
3. AuthService через DatabaseService выполняет запрос к БД
4. DatabaseService возвращает данные пользователя
5. AuthService сверяет пароль и управляет счётчиком попыток

<img width="100%" alt="Global companies-Class Diagram(CRUD) drawio" src="https://github.com/user-attachments/assets/93e3d103-6e4f-4c13-947e-9feafbc9fce2" />

## Диаграмма классов для CRUD операций

### Назначение
Диаграмма описывает классы, отвечающие за управление компаниями (создание, чтение, обновление, удаление).

### Классы

| Класс | Описание | Атрибуты | Методы |
|-------|----------|----------|--------|
| **User** | Пользователь системы | id, login, role, fullName | login(), logout(), getRole() |
| **InternationalCompany** | Международная компания | id, name, website, mainAdress, marketDuration, employeesount, europeBranches, categiryId | create(), read(), update(), delete(), getAll() |
| **Adress** | Адрес компании | postalСode, country, region, district, city, street, house, apartment | validate(), getPostalCode(), getCountry(), ... |
| **Category** | Категория компании | id, catName, catDescription | create(), read(), update(), delete() |
| **DatabaseService** | Работа с БД | connection, config | connect(), disconnect(), executeQuery(), executeUpdate() |
| **CompanyStatistics** | Статистика | totalCompanies, avgEmployees, maxEmployees, minEmployees | calculateStats(), getCompaniesByYear(), getCompaniesByEmployees() |

### Связи

| Связь | Тип | Множественность | Описание |
|-------|-----|-----------------|----------|
| User → InternationalCompany | Ассоциация | 1 → * | Один пользователь управляет многими компаниями |
| InternationalCompany → Adress | Композиция | 1 → 1 | Адрес является частью компании |
| InternationalCompany → Category | Агрегация | * → 1 | Много компаний принадлежат одной категории |
| DatabaseService → InternationalCompany | Зависимость | — | Выполнение SQL-запросов к таблице companies |
| DatabaseService → Category | Зависимость | — | Выполнение SQL-запросов к таблице categories |
| CompanyStatistics → DatabaseService | Зависимость | — | Получение данных для расчёта статистики |

### Как работает CRUD

1. **CREATE**: User → InternationalCompany.create() → DatabaseService.executeUpdate()
2. **READ**: User → InternationalCompany.read() → DatabaseService.executeQuery()
3. **UPDATE**: User → InternationalCompany.update() → DatabaseService.executeUpdate()
4. **DELETE**: User → InternationalCompany.delete() → DatabaseService.executeUpdate()
5. **STATS**: CompanyStatistics.getCompaniesByYear() → DatabaseService.executeQuery()