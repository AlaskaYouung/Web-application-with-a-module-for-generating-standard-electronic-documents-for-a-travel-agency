# Веб-приложение для туристического агентства «NaviTravel»

Веб-приложение для автоматизации формирования типовых электронных документов (договор, ваучер, счет) в туристическом агентстве. Разработано в рамках выпускной квалификационной работы.

## Описание проекта

Данный проект разработан для автоматизации документооборота в туристическом агентстве. Модуль позволяет менеджерам быстро формировать пакеты электронных документов, сокращая время обработки заказов и исключая ошибки ручного ввода.

**Основные функции:**
- Добавление и управление клиентами.
- Добавление и управление турами.
- Оформление заказов с автоматической генерацией PDF-документов (договор, ваучер, счет).
- Централизованное хранение и просмотр документов.

## Используемые технологии
- **Backend:** Python 3.9+, Flask 2.0+
- **База данных:** MySQL 8.0+
- **ORM:** SQLAlchemy
- **PDF-генерация:** ReportLab
- **Frontend:** HTML5, CSS3, Jinja2
- **Среда разработки:** Open Server, VS Code

## Прикрепленные файлы
- **Документ Word** хранит в себе информацию об актуальности работы, анализ бизнес-процессов, выбор платформы, разработка проекта, анализ экономической эффективности.
- **Презентация** содержит краткое описание работы.
- **ZIP-файл** хранит все файлы разработки веб-приложения
- **Текстовый документ** содержит SQL код и информацию о запуске самого приложения

## Демонстрация работы

### Главная страница
На главной странице представлены основные разделы системы.

(<img width="972" height="448" alt="image" src="https://github.com/user-attachments/assets/0174aa74-a3d5-4d57-849b-b22607890aae" />)

### Управление клиентами
Форма добавления нового клиента и таблица со списком всех клиентов.

(<img width="955" height="108" alt="image" src="https://github.com/user-attachments/assets/f07bae25-6d07-41f2-99bd-7900309b2822" />)
(<img width="955" height="467" alt="image" src="https://github.com/user-attachments/assets/4a72cd62-7c51-474c-8324-be76e5cde330" />)
(<img width="953" height="129" alt="image" src="https://github.com/user-attachments/assets/950435d8-8fc1-4c66-9a32-34a1c4cc7b5d" />)

### Управление турами
Форма добавления нового тура и таблица со списком всех туров.

(<img width="955" height="108" alt="image" src="https://github.com/user-attachments/assets/4d7c81b7-1a35-4f49-8e61-9e90c22a75f8" />)
(<img width="949" height="424" alt="image" src="https://github.com/user-attachments/assets/85178c81-078e-40ce-8d43-9d575419453d" />)
(<img width="941" height="391" alt="image" src="https://github.com/user-attachments/assets/8787d12f-c05d-45ff-96ec-1def641fd0bc" />)

### Оформление заказа
Выбор клиента и тура из выпадающих списков, автоматический расчёт стоимости.

(<img width="999" height="472" alt="image" src="https://github.com/user-attachments/assets/1abe69fa-b72a-4d12-9c01-0ca645f70e7c" />)

### Сформированные документы
После оформления заказа система автоматически генерирует три документа в формате PDF.

(<img width="964" height="461" alt="image" src="https://github.com/user-attachments/assets/0d495522-a625-4193-a93f-0829d86e965f" />)

| Договор | Ваучер | Счёт |
|---------|--------|------|
| (<img width="765" height="681" alt="image" src="https://github.com/user-attachments/assets/485ed017-e6a3-41d3-9d15-2111ba498e1e" />) (<img width="797" height="258" alt="image" src="https://github.com/user-attachments/assets/b192ed3f-88d3-44cf-b69a-ffccdec3e048" />)| (<img width="669" height="344" alt="image" src="https://github.com/user-attachments/assets/771d8d52-1f84-48d1-820f-402277e36809" />) | (<img width="698" height="625" alt="image" src="https://github.com/user-attachments/assets/494e1669-0500-44a0-837a-943fed3a5c21" />) |

### Просмотр документов
Все сформированные документы доступны для просмотра и скачивания в разделе «Документы».

(<img width="995" height="498" alt="image" src="https://github.com/user-attachments/assets/6f88c242-f2b5-4c54-9f82-44b9084d3e90" />)
