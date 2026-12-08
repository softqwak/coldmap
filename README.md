# ColdMap

ColdMap — проект RAG-системы для анализа пространственных отношений с опорой на геометрию и текстовые источники. Текущий прототип демонстрирует запись и поиск случайных векторов в Qdrant. Геометрический анализ и ответы по источникам входят в план развития.

- [Документация проекта](docs/README.md)
- [Структура проекта](docs/architecture/project-structure.md)
- [Архив редакций](docs/archive/README.md)
- [Инструкции для агентов](AGENTS.md)
- [Пример работы с Qdrant](src/basicConnect.py)

## Стенд

В корне находятся варианты Docker Compose для [Qdrant](docker-compose.yml), [хранения](docker-compose.storage.yml) и [мониторинга](docker-compose.monitoring.yml). Настройки Qdrant находятся в каталоге [config](config/). Назначение остальных каталогов приведено в [структуре проекта](docs/architecture/project-structure.md#2-целевое-дерево-репозитория).

Пример Python использует numpy и qdrant-client, подключается к Qdrant на localhost:6333 и пересоздаёт коллекцию my_collection. Запускайте его только на изолированном тестовом экземпляре.
