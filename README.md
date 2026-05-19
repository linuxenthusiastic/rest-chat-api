# rest-chat-api

REST API asíncrona para una aplicación de mensajería tipo chat, construida con FastAPI y PostgreSQL.

## Stack

- **Python 3.12+**
- **FastAPI** — framework web asíncrono
- **SQLAlchemy 2.0** (async) — ORM con asyncpg como driver
- **PostgreSQL 16** — base de datos relacional
- **Pydantic v2** — validación y serialización
- **Docker + Docker Compose** — entorno reproducible
- **Nginx** — reverse proxy y servidor de estáticos

## Requisitos

- Docker 20.10+
- Docker Compose v2+
- Git

> No necesitás Python instalado localmente — todo corre dentro de los contenedores.

## Cómo levantarlo

1. Cloná el repositorio:

```bash
   git clone https://github.com/linuxenthusiastic/rest-chat-api.git
   cd rest-chat-api
```

2. Copiá el template de variables de entorno y editalo:

```bash
   cp .env.example .env
```

3. Levantá los servicios:

```bash
   docker compose up --build
```

4. La API queda disponible en `http://localhost:8000`.

   La documentación interactiva (Swagger UI) está en `http://localhost:8000/docs`.

## Estructura del proyecto

```
rest-chat-api/
├── app/                    # código de la aplicación
│   ├── main.py             # punto de entrada FastAPI
│   ├── core/               # configuración, conexión a DB
│   ├── models/             # modelos SQLAlchemy (tablas)
│   ├── schemas/            # modelos Pydantic (DTOs)
│   ├── repositories/       # acceso a datos
│   ├── services/           # lógica de negocio
│   └── api/                # routers (endpoints)
├── docker-compose.yml      # orquestación
├── Dockerfile              # imagen FastAPI
├── pyproject.toml          # dependencias y config
└── .env.example            # template de variables
```

## Estado

🚧 En desarrollo. Funcionalidades:

- [ ] CRUD de usuarios
- [ ] CRUD de chats
- [ ] Envío de mensajes
- [ ] Subida de archivos (avatars y recursos)
- [ ] Tests automatizados
- [ ] Nginx como reverse proxy

## Licencia

MIT
