# Домашнее задание №2. DevTools для тестировщика

**Студент:** Арина Перфильева  
**Группа:** РПО1  
**Дисциплина:** Поддержка и тестирование программных модулей  
**Тренажёр:** [devtools.qa.studio](https://devtools.qa.studio/)  
**Дата:** 9 декабря 2026

---

## Задание

1. Изучить DevTools для тестировщика: https://devtools.qa.studio/
2. Пройти все 15 заданий тренажёра.
3. При необходимости использовать теорию: https://buildin.ai/qa-studio/share/97f98773-be36-494a-9324-845763f11ae1
4. По каждому заданию предоставить скриншот с правильным ответом и местом обнаружения результата в DevTools (выделено красным).

---

## Результаты выполнения заданий

### Задание 1. Метод запроса

**Ответ:** Есть баг

**Фактический результат:** Ожидался POST, в фактическом запросе указан PUT.

**Где смотреть:** Network → Headers → General → Request Method

**Скриншот 1.1 — Результат в тренажёре**

![Результат задания 1 в тренажёре](photos/homework_02_01_result.png)

**Скриншот 1.2 — Обнаружение в DevTools**

![Request Method в DevTools](photos/homework_02_01_devtools.png)

---

### Задание 2. Статус ответа

**Ответ:** Да, корректно

**Фактический результат:** Сервер вернул 201 Created, как требует условие.

**Где смотреть:** Network → Headers → General → Status Code

**Скриншот 2.1 — Результат в тренажёре**

![Результат задания 2 в тренажёре](photos/homework_02_02_result.png)

**Скриншот 2.2 — Обнаружение в DevTools**

![Status Code в DevTools](photos/homework_02_02_devtools.png)

---

### Задание 3. JSON в запросе

**Ответ:** Есть баг

**Фактический результат:** Введено Ivan. Вместо JSON с полем `name` отправлен пустой объект `{}`.

**Где смотреть:** Network → Payload → Request payload

**Скриншот 3.1 — Результат в тренажёре**

![Результат задания 3 в тренажёре](photos/homework_02_03_result.png)

**Скриншот 3.2 — Обнаружение в DevTools**

![Request payload в DevTools](photos/homework_02_03_devtools.png)

---

### Задание 4. JSON в ответе

**Ответ:** Да, корректно

**Фактический результат:** Тело ответа содержит `{"qa_studio_student":false}`. Поле и его логическое значение совпадают с условием.

**Где смотреть:** Network → Response

**Скриншот 4.1 — Результат в тренажёре**

![Результат задания 4 в тренажёре](photos/homework_02_04_result.png)

**Скриншот 4.2 — Обнаружение в DevTools**

![Response в DevTools](photos/homework_02_04_devtools.png)

---

### Задание 5. Cookie

**Ответ:** Да, корректно

**Фактический результат:** Ответ установил `devtools_session_id` с `HttpOnly`, `Secure` и `Max-Age=31536000` (365 дней). Значение cookie скрыто.

**Где смотреть:** Network → Headers → Response Headers → Set-Cookie

**Скриншот 5.1 — Результат в тренажёре**

![Результат задания 5 в тренажёре](photos/homework_02_05_result.png)

**Скриншот 5.2 — Обнаружение в DevTools**

![Set-Cookie в DevTools](photos/homework_02_05_devtools.png)

---

### Задание 6. Заголовки запроса

**Ответ:** Есть баг

**Фактический результат:** В заголовках запроса нет `X-User-Id`.

**Где смотреть:** Network → Headers → Request headers

**Скриншот 6.1 — Результат в тренажёре**

![Результат задания 6 в тренажёре](photos/homework_02_06_result.png)

**Скриншот 6.2 — Обнаружение в DevTools**

![Request headers в DevTools](photos/homework_02_06_devtools.png)

---

### Задание 7. Заголовки ответа

**Ответ:** Есть баг

**Фактический результат:** В Response headers заголовка `X-Request-Id` нет. При этом он есть в Request headers.

**Где смотреть:** Network → Headers → Response headers и Request headers

**Скриншот 7.1 — Результат в тренажёре**

![Результат задания 7 в тренажёре](photos/homework_02_07_result.png)

**Скриншот 7.2 — Обнаружение в DevTools**

![Response headers в DevTools](photos/homework_02_07_devtools.png)

---

### Задание 8. Query-параметры

**Ответ:** Есть баг

**Фактический результат:** Параметр `section` отсутствует в URL. Значение `"3"` отправлено в JSON-теле запроса.

**Где смотреть:** Network → Payload → Request payload

**Скриншот 8.1 — Результат в тренажёре**

![Результат задания 8 в тренажёре](photos/homework_02_08_result.png)

**Скриншот 8.2 — Обнаружение в DevTools**

![Request payload в DevTools](photos/homework_02_08_devtools.png)

---

### Задание 9. Local storage

**Ответ:** Есть баг

**Фактический результат:** Введено Ivan. Local storage содержит `address = Ivan`, а `getItem("name")` возвращает `null`.

**Где смотреть:** Console → чтение ключей `name` и `address` из `localStorage`

**Скриншот 9.1 — Результат в тренажёре**

![Результат задания 9 в тренажёре](photos/homework_02_09_result.png)

**Скриншот 9.2 — Обнаружение в DevTools**

![localStorage в Console](photos/homework_02_09_devtools.png)

---

### Задание 10. Session storage

**Ответ:** Да, корректно

**Фактический результат:** Введено Ivan. Session storage содержит `name = Ivan`.

**Где смотреть:** Console → чтение ключа `name` из `sessionStorage`

**Скриншот 10.1 — Результат в тренажёре**

![Результат задания 10 в тренажёре](photos/homework_02_10_result.png)

**Скриншот 10.2 — Обнаружение в DevTools**

![sessionStorage в Console](photos/homework_02_10_devtools.png)

---

### Задание 11. Кэш браузера

**Ответ:** Информация о кэшировании найдена

**Фактический результат:** При первой загрузке картинка `cat.png` загружается с сервера (`17,700 kB`, `6.64 s`). При обычном обновлении — из кэша (`(disk cache)`, `72 ms`).

**Где смотреть:** Network → колонка Size / Time

**Скриншот 11.1 — Результат в тренажёре**

![Результат задания 11 в тренажёре](photos/homework_02_11_result.png)

**Скриншот 11.2 — Первая загрузка с сервера**

![Первая загрузка с сервера](photos/homework_02_11_devtools_first.png)

**Скриншот 11.3 — Повторная загрузка из кэша**

![Повторная загрузка из кэша](photos/homework_02_11_devtools_cache.png)

---

### Задание 12. Мобильная вёрстка

**Ответ:** Есть баг

**Фактический результат:** Мобильная вёрстка не соответствует макету: поле и кнопка расположены неправильно при ширине экрана от 380px до 685px.

**Где смотреть:** Console → размеры окна и ориентация

**Скриншот 12.1 — Результат в тренажёре**

![Результат задания 12 в тренажёре](photos/homework_02_12_result.png)

**Скриншот 12.2 — Обнаружение в DevTools**

![Размеры окна в Console](photos/homework_02_12_devtools.png)

---

### Задание 13. CSS цвет

**Ответ:** Есть баг

**Фактический результат:** Цвет кнопки — `#de732a`, а должен быть `#f28338`.

**Где смотреть:** Console → `getComputedStyle(...).backgroundColor`

**Скриншот 13.1 — Результат в тренажёре**

![Результат задания 13 в тренажёре](photos/homework_02_13_result.png)

**Скриншот 13.2 — Обнаружение в DevTools**

![Цвет кнопки в Console](photos/homework_02_13_devtools.png)

---

### Задание 14. CSS шрифт

**Ответ:** Есть баг

**Фактический результат:** Размер шрифта надписи — `20px`, а должен быть `24px`. Шрифт `SuisseIntl, sans-serif`.

**Где смотреть:** Console → `fontFamily` и `fontSize`

**Скриншот 14.1 — Результат в тренажёре**

![Результат задания 14 в тренажёре](photos/homework_02_14_result.png)

**Скриншот 14.2 — Обнаружение в DevTools**

![Шрифт в Console](photos/homework_02_14_devtools.png)

---

### Задание 15. Валидация поля

**Ответ:** Есть баг

**Фактический результат:** Валидация (проверка на признаки имейла) на бэкенде не реализована. Сервер принял `"email": "not-an-email"`.

**Где смотреть:** Network → Response

**Скриншот 15.1 — Результат в тренажёре**

![Результат задания 15 в тренажёре](photos/homework_02_15_result.png)

**Скриншот 15.2 — Обнаружение в DevTools**

![Ответ сервера в DevTools](photos/homework_02_15_devtools.png)

---

## Сводная таблица результатов

| № | Задание | Ответ | Где смотреть |
|---|---------|-------|--------------|
| 1 | Метод запроса | Есть баг | Network → Headers → General → Request Method |
| 2 | Статус ответа | Да, корректно | Network → Headers → General → Status Code |
| 3 | JSON в запросе | Есть баг | Network → Payload → Request payload |
| 4 | JSON в ответе | Да, корректно | Network → Response |
| 5 | Cookie | Да, корректно | Network → Headers → Response Headers → Set-Cookie |
| 6 | Заголовки запроса | Есть баг | Network → Headers → Request headers |
| 7 | Заголовки ответа | Есть баг | Network → Headers → Response headers и Request headers |
| 8 | Query-параметры | Есть баг | Network → Payload → Request payload |
| 9 | Local storage | Есть баг | Console → localStorage |
| 10 | Session storage | Да, корректно | Console → sessionStorage |
| 11 | Кэш браузера | Информация найдена | Network → Size / Time |
| 12 | Мобильная вёрстка | Есть баг | Console → размеры окна |
| 13 | CSS цвет | Есть баг | Console → backgroundColor |
| 14 | CSS шрифт | Есть баг | Console → fontFamily / fontSize |
| 15 | Валидация поля | Есть баг | Network → Response |

---

## Вывод

В ходе выполнения домашнего задания освоены практические навыки работы с Chrome DevTools для тестирования веб-приложений: анализ сетевых запросов, заголовков, тела запроса и ответа, cookie, query-параметров, кэширования, мобильной вёрстки, CSS-стилей, а также хранилищ браузера (localStorage и sessionStorage). Тренажёр подтвердил 14 из 14 заданий с выбором ответа; в задании 11 проверено кэширование.