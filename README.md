# Budget Planner — Documentation

Документация проекта Budget Planner — персонального планировщика личных финансов на основе системы конвертов.

## Документы

| Документ | Описание |
|---|---|
| [Product](docs/product.md) | Концепция, назначение и границы продукта |
| [Business Rules](docs/business-rules.md) | Бизнес-правила и финансовая логика |
| [Data Model](docs/data-model.md) | Модель данных и ограничения |
| [Architecture](docs/architecture.md) | Общая архитектура системы и технические принципы MVP |
| [API Design](docs/api-design.md) | REST API: endpoint, запросы, ответы, ошибки и безопасность |
| [Frontend Architecture](docs/frontend-architecture.md) | Архитектура frontend |
| [UI Requirements](docs/ui-requirements.md) | Требования к пользовательскому интерфейсу |
| [Decision Register](docs/decision-register.md) | Единый реестр согласованных решений |
| [Security](docs/security.md) | Модель угроз и требования безопасности |
| [Testing Strategy](docs/testing-strategy.md) | Уровни, сценарии и критерии качества |
| [Deployment](docs/deployment.md) | Схема развёртывания и поставки |
| [Operations](docs/operations.md) | Эксплуатация, выпуск и rollback |

## Статус

Документы описывают согласованный продуктовый и технический baseline MVP. Детали, зависящие от конкретного production окружения (домен, SMTP provider, секреты), задаются конфигурацией. Изменения согласованных решений отражаются в реестре решений и связанных документах.

## Примечание

Этот репозиторий предназначен только для публикации документации. Исходный код, секреты и реальные конфигурации окружений здесь не размещаются. Канонические документы находятся в `docs/`; файлы-дубликаты в корне удалены.
