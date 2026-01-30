# Ejemplo API con Restify + Redis

Proyecto minimal que expone una API REST con Restify y guarda datos en Redis.

Requisitos
- Node.js 18+ (recomendado)
- Redis (local o remoto)

Instalación

1. Instalar dependencias

```bash
cd /Users/andersonsinche/ejemplo-api
npm install
```

2. Levantar Redis (local) — por ejemplo con Homebrew:

```bash
brew install redis
brew services start redis
```

Uso

- Variable opcional: `REDIS_URL` para conectar a Redis remoto. Ejemplo: `redis://:password@host:6379/0`.
- Puerto: `PORT` (por defecto 3000)

Ejemplos

Guardar datos (POST):

```bash
curl -X POST http://localhost:3000/data \
  -H "Content-Type: application/json" \
  -d '{"key":"mi-clave","value":{"nombre":"Anderson","edad":30}}'

# Respuesta esperada: { "key": "mi-clave" }
```

Guardar sin clave (genera uuid):

```bash
curl -X POST http://localhost:3000/data \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Anderson","edad":30}'

# Respuesta: { "key": "<uuid>" }
```

Leer dato (GET):

```bash
curl http://localhost:3000/data/mi-clave

# Respuesta: { "key":"mi-clave","value":{...} }
```

Eliminar dato (DELETE):

```bash
curl -X DELETE http://localhost:3000/data/mi-clave

# Respuesta: { "key":"mi-clave","removed":true }
```

Notas
- Los valores se almacenan en Redis como JSON stringificado.
- Para producción considere añadir autenticación, validación y TTLs según necesidad.
