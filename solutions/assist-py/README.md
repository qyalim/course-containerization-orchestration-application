[![CI](https://github.com/qyalim/course-containerization-orchestration-application/actions/workflows/ci.yml/badge.svg?branch=lab-6)](https://github.com/qyalim/course-containerization-orchestration-application/actions/workflows/ci.yml)

# 🎓 Personal Assistant — учебный проект для практики Docker

Простое FastAPI-приложение, которое используется как основа для лабораторной работы по Docker.

## 📁 Структура проекта

```
simple_example/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI + маршруты
│   ├── database.py      # Подключение к PostgreSQL
│   ├── models.py        # Модель Note (SQLAlchemy)
│   └── crud.py          # CRUD операции
├── config/
│   └── app.conf         # Конфиг для bind mount (челлендж)
├── requirements.txt     # Python-зависимости
└── README.md
```

## 💻 Локальный запуск (без Docker)

### 1. Установить зависимости

```bash
cd simple_example
pip install -r requirements.txt
```

### 2. Задать переменные окружения

**macOS / Linux:**

```bash
export APP_OWNER=ВашеИмя
export APP_SECRET=ваш_секретный_ключ
export DATABASE_URL=ваш урл
```

**Windows (PowerShell):**

```powershell
$env:APP_OWNER="ВашеИмя"
$env:APP_SECRET="ваш_секретный_ключ"
$env:DATABASE_URL="postgresql://postgres"
```

**Windows (CMD):**

```cmd
set APP_OWNER=ВашеИмя
set APP_SECRET=ваш_секретный_ключ
set DATABASE_URL=postgresql://postgres:postgres@localhost:5432/assistant_db
```

> Если не задать переменные, приложение запустится со значениями по умолчанию.
> Для работы заметок необходима запущенная PostgreSQL (см. ниже).

### 3. Запустить сервер

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Флаг `--reload` автоматически перезапускает сервер при изменении кода.

### 4. Открыть в браузере

- Приложение: **http://localhost:8000**
- Swagger UI: **http://localhost:8000/docs**

## 📡 Эндпоинты

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/` | Главная страница — приветствие и список эндпоинтов |
| GET | `/health` | Healthcheck — статус приложения |
| GET | `/docs` | Swagger UI — интерактивная документация (встроена в FastAPI) |
| GET | `/me` | Информация о владельце (из переменных окружения) |
| GET | `/secret/{key}` | Проверка секретного ключа — убедитесь, что `APP_SECRET` пробрасывается |
| GET | `/weather/{city}` | Текущая погода в городе через Open-Meteo API |
| POST | `/notes` | Создать заметку в БД (тело: `{"text": "..."}`) |
| GET | `/notes` | Получить все заметки текущего владельца |
| GET | `/notes/{id}` | Получить заметку по ID |
| DELETE | `/notes/{id}` | Удалить заметку по ID |

### Примеры запросов

```bash
# Главная
curl http://localhost:8000/

# Погода в Москве
curl http://localhost:8000/weather/Moscow

# Проверка секретного ключа
curl http://localhost:8000/secret/ваш_секретный_ключ

# Создать заметку (сохраняется в PostgreSQL)
curl -X POST http://localhost:8000/notes \
  -H "Content-Type: application/json" \
  -d '{"text": "Моя первая заметка"}'

# Получить заметки текущего владельца
curl http://localhost:8000/notes

# Получить заметку по ID
curl http://localhost:8000/notes/1

# Удалить заметку
curl -X DELETE http://localhost:8000/notes/1
```

## 🔑 Переменные окружения

| Переменная | Описание | Значение по умолчанию |
|------------|----------|-----------------------|
| `APP_OWNER` | Имя владельца приложения | `anonymous` |
| `APP_SECRET` | Секретный ключ для эндпоинта `/secret/{key}` | `default_secret` |
| `DATABASE_URL` | Строка подключения к PostgreSQL | `postgresql://postgres:postgres@localhost:5432/assistant_db` |


## 🗄 PostgreSQL (для эндпоинтов /notes)

Заметки хранятся в PostgreSQL. Для локальной разработки проще всего запустить БД через Docker:

```bash
docker run -d \
  --name assistant-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=assistant_db \
  -p 5432:5432 \
  postgres:16-alpine
```

Таблица `notes` создаётся автоматически при старте приложения (`Base.metadata.create_all`).

### Файл config/app.conf

В папке `config/` лежит файл `app.conf` — пример конфигурации для **bind mount** в лабораторной работе 4. Студент может монтировать этот файл в контейнер и использовать значения из него.

## Хранение данных

Для хранения данных PostgreSQL используется именованный Docker volume `yamalieva-pgdata`.

Volume создаётся командой:

```bash
docker volume create yamalieva-pgdata
```

Он подключается к контейнеру PostgreSQL в каталог `/var/lib/postgresql/data`:

```bash
-v yamalieva-pgdata:/var/lib/postgresql/data
```

Это позволяет сохранять данные базы независимо от жизненного цикла контейнера. Даже если контейнер PostgreSQL удалить и создать заново, данные останутся в volume.

Для взаимодействия приложения и базы данных используется пользовательская Docker-сеть `yamalieva-backend`:

```bash
docker network create yamalieva-backend
```

PostgreSQL запускается в этой сети командой:

```bash
docker run -d \
  --name yamalieva-postgres \
  --network yamalieva-backend \
  -e POSTGRES_USER=user_06 \
  -e POSTGRES_PASSWORD=YOUR_POSTGRES_PASSWORD \
  -e POSTGRES_DB=assistant_06 \
  -v yamalieva-pgdata:/var/lib/postgresql/data \
  postgres:15
```

Приложение запускается в той же сети:

```bash
docker run -d \
  --name yamalieva-assistant \
  --network yamalieva-backend \
  -p 8006:8006 \
  -e APP_OWNER=yamalieva \
  -e APP_SECRET=YOUR_APP_SECRET \
  -e DATABASE_URL="postgresql://user_06:YOUR_POSTGRES_PASSWORD@yamalieva-postgres:5432/assistant_06" \
  -v $(pwd)/config:/app/config:ro \
  yamalieva-assistant:v3
```

Так как оба контейнера находятся в одной пользовательской сети, приложение может обращаться к PostgreSQL по имени контейнера `yamalieva-postgres`. Docker автоматически разрешает это имя во внутренний IP-адрес контейнера.

Файл конфигурации приложения подключается через bind mount:

```bash
-v $(pwd)/config:/app/config:ro
```

Каталог `config` на хосте становится доступен внутри контейнера как `/app/config`. Суффикс `:ro` означает режим только для чтения: контейнер может читать конфигурацию, но не изменять файлы на хосте.

## Docker Compose

В лабораторной работе №4 приложение запускается с помощью Docker Compose.

Стек состоит из трёх сервисов:

- `app` — FastAPI-приложение Personal Assistant;
- `db` — PostgreSQL 15 для хранения данных;
- `redis` — Redis 7 для кэширования данных о погоде.

Все сервисы подключены к общей пользовательской сети Docker.

### Запуск

Для сборки и запуска полного стека используется команда:

```bash
docker compose up -d --build
```

## 🌤 API погоды — важно для пользователей из РФ

Эндпоинт `/weather/{city}` обращается к открытому API **[Open-Meteo](https://open-meteo.com/)** (бесплатный, без ключа):

1. **Геокодинг** — `geocoding-api.open-meteo.com` — получает координаты города
2. **Прогноз** — `api.open-meteo.com` — получает текущую погоду по координатам

### ⚠️ Блокировки РКН

Домены `open-meteo.com` могут быть недоступны из российских сетей из-за блокировок РКН.

Если эндпоинт `/weather/{city}` возвращает ошибку таймаута — **необходимо использовать средства обхода блокировок:**

- **VPN** — включите VPN на машине, где запущен Docker

## ✅ Как проверить, что всё работает

1. `curl http://localhost:8000/` — должен вернуть приветствие с вашим именем
2. `curl http://localhost:8000/me` — должен показать `secret_prefix` (первые 6 символов вашего ключа)
3. `curl http://localhost:8000/secret/ваш_ключ` — должен вернуть `LAB2_SUCCESS_ВАШЕИМЯ`
4. `curl http://localhost:8000/weather/London` — должен вернуть температуру, влажность, ветер
5. `docker inspect --format='{{.State.Health.Status}}' personal-assistant` — должен вернуть `healthy`


## CI/CD и кластер Kubernetes — лабораторная работа №6

Лабораторная работа выполнена самостоятельно на двух виртуальных
машинах VirtualBox с Ubuntu Server 26.04.1 LTS.
Для подключения машин использован сетевой мост.

### Конфигурация кластера

| Параметр | Значение |
|---|---|
| Студент | Ямалиева Альбина Азатовна |
| ИСУ | 472706 |
| Master | yamalieva-master |
| IP Master | 192.168.0.103 |
| Worker | yamalieva-worker |
| IP Worker | 192.168.0.104 |
| Версия k3s | v1.37.3+k3s1 |
| NodePort | 30006 |
| Порт приложения | 8006 |
| База данных | yamalieva06 |
| Количество реплик приложения | 4 |

### Архитектура

```mermaid
flowchart TD
    G[GitHub: lab-6] --> CI[GitHub Actions]
    CI --> T[Проверка синтаксиса]
    T --> B[Сборка Docker-образа]
    B --> R[GitHub Container Registry]
    R --> M
    R --> W

    S[Service: NodePort 30006] --> A1
    S --> A2
    S --> A3
    S --> A4

    subgraph M[Master: 192.168.0.103]
        A1[FastAPI 1]
        A2[FastAPI 2]
        DB[PostgreSQL 15]
        PVC[PVC local-path]
        DB --> PVC
    end

    subgraph W[Worker: 192.168.0.104]
        A3[FastAPI 3]
        A4[FastAPI 4]
        REDIS[Redis]
    end
```

Приложение развёрнуто в четырёх экземплярах.
Для равномерного распределения реплик между узлами
используется topologySpreadConstraints с maxSkew: 1.

PostgreSQL закреплён за Master с помощью nodeSelector
и метки role=db. Для хранения данных используется PVC
со StorageClass local-path.

### Непрерывная интеграция

Workflow находится в файле `.github/workflows/ci.yml`.

При отправке изменений в ветку lab-6 автоматически выполняются:

1. Установка зависимостей Python.
2. Проверка синтаксиса приложения.
3. Сборка Docker-образа для AMD64 и ARM64.
4. Публикация образа в GitHub Container Registry.

Образы получают теги latest и sha-<короткий SHA коммита>.

Для развёртывания используется тег SHA, позволяющий
зафиксировать конкретную версию приложения.

Успешный запуск CI:
https://github.com/qyalim/course-containerization-orchestration-application/actions/runs/47669667926

### Развёртывание приложения

Из корня репозитория:

```bash
cd solutions/assist-py
cp -n k8s/app-secret.example.yaml k8s/app-secret.yaml
```

В локальном файле app-secret.yaml необходимо указать
учебные значения APP_SECRET и POSTGRES_PASSWORD.

Файл с секретами исключён из Git через .gitignore.

Применение манифестов без шаблона Secret:

```bash
for file in k8s/*.yaml; do
    case "$file" in
        *.example.yaml) continue ;;
    esac
    kubectl apply -f "$file" || break
done
```

Проверка состояния:

```bash
kubectl get nodes -o wide
kubectl get pods -o wide
kubectl get svc
kubectl get pvc
```

### Доступ к приложению

```bash
curl http://192.168.0.103:30006/
curl http://192.168.0.104:30006/
curl http://192.168.0.103:30006/health
```

### Проверка балансировки

```bash
for i in $(seq 1 10); do
    curl -s http://192.168.0.104:30006/ |
        python3 -c "import sys,json; print(json.load(sys.stdin).get('hostname'))"
done
```

В эксперименте запросы были обработаны всеми четырьмя
репликами приложения.

### Rolling Update

Исходный образ приложения версии 3.0:

`ghcr.io/qyalim/course-containerization-orchestration-application:sha-7f00b5b`

Обновление до версии 3.1:

```bash
kubectl set image deployment/yamalieva-app \
    app=ghcr.io/qyalim/course-containerization-orchestration-application:sha-6e3abe7

kubectl rollout status deployment/yamalieva-app
kubectl rollout history deployment/yamalieva-app
```

### Rollback

```bash
kubectl rollout undo deployment/yamalieva-app
kubectl rollout status deployment/yamalieva-app
```

В ходе эксперимента успешно выполнено обновление
с версии 3.0 до 3.1 и последующий откат до версии 3.0.

После проверки отката тег образа версии 3.1 был внесён
в app-deployment.yaml отдельным коммитом.
Манифест был повторно применён к кластеру.

### Проверка отказоустойчивости

На Worker была остановлена служба:

```bash
sudo systemctl stop k3s-agent
```

Worker перешёл в состояние NotReady, при этом Master
остался в состоянии Ready.

Немедленного переноса подов на Master не наблюдалось.
Приложение продолжило отвечать на запросы через Master,
а эндпоинт /health подтвердил доступность PostgreSQL и Redis.

После выполнения команды:

```bash
sudo systemctl start k3s-agent
```

Worker вернулся в состояние Ready.

Эксперимент проверяет остановку агента Kubernetes,
а не полное физическое отключение узла.

### Особенности окружения

При запуске PostgreSQL возникла проблема с AppArmor:
процесс gosu зависал, а PostgreSQL не проходил readinessProbe.

Причина была выявлена с помощью журналов ядра dmesg.
В качестве временного решения для учебного окружения
контейнеру PostgreSQL назначен профиль AppArmor Unconfined.

Это ослабляет изоляцию конкретного контейнера и не является
рекомендуемой конфигурацией для production.

### Итоговое состояние

- Два узла Kubernetes в состоянии Ready.
- Четыре работающие реплики FastAPI.
- PostgreSQL и Redis доступны.
- Проверены балансировка, кэширование и хранение заметок.
- Выполнены Rolling Update и Rollback.
- Проверена реакция кластера на отключение Worker.
- Состояние манифеста в Git соответствует образу в кластере.
- Итоговая версия приложения — 3.1.
