# Кристина Шишигина

**Начинающий системный аналитик с опытом разработки в Яндекс Музыке**

Анализирую предметную область, формализую требования и проектирую информационные системы. Могу описать пользовательский сценарий, модель данных и взаимодействие компонентов, подготовить документацию и проверить поведение API.

Мой практический опыт — пять месяцев стажировки в Яндекс Музыке, дипломная АИС «Аура» и учебные проекты. Техническая подготовка помогает учитывать ограничения реализации и обсуждать решения с разработчиками.

[Портфолио с документами и схемами][portfolio] · [Презентация портфолио][presentation] · [Личный сайт][website] · [Telegram][telegram]

## Что я умею и как выглядит результат

| Задача | Что я делаю | Результат и пример |
| --- | --- | --- |
| Разобраться в задаче | Исследую предметную область, определяю участников, границы системы и бизнес-правила | Описание AS-IS / TO-BE, роли и ограничения — [процессы «Ауры»][aura-processes] |
| Сформулировать требования | Описываю функциональные и нефункциональные требования, приоритеты и условия проверки | ТЗ, спецификация требований — [BeautyApp][beauty-docs] |
| Описать сценарии и устройство системы | Использую Use Cases, BPMN, UML, C4, IDEF0 и ER-модели; прорабатываю основные и альтернативные сценарии | Диаграммы процессов, вариантов использования, последовательностей и архитектуры — [сборник схем в портфолио][portfolio] |
| Спроектировать данные | Определяю сущности, связи, ключи и ограничения; строю концептуальную, логическую и физическую модели; пишу SQL с JOIN | ER-модели и SQL-схема — [RentalBike][rental-model]; [запросы в коде][rental-sql] |
| Проработать API и интеграции | Описываю HTTP-методы, параметры, JSON-запросы и ответы, коды ошибок; использую Postman и Swagger/OpenAPI | Методы и модели обмена данными — [серверная часть «Ауры»][aura-backend] |
| Проверить реализацию | Проверяю HTTP-коды, поля ответов, JSON Schema, успешные и ошибочные сценарии; работаю с API- и UI-тестами | Автотесты на RestAssured и JUnit 5 — [пример проверок API][api-tests]; Selenium и отчёты Allure — [проект по тестированию][testing] |
| Подготовить документацию | Описываю функции, порядок работы, условия эксплуатации и проверки системы | ТЗ, программа и методика испытаний, руководства оператора и администратора — [комплект «АИС Продажи» в портфолио][portfolio] |

## Проекты и примеры работ

### АИС «Аура» — от требований до работающих компонентов

Дипломный проект системы персонализированного подбора косметических продуктов: мобильное приложение, серверная часть, веб-интерфейс администрирования и RAG-чат.

**Мой вклад:** исследовала предметную область, сформировала требования, описала процессы и пользовательские сценарии, спроектировала модели данных и логику рекомендаций, реализовала компоненты системы.

- Подготовила спецификацию функциональных и нефункциональных требований, бизнес-правила и модели процессов.
- Спроектировала концептуальную, логическую и физическую модели данных; реляционная часть включает 47 таблиц PostgreSQL.
- Проработала REST API, форматы обмена данными и взаимодействие приложения, сервера и AI-сервиса.
- Работала с асинхронной обработкой запросов, векторным поиском в Weaviate и RAG.
- Подготовила проверки API-контрактов и бизнес-логики, документацию и демонстрацию приложения.

[Код, ВКР и демонстрация][aura] · [Спецификация требований][aura-requirements] · [Процессы и сценарии][aura-processes] · [Модели данных][aura-model] · [Бизнес-правила][aura-rules] · [Тесты API-контрактов][aura-tests]

<details>
<summary>Посмотреть пример ER-модели</summary>

Концептуальная модель «Ауры»: сущности предметной области и связи между ними. В [описании модели данных][aura-model] показан переход к структуре хранения в PostgreSQL.

[![Концептуальная ER-модель АИС Аура][er-preview]][er-preview]

</details>

<details>
<summary>Посмотреть пример диаграммы последовательности</summary>

Проектная схема получения рекомендации: участники, запросы между компонентами, расчёт результата и ответ клиенту. [Другие сценарии и схемы][aura-processes].

[![Проектная UML-диаграмма последовательности подбора в АИС Аура][sequence-preview]][sequence-preview]

</details>

### BeautyApp — требования к мобильному приложению

Учебный проект приложения для подбора косметического ухода. Подготовила техническое задание, спецификацию требований и пояснительную записку. Реализовала регистрацию, авторизацию и пользовательские экраны приложения.

**Что можно посмотреть:** назначение и границы продукта, требования к функциям и данным, документацию, код и демонстрацию.

[Проект и демонстрация][beauty] · [Техническое задание][beauty-tz] · [Спецификация требований][beauty-spec]

