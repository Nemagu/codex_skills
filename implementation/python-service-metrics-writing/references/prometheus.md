# Коллекторы и экспорт prometheus-client

Реестр принадлежит точке сборки. Коллектор отвечает за перевод исхода
операции в наблюдения. Шаблон ниже соответствует подходу Users для фоновой
задачи без метки subject. Имена, исходы и пороги брать из целевого контракта.

```python
from prometheus_client import CollectorRegistry, Counter, Gauge, Histogram


class WorkerMetrics:
    def __init__(
        self, registry: CollectorRegistry, *, buckets: tuple[float, ...]
    ) -> None:
        self.total = Counter(
            "worker_tasks_total",
            "Completed worker tasks",
            ("result",),
            registry=registry,
        )
        self.duration = Histogram(
            "worker_task_duration_seconds",
            "Worker task duration",
            ("result",),
            buckets=buckets,
            registry=registry,
        )
        self.in_progress = Gauge(
            "worker_tasks_in_progress",
            "Worker tasks currently in progress",
            registry=registry,
        )

    def record_result(self, result: str, duration: float) -> None:
        self.total.labels(result=result).inc()
        self.duration.labels(result=result).observe(duration)
```

В composition создать `registry = CollectorRegistry()`, затем
`metrics = WorkerMetrics(registry, buckets=...)`. Передать `metrics` во входную
точку операции и `registry` в `make_asgi_app(registry=registry)` или
`make_wsgi_app(registry=registry)`. Модель collector и типы исходов
адаптировать под сервис. Для итоговых меток передавать результат после операции,
для активных замеров обычно достаточно общей gauge без итоговой метки.

Использовать инструмент клиента для формата и заголовков экспорта. В тесте
можно читать `registry.get_sample_value(...)` для диагностики и разбирать
ответ HTTP через `prometheus_client.parser` для проверки внешнего контракта.
Проверять имена опубликованных рядов, включая `_total` для Counter и
`_bucket`, `_count`, `_sum` для Histogram. При необходимости поднимать
несколько реестров явно. Для нескольких процессов за одним слушателем
учитывать ограничения [multiprocess mode](https://prometheus.github.io/client_python/multiprocess/).

[Документация prometheus-client](https://prometheus.github.io/client_python/).

Если локально доступен Users, брать каркас из
`users/backend/repo/src/infrastructure/metrics/prometheus/`, сборку API и
адаптеров из `src/composition/`, а lifecycle и HTTP-слушатель фоновых
процессов из `src/presentation/background/`. Пути внутри клона приведены
от корня Users. Переносить только файлы и фрагменты, которые соответствуют
контракту и способу запуска целевого сервиса.
