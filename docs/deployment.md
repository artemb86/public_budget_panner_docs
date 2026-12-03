# Deployment Architecture — Budget Planner

**Статус:** целевая схема развёртывания MVP  
**Цель:** воспроизводимое развёртывание одного модульного монолита без преждевременной инфраструктурной сложности.

## 1. Состав окружения

Production MVP состоит из:
- Nginx — TLS termination, reverse proxy, отдача собранных frontend assets;
- frontend build — статические HTML/CSS/JS файлы React/Vite;
- Django + DRF application — WSGI приложение под Gunicorn;
- PostgreSQL — постоянное хранилище;
- внешний SMTP/email provider — доставка OTP.

Для MVP используется Docker Compose на одном сервере. Это не требование высокой доступности; горизонтальное масштабирование, Kubernetes, Redis и отдельные очереди задач не входят в базовый deployment.

## 2. Сетевая схема

```text
Browser
  |
 HTTPS :443
  |
 Nginx
  |-- /, static assets --> React build
  |-- /api/v1/* ---------> Gunicorn / Django
                              |
                              +---- PostgreSQL (private network)
                              |
                              +---- SMTP provider (outbound)
```

- Наружу публикуются только 80/443 (80 — redirect на HTTPS, если используется).
- PostgreSQL не публикуется на host interface и доступен только backend и ограниченному административному каналу.
- Gunicorn не публикуется напрямую; Nginx обращается к нему по внутренней сети Compose.
- Все пользовательские API и frontend используют один origin.
- TLS сертификаты и их обновление принадлежат reverse proxy/host deployment layer.

## 3. Контейнеры и процессы

### Nginx
- Отдаёт frontend build.
- Проксирует `/api/` на backend.
- Передаёт `Host`, `X-Forwarded-Proto`, client IP по явно настроенной доверенной цепочке.
- Ограничивает размер тела запроса и таймауты.
- Настраивает HTTPS и security headers; Django доверяет forwarded headers только от Nginx.

### Backend
- Django запускается через Gunicorn (WSGI) с фиксированной версией образа.
- На старте выполняется проверка конфигурации; миграции запускаются отдельным release step, а не одновременно каждым worker.
- Worker process не должен запускать фоновые бесконечные задачи.
- Health endpoint проверяет доступность приложения; readiness может включать проверку БД без раскрытия деталей.

### PostgreSQL
- Версия закрепляется в compose/image config.
- Данные размещаются в named volume или управляемом persistent storage.
- Пользователь БД приложения имеет только необходимые права на schema и таблицы.
- PostgreSQL слушает внутреннюю сеть, не публичный интерфейс.

### Email
- Backend использует абстракцию email provider с SMTP-адаптером.
- SMTP host, port, TLS mode, username/password, sender задаются конфигурацией.
- Доставка OTP выполняется вне транзакции создания/потребления challenge; ошибка доставки обрабатывается без утечки кода в логи.
- Provider-specific сервис не должен проникать в доменную бизнес-логику.

## 4. Конфигурация окружения

Обязательные категории конфигурации:
- Django secret key;
- OTP HMAC secret;
- session signing/secret material;
- database URL/credentials;
- allowed hosts и trusted origins;
- public application origin;
- email/SMTP credentials и sender;
- cookie security settings;
- log level и environment identifier.

Правила:
- Production `DEBUG=False`.
- `ALLOWED_HOSTS` и CSRF trusted origins — явные allowlists.
- Секреты не включаются в image, source control или frontend build.
- Локальный env-файл исключён из Git; production secrets задаются через защищённые GitLab variables/secret manager.
- Разные секреты и БД для dev/test/staging/prod.
- Настройки валидируются при старте; отсутствие обязательного production secret должно останавливать запуск.

## 5. Миграции и release

1. Собрать и проверить backend/frontend images по конкретному commit SHA.
2. Развернуть release candidate в staging.
3. Проверить конфигурацию, health/readiness, подключение к PostgreSQL и email provider.
4. Выполнить миграции отдельной одноразовой release job.
5. Запустить smoke tests.
6. Переключить production на новые образы.
7. Проверить health endpoint и основные сценарии: login, home, distribution read, history.
8. При ошибке остановить rollout и применить заранее проверенный rollback plan.

Миграции должны быть обратно совместимы с предыдущей версией приложения там, где возможен rolling/поэтапный rollout. Для изменений, требующих разрыва совместимости, использовать expand → migrate data → contract в отдельных релизах. Не запускать миграции параллельно из нескольких backend workers.

## 6. GitLab CI/CD

- GitLab — основной репозиторий исходного кода и pipeline.
- MR pipeline выполняет lint, type-check, unit/API/integration tests, migration checks, frontend build и Docker build.
- Main pipeline публикует immutable images, привязанные к commit SHA.
- Staging deployment запускается после успешных проверок.
- Production deployment — отдельный protected/manual job или эквивалентный защищённый процесс.
- Production credentials доступны только protected deployment jobs.
- Не выполнять deployment из fork или непроверенных MR pipelines.
- Теги образов не должны полагаться только на `latest`.

## 7. Локальная разработка

Docker Compose может поднимать PostgreSQL и зависимости локально; Django и Vite допускается запускать локально для быстрого feedback. Конкретный dev compose profile не меняет production топологию. Локальные тестовые данные и secrets не должны пересекаться с production.

## 8. Health, logs and operations

- Nginx access/error logs и backend structured logs доступны через стандартный runtime logging.
- Не логировать OTP, cookies, session IDs, CSRF token, SMTP credentials или финансовые payload целиком.
- Health endpoint не раскрывает версии, конфигурацию, SQL или внутренние исключения.
- Минимальная эксплуатационная проверка: доступность приложения, DB connectivity, состояние миграций, ошибки отправки OTP и ошибки финансовых API.
- Детальные правила реагирования и release checklist находятся в `operations.md`.

## 9. Вне MVP

Не требуются Kubernetes, service mesh, Redis, Celery, отдельный message broker, multi-region, автоматическое горизонтальное масштабирование и сложная система observability. Они могут добавляться только при измеримой необходимости.