### RentalBike — проектирование реляционной БД и SQL

Учебная система учёта клиентов, велосипедов, бронирований и аренды. Спроектировала три уровня модели БД, реализовала SQL-схему с ключами и ограничениями и запросы с JOIN и LEFT JOIN. Проработала роли администратора, менеджера и клиента.

**Что можно посмотреть:** схемы БД, DDL, SQL-запросы, интерфейсы и пояснительную записку. В этом проекте использовала **MySQL и JDBC**.

[Модели БД и SQL-схема][rental-model] · [SQL-запросы в реализации][rental-sql] · [Проект][rental]

### Testing-CourseProject — проверка API и пользовательских сценариев

Учебный проект по автоматизированному тестированию. Написала проверки REST API на Java с RestAssured и JUnit 5: GET, POST, PUT, PATCH и DELETE, HTTP-коды, поля ответов и JSON Schema. Проверяла успешные и ошибочные сценарии регистрации и входа. Для UI использовала Selenium, для отчётов — Allure.

[Проект и пример отчёта][testing] · [Проверки API][api-tests] · [JSON Schema][json-schemas]

## Опыт и взаимодействие с командой

**Яндекс Музыка · Стажёр-разработчик · сентябрь 2025 — январь 2026**

- Прорабатывала условия показа и поведение экрана ошибки при нехватке памяти, учитывала ограничения ОС и реализовала пользовательскую функцию.
- Спроектировала разметку аналитических событий для отслеживания показа экрана и действий пользователей.
- Анализировала сценарии авторизации и состояния сети, участвовала в переносе логики управления профилем в общий модуль приложения и SDK.

**«Карьерные карты» · командный университетский проект**

Участвовала во встречах с заказчиком — Центром карьеры Московского Политеха. Подготовила презентации проекта и представляла его на карьерных марафонах и днях открытых дверей. Этот опыт помогает мне структурировать информацию и объяснять проект разной аудитории.

## Инструменты и технологии

`SQL` · `PostgreSQL` · `MySQL` · `BPMN` · `UML` · `C4` · `IDEF0` · `ERD` · `PlantUML` · `Draw.io` · `REST API` · `HTTP/HTTPS` · `JSON` · `Postman` · `Swagger/OpenAPI` · `Git` · `Jira` · `Figma` · `Python` · `Kotlin` · `Java` · `RestAssured` · `JUnit 5` · `Selenium` · `Allure`

## Образование

**Московский политехнический университет**

- Бакалавриат — Прикладная информатика, корпоративные информационные системы, 2026.
- Магистратура — Прикладная математика и информатика, системная аналитика больших данных; обучение продолжается, планируемое окончание — 2028.
- Английский — B2.

## Контакты

[Telegram @krishigina][telegram] · [krishigina@yandex.ru](mailto:krishigina@yandex.ru) · [Портфолио][portfolio]

[portfolio]: https://disk.yandex.ru/d/VklDQSwuq2aAjw
[presentation]: https://disk.yandex.ru/i/L_oW8ohKhV0dpA
[website]: https://kristina-shishigina.ru/
[telegram]: https://t.me/krishigina
[aura]: https://github.com/Krishigina/Aura
[aura-backend]: https://github.com/Krishigina/Aura/tree/master/backend
[aura-tests]: https://github.com/Krishigina/Aura/blob/master/backend/tests/test_route_contracts.py
[aura-requirements]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/requirements.pdf
[aura-processes]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/processes.md
[aura-model]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/data-model.md
[aura-rules]: https://github.com/KristinaShishigina00/Aura/blob/master/docs/analysis/business-rules.md
[er-preview]: https://raw.githubusercontent.com/KristinaShishigina00/Aura/master/docs/analysis/images/conceptual-model.png
[sequence-preview]: https://raw.githubusercontent.com/KristinaShishigina00/Aura/master/docs/analysis/images/matching-sequence.png
[beauty]: https://github.com/Krishigina/BeautyApp
[beauty-docs]: https://github.com/Krishigina/BeautyApp#documentation
[beauty-tz]: https://github.com/user-attachments/files/18465656/default.pdf
[beauty-spec]: https://github.com/user-attachments/files/18465655/default.pdf
[rental]: https://github.com/Krishigina/RentalBike
[rental-model]: https://github.com/Krishigina/RentalBike#database-model
[rental-sql]: https://github.com/Krishigina/RentalBike/blob/master/src/main/java/com/example/rentalbike/DataBaseHandler.java
[testing]: https://github.com/Krishigina/Testing-CourseProject
[api-tests]: https://github.com/Krishigina/Testing-CourseProject/blob/master/src/test/java/task5/tests/ReqresInAPITests.java
[json-schemas]: https://github.com/Krishigina/Testing-CourseProject/tree/master/src/test/resources/jsonSchemas
