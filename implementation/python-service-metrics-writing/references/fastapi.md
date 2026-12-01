# FastAPI

В фабрике приложения создать реестр и HTTP-коллектор. Добавить точный
HTTP-маршрут с ASGI-экспортёром `make_asgi_app(registry=registry)`.
Шаблон Users использует экземпляр ASGI callable, оборачивающий экспортёр,
как endpoint у `starlette.routing.Route` с `methods=("GET",)`.
Добавить Route в роутер API и передать его приложению. Настройки пути и
включения в OpenAPI брать из контракта. Проверить URL с внешним префиксом
ASGI и без него.

Для измерений использовать ASGI middleware. Отфильтровать запросы к пути
экспорта с учётом `root_path` и пропустить scope других типов. Увеличить
gauge перед передачей запроса приложению. Обернуть `send`, зафиксировать
HTTP-код при успешной передаче `http.response.start`. В `finally`
освободить gauge и записать итог, если он известен. Положение middleware
относительно обработки исключений выбрать так, чтобы оно видело итоговый
код ответа, который входит в контракт.

Брать имя маршрута из результата маршрутизации после вызова приложения.
Для нераспознанного маршрута использовать предусмотренное контрактом
фиксированное значение. В Users это `unmatched`. Для произвольных методов
использовать согласованную нормализацию. В Users точный код идёт в счётчик,
класс кода идёт в гистограмму. Проверить 2xx, контролируемый отказ, отсутствие
маршрута и запросы с разными ID к одному шаблону.

Шаблон подключения точного пути из Users:

```python
from fastapi import APIRouter
from prometheus_client import CollectorRegistry, make_asgi_app
from starlette.routing import Route
from starlette.types import Receive, Scope, Send


class MetricsEndpoint:
    def __init__(self, registry: CollectorRegistry) -> None:
        self._app = make_asgi_app(registry=registry)

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        await self._app(scope, receive, send)


def create_metrics_router(path: str, registry: CollectorRegistry) -> APIRouter:
    return APIRouter(
        routes=[
            Route(
                path,
                MetricsEndpoint(registry),
                methods=("GET",),
                include_in_schema=False,
            )
        ]
    )
```
