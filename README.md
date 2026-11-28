# Pilgrim API Gateway - LAIKA Club (pilgrim)

Puerta de enlace perimetral (API Gateway), enrutador asincrono y proxy inverso centralizado para el ecosistema distribuido de LAIKA Club.

---

## 1. Descripcion General

`Pilgrim` (version `2.0.0` definida en `pilgrim/main.py`) constituye el punto unico de entrada en el puerto `8000` para la infraestructura de microservicios de LAIKA Club.

Recibe las peticiones HTTP REST de la web publica (`src/`), las aplicaciones web desacopladas por rol (`laika-admin`, `laika-gestor`, `laika-operador`), el dashboard analitico (`matis-solid`) y la aplicacion movil (`LaikaMobil`), reenviandolas a cada microservicio interno mediante `httpx` segun dominio y rol.

---

## 2. Stack Tecnologico

Dependencias declaradas en `pilgrim/requirements.txt`:

- **Framework Web**: `fastapi>=0.110.0`
- **Servidor ASGI**: `uvicorn[standard]>=0.28.0`
- **Cliente HTTP Asincrono (Proxy Inverso)**: `httpx>=0.27.0`
- **Driver MySQL**: `pymysql>=1.1.0` (consultas directas de contingencia, como anuncios activos)
- **Monitoreo de Sistema**: `psutil>=5.9.0`
- **Variables de Entorno**: `python-dotenv>=1.0.0`

---

## 3. Mapa de Enrutamiento y Microservicios

Pilgrim registra 5 paquetes de routers modulares en `pilgrim/main.py` (`admin_router`, `auth_router`, `gestor_router`, `operador_router`, `public_router`) y configura las siguientes URLs destino en `pilgrim/core/config.py`:

| Dominio / Prefijo | Microservicio Destino | Tecnologia | Puerto Interno |
| :--- | :--- | :--- | :--- |
| `/api/auth/*` | `laika_auth` | Java 17 / Spring Boot | 8101 |
| `/api/admin/*`, `/api/database/*`, `/api/ads/*`, `/api/config/*`, `/api/restore-audit/*`, `/api/monitoring/*` | `laika_admin` | Java 17 / Spring Boot | 8102 |
| `/api/stats/*`, `/api/stats/manager/*`, `/api/stats/staff/*` | `laika_stats` | Java 17 / Spring Boot | 8103 |
| `/api/events/*`, `/api/venues/*`, `/api/manager/*` | `laika_events` | Java 17 / Spring Boot | 8201 |
| `/api/tickets/*`, `/api/payments/*`, `/api/refunds/*`, `/api/staff/*` | `laika_tickets` | Java 17 / Spring Boot | 8202 |
| `/api/merchandise/*` | `laika_merchandise` | Java 17 / Spring Boot | 8203 |
| Wearables (configurado en `SERVICES["wearables"]`) | `wearables_backend` (modulo parcial, no activo en Docker Compose) | TypeScript / Node.js | 8204 |
| `/api/achievements/*` | `laika_achievements` | Java 17 / Spring Boot | 8301 |
| `/api/analytics/*` | `laika_analytics` | Java 17 / Spring Boot | 8302 |
| `/api/analytics/ml/*`, `/api/analytics/matis/*`, `/api/analytics/vault/*` | `analytics_bigdata` | Python / FastAPI / PySpark | 8303 |

Endpoints propios del gateway:
- `GET /`: Estado del gateway, mapa de prefijos por rol y diccionario `target_services`.
- `GET /api/health`: Verificacion de salud (`{"status": "healthy", "service": "pilgrim"}`).

---

## 4. Seguridad, CORS y Registro de Logs

1. **CORS Universal (`CORSMiddleware`)**:
   - Configurado con `allow_origin_regex=".*"`, `allow_credentials=True`, `allow_methods=["*"]` y `allow_headers=["*"]`, permitiendo llamadas autenticadas desde los puertos locales (3000, 3010, 3020, 3030, 3040) y entornos desplegados.
2. **Middleware de Logging HTTP (`log_requests_middleware`)**:
   - Intercepta cada peticion y escribe en `tiradero/logpruebas/`:
     - `api_gateway.log`: Marca de tiempo, metodo HTTP, ruta, codigo de estado, latencia en milisegundos e IP cliente.
     - `errores_sistema.log`: Respuestas `4xx`/`5xx` y trazas completas ante excepciones no controladas.

