# Security Architecture — Budget Planner

**Статус:** нормативные требования безопасности MVP  
**Область:** браузерное приложение, Django API, PostgreSQL, почтовая доставка OTP и CI/CD.

## 1. Модель угроз и границы доверия

Защищаются учётные записи, сессии, персональные данные, финансовые остатки и история операций. Основные угрозы: захват аккаунта через OTP, перебор кодов, session theft/fixation, CSRF, XSS, IDOR/BOLA, массовое назначение полей, replay финансовых запросов, гонки конкурентных операций, утечка секретов и чувствительных данных через логи/CI.

Браузер и любые данные от клиента считаются недоверенными. Frontend не является границей безопасности. Backend проверяет аутентификацию, владельца каждого объекта, допустимые поля, суммы, финансовую версию, набор UUID и идемпотентность. PostgreSQL constraints служат дополнительной защитой, а не заменой проверок backend.

## 2. Аутентификация OTP

- Код — криптографически случайный шестизначный десятичный OTP.
- TTL — 5 минут; назначение строго разделено: `login` и `account_deletion`.
- Хранить открытый OTP запрещено. Хранится HMAC от challenge context и кода с серверным секретом; сравнение выполняется constant-time.
- HMAC secret хранится вне БД и репозитория в secret store/environment; ротация ключа должна учитывать короткий TTL активных challenge.
- У challenge есть `attempts_count`; максимум 5 неверных проверок. После достижения лимита challenge атомарно аннулируется.
- Одновременно для нормализованного email существует не более одного неиспользованного и неаннулированного challenge. Новый запрос в транзакции аннулирует прежний и создаёт новый.
- Rate limit: 5 запросов на нормализованный email за 15 минут и 10 запросов на IP за 15 минут. Превышение — HTTP 429. Хранилище счётчиков и атомарность лимитов должны работать между всеми backend workers; для MVP допустим PostgreSQL-backed механизм.
- Ответы запроса OTP не раскрывают наличие email в системе. Время ответа и тексты не должны создавать очевидный oracle.
- OTP не включается в URL, query string, access logs, application logs, traces или аналитические события.
- Успешная проверка challenge и его потребление атомарны с действием: создание сессии для login или удаление аккаунта для account_deletion.
- Повторное использование, истёкший, потреблённый, аннулированный или чужого назначения challenge отклоняется.

## 3. Сессии и cookie

- Сессия хранится на сервере; в БД — только hash случайного высокоэнтропийного session token.
- Cookie: `HttpOnly`, `Secure` в HTTPS окружениях, `SameSite=Lax` по умолчанию, узкий Path и отсутствие Domain, если приложение размещено на одном host. Cookie не доступна JavaScript.
- После аутентификации выдаётся новый session token (защита от session fixation).
- Скользящий idle timeout — 1 час от последнего обычного авторизованного запроса; фоновые heartbeat не используются.
- Logout отзывает только текущую сессию и очищает cookie. Удаление аккаунта отзывает все сессии.
- HTTPS обязателен вне локальной разработки. HTTP перенаправляется на HTTPS; HSTS включается только на HTTPS-домене после проверки конфигурации.

## 4. CSRF, CORS и браузерные заголовки

