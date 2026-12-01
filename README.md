# ДЗ-1. ETL из REST API в PostgreSQL

Разовый ETL-пайплайн извлекает 100 постов из публичного REST API JSONPlaceholder, очищает данные и загружает их в PostgreSQL. Запуск выполняется сверху вниз в `notebooks/etl.ipynb`; повторный запуск обновляет существующие записи и не создаёт дубли.

## Источник данных

- **Название:** JSONPlaceholder Posts.
- **Тип:** публичный REST API без авторизации.
- **Endpoint:** <https://jsonplaceholder.typicode.com/posts>.
- **Пагинация:** `GET /posts?_page={номер}&_limit={размер}`. В ноутбуке используется размер страницы 10, всего запрашивается 10 страниц.
- **Объём:** 100 постов, по одной строке на пост.
- **Почему выбран:** API стабилен, не требует ключа и возвращает компактный структурированный JSON. Это позволяет сосредоточиться на пагинации, трансформации и идемпотентной загрузке, а не на настройке авторизации.

### Схема источника

| Поле | JSON-тип | Описание |
| --- | --- | --- |
| `userId` | number | Идентификатор автора |
| `id` | number | Уникальный идентификатор поста |
| `title` | string | Заголовок |
| `body` | string | Текст поста |

Пример ответа для `GET https://jsonplaceholder.typicode.com/posts?_page=1&_limit=1`:

```json
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
  }
]
```

## Целевая таблица

`init/init.sql` автоматически создаёт схему `etl` и таблицу `etl.posts` при первом запуске PostgreSQL.

| Поле | Тип PostgreSQL | Ограничение | Источник |
| --- | --- | --- | --- |
| `post_id` | `INTEGER` | `PRIMARY KEY` | `id` |
| `user_id` | `INTEGER` | `NOT NULL` | `userId` |
| `title` | `TEXT` | `NOT NULL` | `title`, очищенный от краевых пробелов |
| `body` | `TEXT` | `NOT NULL` | `body`, с нормализованными переносами строк |
| `loaded_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT now()` | Время загрузки/обновления |

## Архитектура

```mermaid
flowchart LR
    A[JSONPlaceholder REST API] -->|GET с пагинацией| B[Extract]
    B --> C[Transform: типы, очистка, проверки]
    C --> D[Load: пакетный UPSERT]
    D --> E[(PostgreSQL: etl.posts)]
    E --> F[Проверка: COUNT и первые 5 строк]
```

Этапы Extract, Transform и Load логируют количество обработанных строк. Сетевые ошибки, ошибки PostgreSQL и нарушения схемы данных прерывают выполнение с понятным сообщением. При ошибке загрузки транзакция откатывается.

## Как запустить

### Требования

- Docker с Docker Compose;
- Python 3.10 или новее.

### 1. Склонировать репозиторий

Если содержимое папки `hw-1` вынесено в отдельный репозиторий для сдачи:

```bash
git clone https://github.com/pivandm/hse-de-hw-1.git hw-1
cd hw-1
```

### 2. Создать локальную конфигурацию

```bash
cp .env.example .env
```

При необходимости измените параметры в `.env`. Этот файл исключён из Git; пароль в ноутбуке не хранится.

### 3. Установить Python-зависимости

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 4. Запустить PostgreSQL

```bash
docker compose up -d
docker compose ps
```

Дождитесь состояния `healthy`. Данные сохраняются в Docker volume `postgres_data`, порт базы доступен только на `127.0.0.1`.

### 5. Выполнить ноутбук

Вариант через Jupyter Notebook: откройте файл и выберите **Run All**:

```bash
jupyter notebook notebooks/etl.ipynb
```

Вариант полностью из терминала:

```bash
jupyter nbconvert \
  --to notebook \
  --execute notebooks/etl.ipynb \
  --inplace \
  --ExecutePreprocessor.timeout=120
```

### 6. Проверить результат SQL-запросом

```bash
set -a
source .env
set +a

docker compose exec -T postgres \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c "SELECT COUNT(*) FROM etl.posts;"
```

Ожидаемый результат:

```text
 count
-------
   100
(1 row)
```

Для проверки идемпотентности выполните ноутбук ещё раз и повторите SQL-запрос: количество строк останется равным 100.

### Результат последней ячейки

После выполнения ноутбука последняя ячейка выводит количество строк и первые пять записей, отсортированных по `post_id`:

```text
SELECT COUNT(*) FROM etl.posts = 100

   post_id  user_id                                              title  \
0        1        1  sunt aut facere repellat provident occaecati e...
1        2        1                                       qui est esse
2        3        1  ea molestias quasi exercitationem repellat qui...
3        4        1                               eum et est occaecati
4        5        1                                 nesciunt quas odio

                                                body
0  quia et suscipit\nsuscipit recusandae consequu...
1  est rerum tempore vitae\nsequi sint nihil repr...
2  et iusto sed quo iure\nvoluptatem occaecati om...
3  ullam et saepe reiciendis voluptatem adipisci\...
4  repudiandae veniam quaerat sunt sed\nalias aut...
```

Выполненный ноутбук с полным выводом сохранён в `notebooks/etl.ipynb`.

## Структура проекта

```text
hw-1/
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
├── init/
│   └── init.sql
├── notebooks/
│   └── etl.ipynb
└── requirements.txt
```

## Что можно улучшить

- Добавить повторные HTTP-запросы с экспоненциальной задержкой и ограничением числа попыток.
- Запускать пайплайн по расписанию через Apache Airflow и настроить уведомления об ошибках.
- Добавить автоматические проверки качества данных и контроль изменения схемы ответа API.
- Для реального изменяемого источника реализовать инкрементальную загрузку по дате изменения.
- Хранить производственные секреты в менеджере секретов вместо локального `.env`.
