# Testing Strategy — Budget Planner

**Статус:** обязательная стратегия качества MVP  
**Цель:** доказать корректность финансовых инвариантов, изоляции данных, API-контрактов и пользовательских сценариев до выпуска.

## 1. Принципы

1. Финансовая корректность важнее покрытия строк кода.
2. Все суммы в тестах представлены целыми копейками; float запрещён.
3. Unit tests не заменяют интеграционные тесты PostgreSQL для блокировок, ограничений и транзакций.
4. Проверять успешные, граничные, ошибочные и конкурентные сценарии.
5. Внешняя почта и другие сетевые зависимости заменяются тестовыми адаптерами; production секреты не используются.
6. Каждый исправленный дефект получает регрессионный тест.
7. Тесты должны быть детерминированными и независимыми от порядка запуска.

## 2. Backend test layers

### 2.1. Unit tests

Проверять чистые доменные правила:
- предзаполнение `max(0, goal - actual_balance)`;
- сортировка priority → goal_amount DESC → created_at ASC;
- нулевая цель и нулевое назначение;
- точное равенство суммы распределения доходу;
- ограничения денежных значений 0..100000000000 копеек и `income_amount > 0`;
- граничные проверки `total_balance`: сумма активных остатков не превышает 100000000000 копеек после распределения и восстановления;
- запрет отрицательных значений;
- правила archive/restore/redistribute;
- критерии доступности undo;
- каноникализация payload для idempotency hash;
- преобразование календарных дат в границы timezone.

### 2.2. API tests

Проверять:
- OTP request/verify, purpose separation, expiry, attempt limit, rate limit и enumeration resistance;
- session creation, sliding expiration, logout current session, revoke all on deletion;
- CSRF для изменяющих запросов;
- профиль: только display_name writable;
- валидацию неизвестных и запрещённых полей;
- права владельца для каждого endpoint, nested UUID и history filters;
- точные HTTP status и error codes;
- формат UUID, ISO 8601, integer kopecks и cursor pagination;
- отсутствие stack trace и чувствительных значений в ответах.

### 2.3. PostgreSQL integration tests

Использовать настоящую PostgreSQL тестовую БД, а не SQLite, для:
- CHECK/UNIQUE/FK/composite FK и partial unique index AuthChallenge;
- CASCADE/RESTRICT при удалении;
- транзакционного rollback;
- блокировок `SELECT FOR UPDATE` и единого порядка блокировок;
- конкурирующих запросов подтверждения, отмены, архивации и восстановления;
- atomic IdempotencyRecord + financial operation;
- одного исполнения при одновременном повторе одного ключа;
- отсутствия оставшегося processing state после rollback.

### 2.4. Domain invariant tests

После каждой финансовой операции проверять:
- balance каждого Envelope находится в диапазоне;
- сумма DistributionItem.allocated_amount равна Distribution.income_amount;
- balance_after = balance_before + allocated_amount;
- excluded item имеет allocated_amount = 0;
- архивирование с redistribute обнуляет subject и увеличивает получателей ровно на исходный остаток;
- архивирование с zero не создаёт фиктивного расхода/перевода;
- revision увеличивается только в согласованных случаях;
- история содержит неизменяемые снимки названий и значений;
- отмена восстанавливает balance_before и не удаляет Distribution.

## 3. Frontend tests

- Unit tests форматирования/парсинга рублей и копеек без float.
- Компонентные тесты денежных полей, валидации, пустых/загрузочных/ошибочных состояний.
- Тесты последовательного сценария распределения: back/next, skip, reopen skipped, temporary goal, editing from summary, cancel.
- Нельзя подтвердить с недораспределённой или перераспределённой хотя бы на копейку суммой.
- При сетевой неопределённости сохраняются прежние payload и Idempotency-Key; после replay выполняется refetch.
- Ошибка backend не отображается как успешное сохранение.
- Проверка адаптивных представлений desktop, tablet и mobile; нет горизонтального переполнения страницы.

## 4. End-to-end acceptance scenarios

1. Новый пользователь входит по OTP; email enumeration не раскрывается.
2. Создание конверта с нулевым балансом, редактирование метаданных.
3. Распределение дохода на несколько конвертов с точным балансом копеек.
4. Пропуск конверта с сохранением введённого фактического остатка.
5. Отказ подтверждения при недостающей/лишней копейке.
6. Отмена распределения и проверка восстановления прежних фактических балансов.
7. Блокировка отмены после последующего распределения, archive или restore.
8. Архивирование нулевого остатка без дополнительных шагов.
9. Архивирование ненулевого остатка через полное перераспределение и через обнуление.
10. Восстановление с нулевым и произвольным разрешённым остатком.
11. Физическое удаление разрешённого конверта и запрет удаления участвовавшего в DistributionItem с нулевым назначением.
12. Фильтрация истории, archived envelope filter, cursor pagination и timezone date boundaries.
13. Повтор каждого финансового POST с тем же ключом; отсутствие двойного эффекта.
14. Тот же ключ с другим payload возвращает 409.
15. Параллельное изменение набора активных конвертов отклоняет устаревшее распределение.
16. Logout одной сессии не отзывает другие; удаление аккаунта отзывает все.
17. Account deletion требует отдельный OTP и атомарно удаляет все связанные данные.

## 5. Test data and isolation

- Использовать синтетические данные и отдельную тестовую БД.
- Каждый тест очищает созданные записи; тесты не обращаются к production.
- Для проверки user isolation создавать минимум двух пользователей.
- Для race tests использовать независимые соединения PostgreSQL и контролируемые barriers, а не случайные sleep.
- В тестовых логах не выводить OTP, токены и секреты.

## 6. Coverage and release gates

- Для доменного слоя и финансовых сервисов установить высокий порог покрытия после появления кода; ориентир — не менее 90% branch coverage для финансовых правил.
- Не использовать общий процент покрытия как единственный критерий качества.
- Merge Request обязателен: lint/format, type check, backend unit/API tests, frontend tests, PostgreSQL integration tests, migration checks и frontend build.
- Release gate: все обязательные jobs зелёные, нет открытых критических/высоких security findings без документированного решения, миграции проверены на чистой БД и на копии предыдущей схемы.
- E2E smoke suite запускается на staging перед production deployment.

## 7. Минимальный CI pipeline

1. `backend-lint`
2. `backend-typecheck`
3. `backend-unit-api-tests`
4. `postgres-integration-tests`
5. `frontend-lint-typecheck`
6. `frontend-tests`
7. `frontend-build`
8. `django-check-and-migrations`
9. `security-dependency-check`
10. `docker-build`
11. `staging-smoke` (после deploy на staging)

Jobs могут объединяться для экономии ресурсов, но проверки и результаты должны оставаться различимыми. Deployment не выполняется из обычного untrusted merge-request pipeline.