- Все изменяющие cookie-authenticated запросы требуют CSRF token и проверки Origin/Referer согласно Django CSRF middleware.
- CSRF token выдаётся через `GET /auth/csrf/` и передаётся frontend в заголовке `X-CSRFToken`, как определено в `api-design.md`.
- CORS не заменяет CSRF. Предпочтителен single-origin deployment; cross-origin credentials не нужны для MVP.
- Разрешённые hosts задаются явно. `DEBUG=False` в production.
- Включить Content-Security-Policy с минимально необходимыми источниками; не использовать `unsafe-eval`, избегать `unsafe-inline` через nonce/hash если это поддерживает сборка.
- Включить `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `frame-ancestors 'none'` (или эквивалентный запрет framing), корректный Permissions-Policy.
- Не включать широкие CORS origins, wildcard trusted origins или произвольные redirect targets.

## 5. Авторизация и изоляция данных

- Каждый queryset ограничивается текущим пользователем; object-level permission проверяется на каждом endpoint, включая nested IDs и фильтры истории.
- Для чужого и отсутствующего ресурса возвращается одинаковый 404, чтобы не раскрывать существование объекта.
- Принимаются только явно разрешённые поля; owner, balance, status, revision и служебные поля нельзя назначать через массовый serializer update.
- Составные FK и unique constraints связывают дочерние сущности с тем же user_id.
- Проверки прав выполняются на backend даже если frontend скрывает действие.
- Не использовать доверие к user_id, balance, calculated totals, status, owner или archived flag, переданным клиентом.

## 6. Финансовая целостность и replay

- Финансовые операции выполняются внутри транзакции PostgreSQL с блокировкой UserFinancialState и детерминированным порядком блокировки envelope rows по UUID.
- Проверяются expected financial revision и точный набор активных UUID.
- Idempotency-Key обязателен для четырёх финансовых POST операций; уникальность по user + operation type + key.
- Hash считается по нормализованному валидированному payload. Тот же ключ с другим payload возвращает 409.
- IdempotencyRecord и операция сохраняются атомарно; повтор не приводит к повторному списанию/назначению.
- Не выполнять отправку email, сетевые вызовы и другие внешние side effects внутри финансовой транзакции.
- Все денежные значения — integer kopecks, границы проверяются backend и DB constraints.
- Ошибки не раскрывают SQL, stack trace, внутренние идентификаторы секретов или содержимое сессий.

## 7. Удаление аккаунта

Удаление — необратимая операция. Перед подтверждением UI явно предупреждает о потере всех конвертов и истории. Требуется отдельный свежий OTP с назначением `account_deletion`; login OTP не подходит. Проверка и потребление challenge, удаление аккаунта, связанных финансовых данных, IdempotencyRecord и всех сессий выполняются в одной транзакции. После commit frontend очищает auth state и cookie. Сроки удаления из резервных копий и технических журналов определяются отдельной политикой эксплуатации и не должны обещаться как мгновенное физическое стирание всех резервных копий.

## 8. Секреты, конфигурация и логи

- Секреты не хранятся в Git, Docker image, frontend bundle, миграциях, fixture или CI logs.
- Секреты передаются через GitLab protected/masked variables или secret manager; локально — через исключённый из Git env-файл.
- Разделять dev/test/prod credentials и базы.
- Логи структурированные; запрещено логировать OTP, cookie, session token, CSRF token, HMAC secret, полный Authorization/Cookie headers и лишние персональные данные.
- Для корреляции использовать request/correlation ID, не включающий секреты.
- Ошибки клиенту — стабильный machine code и безопасное сообщение; stack trace только в защищённом серверном журнале.

## 9. Защита поставки

- GitLab CI выполняет lint, type-check, tests, migration checks, build и dependency/security scans, если они настроены.
- Секреты доступны только jobs, которым они нужны; deployment job защищён и не запускается из недоверенных fork/MR pipelines.
- Docker images фиксируются версией/commit SHA; production не использует плавающий `latest`.
- Production запускается с непривилегированным пользователем контейнера там, где это поддерживается; минимальные capabilities и read-only filesystem, если совместимо.
- PostgreSQL не публикуется напрямую в интернет; доступен только backend и административному каналу.
- Nginx ограничивает размер тела запроса и передаёт корректные proxy headers; Django доверяет forwarded headers только от доверенного reverse proxy.

## 10. Security acceptance checklist

- [ ] Невозможно получить/изменить чужой объект через подмену UUID.
- [ ] OTP одноразовый, истекает через 5 минут, блокируется после 5 неверных попыток.
- [ ] Rate limit работает при нескольких backend workers.
- [ ] Повторный OTP challenge аннулирует предыдущий.
- [ ] CSRF защищает все изменяющие cookie-authenticated endpoint.
- [ ] Cookie имеет ожидаемые флаги; session token не хранится в localStorage.
- [ ] Logout отзывает только текущую сессию; удаление отзывает все.
- [ ] Один Idempotency-Key не может повторно исполнить операцию или примениться к другому payload.
- [ ] Финансовые конкурентные запросы сериализованы и проверяют revision + active UUID set.
- [ ] Секреты/OTP/cookies не попадают в логи, Git и frontend bundle.
- [ ] Production работает с DEBUG off, HTTPS и ограниченным доступом к PostgreSQL.