---

## 5. Estructura del Modulo

```text
pilgrim/
├── core/
│   ├── __init__.py
│   ├── cache.py             # Cache en memoria de respuestas
│   ├── config.py            # Carga de variables de entorno y mapa SERVICES
│   └── proxy.py             # Motor HTTPX para reenvio de peticiones y respuestas
├── data/                    # Datos auxiliares del gateway
├── routers/
│   ├── __init__.py          # Exporta admin_router, auth_router, gestor_router, operador_router, public_router
│   ├── admin/               # ads.py, audit.py, b2b.py, config.py, content.py, database.py, monitoring.py, router.py, users.py
│   ├── auth/                # router.py
│   ├── gestor/              # router.py
│   ├── operador/            # router.py
│   └── public/              # achievements.py, analytics.py, events.py, merchandise.py, router.py, stats.py, support.py, tickets.py, uploads.py
├── Dockerfile               # Imagen Docker del gateway
├── main.py                  # Aplicacion FastAPI, middlewares y registro de routers
├── requirements.txt         # Dependencias Python
├── run_pilgrim.py           # Lanzador local con Uvicorn
└── test_gateway.py          # Script de pruebas del gateway
```

---

## 6. Variables de Entorno

Definidas y leidas en `pilgrim/core/config.py`:

| Variable | Descripcion | Valor Predeterminado |
| :--- | :--- | :--- |
| `PILGRIM_HOST` | Direccion de enlace del servidor | `0.0.0.0` |
| `PILGRIM_PORT` | Puerto de escucha | `8000` |
| `PILGRIM_PROXY_TIMEOUT` | Timeout de reenvio a microservicios | `35.0` (segundos) |
| `PILGRIM_CACHE_TTL` | TTL para cache en memoria | `60` (segundos) |
| `MYSQL_HOST` | Host de MySQL para consultas de contingencia | `127.0.0.1` |
| `MYSQL_USER` | Usuario MySQL | `root` |
| `MYSQL_PASSWORD` | Contrasena MySQL | `""` |
| `MYSQL_DATABASE` | Base de datos MySQL | `laika_club` |
| `AUTH_SERVICE_URL` | URL de `laika_auth` | `http://127.0.0.1:8101` |
| `ADMIN_SERVICE_URL` | URL de `laika_admin` | `http://127.0.0.1:8102` |
| `STATS_SERVICE_URL` | URL de `laika_stats` | `http://127.0.0.1:8103` |
| `EVENTS_SERVICE_URL` | URL de `laika_events` | `http://127.0.0.1:8201` |
| `TICKETS_SERVICE_URL` | URL de `laika_tickets` | `http://127.0.0.1:8202` |
| `MERCHANDISE_SERVICE_URL` | URL de `laika_merchandise` | `http://127.0.0.1:8203` |
| `WEARABLES_SERVICE_URL` | URL configurada de wearables | `http://127.0.0.1:8204` |
| `ACHIEVEMENTS_SERVICE_URL` | URL de `laika_achievements` | `http://127.0.0.1:8301` |
| `ANALYTICS_SERVICE_URL` | URL de `laika_analytics` | `http://127.0.0.1:8302` |
| `ANALYTICS_BIGDATA_SERVICE_URL` (o `ANALYTICS_BIGDATA_URL`) | URL de `analytics_bigdata` | `http://127.0.0.1:8303` |

---

## 7. Instalacion y Ejecucion

### Instalacion de Dependencias
```bash
pip install -r pilgrim/requirements.txt
```

### Ejecucion Local
Desde la raiz del repositorio `LaikaClub`:
```bash
.venv\Scripts\python.exe pilgrim\run_pilgrim.py
```
O mediante Uvicorn desde la raiz del repositorio:
```bash
uvicorn pilgrim.main:app --host 0.0.0.0 --port 8000 --reload
```

### Ejecucion en Docker
Desde la raiz del proyecto:
```bash
docker compose up -d gateway
```

### Verificacion de Estado
- Salud del servicio: `http://localhost:8000/api/health`
- Catalogo de rutas y destinos: `http://localhost:8000/`
- Documentacion OpenAPI: `http://localhost:8000/docs`
