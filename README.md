# ДЗ по теме 25 

## Как запустить

```bash
docker compose up -d
```

Проверка запущенных сервисов:

```bash
docker compose ps
```

## Адреса сервисов

- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

## Данные для входа в Grafana

Берутся из файла `.env`:

- login: `admin_demo`
- password: `demo_password_123`

## Как выполнить шаги в Grafana

1. Открыть Grafana
2. Войти под суперпользователем из `.env`
3. Добавить Data Source типа **Prometheus**
4. Указать URL:

```text
http://prometheus:9090
```

5. Создать Dashboard
6. Добавить панель с запросом:

```promql
increase(prometheus_http_requests_total{handler="/api/v1/query_range"}[1m])
```