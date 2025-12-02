# Лабораторная работа №3 — Асинхронность и HTTP-кэш

**Вариант:** Список популярных репозиториев GitHub по языкам с кэшированием

## Выполненные требования

- async/await + try/catch/finally
- fetchWithRetry с экспоненциальным backoff, таймаутом и AbortController
- Отмена предыдущих запросов при новом поиске/фильтре (AbortController)
- In-memory кэш с TTL = 5 минут (MemoryCache)
- Кнопка «Обновить» — принудительная загрузка без кэша
- Дебаунс ввода поиска (400 мс)
- Skeleton-лоадеры + спиннер в статус-строке
- Пагинация
- Состояния: loading / error / empty
- Не блокирует UI

## Скриншоты DevTools

1. **Первый запрос** — статус 200, данные приходят  
   ![First request](./screenshots/first-request.png)

2. **Повторный запрос (в течение 5 минут)** — данные берутся из кэша, запрос не уходит  
   ![From cache](./screenshots/from-memory-cache.png)

3. **После нажатия «Обновить»** — запрос уходит снова (force refresh)  
   ![Force refresh](./screenshots/force-refresh.png)

## Бонусы (реализованы)

- Дебаунс ввода
- Отмена устаревших запросов
- Чистый и качественный код + семантика

## Ссылка на опубликованный проект

https://your-username.github.io/github-repos-client/
