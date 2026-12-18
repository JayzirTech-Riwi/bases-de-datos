# PostgreSQL con Docker

Levanta una base de datos PostgreSQL local con Docker Compose.

## Archivos

| Archivo | Descripción |
|---|---|
| [`docker-compose.yml`](docker-compose.yml) | Definición del servicio |
| [`.env.example`](.env.example) | Variables de entorno de ejemplo |

## Cómo ejecutar

```bash
cp .env.example .env
docker compose up -d
```

Completa `.env` con tus datos antes de arrancar y no lo subas al repositorio.
