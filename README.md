# Mandao

Domicilios asistidos por IA: el cliente pide hablando o escribiendo, el restaurante acepta y el repartidor entrega, todo visible en un mapa.

- `mandao-api`: API REST en Laravel con PostgreSQL y Sanctum.
- `mandao-web`: SPA con React y Vite.
- `mandao-mobile`: app móvil con Expo (React Native).

## Arranque

```bash
cp mandao-api/.env.example mandao-api/.env   # y define DB_PASSWORD
(cd mandao-api && composer install)             # Sail vive en vendor/
docker compose up -d
docker compose exec -u sail laravel.test php artisan key:generate
docker compose exec -u sail laravel.test php artisan migrate
```

La API queda en http://localhost:8000.
