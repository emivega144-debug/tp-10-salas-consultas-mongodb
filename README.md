# TP 10 - Consultas de reservas en MongoDB

Aplicación web y API REST, Express y MongoDB (Mongoose) para gestionar reservas de salas. Incorpora filtrado por sala, ordenamiento controlado, paginación y proyección de campos en el listado de la API (`GET /api/reservas`), manteniendo intactas las vistas HTML, el endpoint de estado y el CRUD completo.

## Instalación y puesta en marcha

1. Instalar las dependencias del proyecto:
   ```bash
   npm ci
   ```

2. Crear un archivo `.env` en la raíz del proyecto tomando como referencia `.env.example` y completar las credenciales privadas de MongoDB Atlas apuntando a la base `reservas_salas_u10`:
   ```env
   PORT=3000
   NODE_ENV=development
   MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u10?retryWrites=true&w=majority
   ```

3. Verificar el formato, el linter y la conexión a la base de datos:
   ```bash
   npm run check
   node --env-file=.env scripts/comprobar-conexion.js
   ```

4. Iniciar el servidor:
   ```bash
   node --env-file=.env src/index.js
   ```

## Contrato final de la API (`GET /api/reservas`)

El endpoint `GET /api/reservas` acepta únicamente los siguientes parámetros opcionales por query string:

* `sala`: texto no vacío con el nombre exacto de la sala (se recorta con `trim()`).
* `orden`: `estudiante` (predeterminado), `personas-asc` o `personas-desc`. En todos los casos se agrega `_id` ascendente como criterio de desempate.
* `pagina`: número entero entre `1` y `1000` (predeterminado: `1`).
* `limite`: número entero entre `1` y `20` (predeterminado: `2`).

Cualquier parámetro desconocido, repetido, vacío o fuera de rango devuelve `400 Bad Request`.

### Respuesta exitosa (`200 OK`)

```json
{
  "datos": [
    {
      "id": "6b0b21a2c3b44ab5e7b59254",
      "estudiante": "Bruno Ejemplo",
      "email": "bruno@example.com",
      "sala": "Sala Norte",
      "fecha": "2026-10-28",
      "turno": "Mañana",
      "personas": 1,
      "estado": "pendiente"
    }
  ],
  "pagina": 1,
  "limite": 2,
  "total": 4,
  "paginas": 2
}
```

### Rutas conservadas del sistema

* **Vistas HTML:** `GET /reservas`, `GET /reservas/nueva`, `POST /reservas`, `GET /reservas/:id`.
* **Estado del servicio:** `GET /estado` (devuelve el estado general y el total global de reservas).
* **CRUD API:** `GET /api/reservas/:id`, `POST /api/reservas`, `PUT /api/reservas/:id`, `PATCH /api/reservas/:id` y `DELETE /api/reservas/:id`.

## Solicitudes reproducibles en Postman

### 1. Datos iniciales cargados (`POST /api/reservas`)

Headers: `Content-Type: application/json`

```json
{
  "estudiante": "Ana Ejemplo",
  "email": "ana@example.com",
  "sala": "Sala Norte",
  "fecha": "2026-10-28",
  "turno": "Mañana",
  "personas": 2
}
```

Registros creados en la colección `reservas`:

* **Ana Ejemplo** (`Sala Norte`, 2 personas) — ID: `6b0b21a1c3b44ab5e7b59253`
* **Bruno Ejemplo** (`Sala Norte`, 1 persona) — ID: `6b0b21a2c3b44ab5e7b59254`
* **Carla Ejemplo** (`Sala Norte`, 2 personas) — ID: `6b0b21a2c3b44ab5e7b59255`
* **Diego Ejemplo** (`Sala Norte`, 3 personas) — ID: `6b0b21a2c3b44ab5e7b59256`
* **Elena Ejemplo** (`Sala Sur`, 1 persona) — ID: `6b0b21a2c3b44ab5e7b59257`
* **Fabian Ejemplo** (`Sala Multimedia`, 4 personas) — ID: `6b0b21a2c3b44ab5e7b59258`

### 2. Casos de consulta verificados

* `GET http://localhost:3000/api/reservas` -> `200 OK`, devuelve 2 reservas, `pagina: 1`, `limite: 2`, `total: 6`, `paginas: 3`.
* `GET http://localhost:3000/api/reservas?sala=Sala Norte&orden=personas-asc&pagina=1&limite=2` -> `200 OK`, devuelve Bruno (1) y Ana (2), `total: 4`, `paginas: 2`.
* `GET http://localhost:3000/api/reservas?sala=Sala Norte&orden=personas-asc&pagina=2&limite=2` -> `200 OK`, devuelve Carla (2) y Diego (3), `total: 4`, `paginas: 2`.
* `GET http://localhost:3000/api/reservas?sala=Sala Norte&pagina=3&limite=2` -> `200 OK`, `datos: []`, `total: 4`, `paginas: 2`.
* `GET http://localhost:3000/api/reservas?sala=Sala inexistente` -> `200 OK`, `datos: []`, `total: 0`, `paginas: 0`.
* `GET http://localhost:3000/api/reservas?pagina=0` / `?pagina=1.5` / `?limite=21` / `?sala=` / `?orden=otro` / `?select=email` / parámetros repetidos (`?pagina=1&pagina=2`) -> `400 Bad Request`.

## Decisión conceptual sobre relaciones de datos

Si incorporáramos información detallada de cada sala, una **sala** se describiría con atributos propios como `nombre`, `capacidadMaxima`, `ubicacion` y `equipamiento`, mientras que una **reserva** conservaría los datos del evento puntual: `estudiante`, `email`, `fecha`, `turno`, `personas`, `estado` y el vínculo con la sala. En este escenario conviene usar una **referencia** (`salaId`) hacia una colección `salas` en lugar de embeber todos sus datos en cada reserva, ya que múltiples reservas comparten la misma sala y, si cambia su capacidad o equipamiento, se actualiza en un único documento sin tener que modificar decenas de reservas existentes.