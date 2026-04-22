# products-app-ms

Monorepo con microservicios **NestJS** comunicados por **NATS**:

- **`client-gateway`**: API HTTP (expone endpoints y delega por NATS).
- **`products-ms`**: microservicio de productos (DB SQLite con Prisma).
- **`orders-ms`**: microservicio de órdenes (DB PostgreSQL con Prisma).
- **`nats-server`**: broker de mensajería para la comunicación.

## Levantar todo con Docker

Requisitos: Docker Desktop (con Compose).

Desde la carpeta `products-app-ms/`:

```bash
docker compose up --build
```

Para reconstruir limpio si venís de errores de dependencias/binarios:

```bash
docker compose build --no-cache
docker compose up
```

## `up -d` vs `up -d --build`

- **`docker compose up -d`**: levanta los contenedores en segundo plano (detached). **No fuerza** rebuild de imágenes.
- **`docker compose up -d --build`**: además de levantar en segundo plano, **construye/reconstruye** las imágenes antes de arrancar.

Nota: **`docker compose -d --build` no es un comando válido**; falta el subcomando `up`.

## Puertos (por defecto)

- **Gateway**: `http://localhost:3000`
- **Products MS**: `3001` (microservicio; no es HTTP)
- **Orders MS**: `3002` (microservicio; no es HTTP)
- **Postgres (orders-db)**: `localhost:5433` → contenedor `5432`
- **NATS**: `4222` (clientes), `8222` (monitoring)

## Nota rápida sobre NATS

Si el gateway muestra `EmptyResponseException` (no subscribers), significa que el microservicio correspondiente **no está levantado** o no está suscripto al patrón esperado en NATS.
