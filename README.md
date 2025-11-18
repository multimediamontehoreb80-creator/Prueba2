# Fresh project

App construida con Fresh (Deno) y Postgres.

## Requisitos

- Deno: <https://deno.land/manual/getting_started/installation>
- Docker y Docker Desktop (para Postgres con docker-compose)

## Ejecutar localmente

1. Copia/ajusta variables de entorno en `web_app/.env` (ya incluido):

```env
# Usar este archivo en tu app Fresh cuando trabajes en local
DB_HOST=127.0.0.1
DB_PORT=55432
DB_NAME=airbnb_db

# Usuario de solo lectura (según scripts init)
DB_USER=airbnb_reader
DB_PASSWORD=reader_local_strong_password

# Usuario de escritura (si lo necesitas)
DB_WRITER_USER=airbnb_writer
DB_WRITER_PASSWORD=writer_local_strong_password

# (Opcional) Modo de un solo usuario: si está en true o faltan credenciales de writer, se reutiliza DB_USER para escribir
# Usa escritor para crear reservas/facturas/pagos
DB_SINGLE_USER=false

# Clave de 32 bytes (Base64) para cifrado AES-GCM del PAN (simulación de pagos)
# Genera una y pégala aquí (no la subas al repo)
# PAYMENT_VAULT_KEY=<TU_CLAVE_BASE64_32B>
```

1. Levanta la base de datos con Docker Compose (desde `web_app/`):

```pwsh
# Arranca Postgres 16, crea el esquema y datos de ejemplo
docker compose up -d

# Espera a que esté healthy (opcional)
docker compose ps
```

Notas:

- Los scripts en `db/init/` crean el esquema, roles y datos de ejemplo
  automáticamente en el primer arranque.
- Si cambiaste contraseñas en `.env` o quieres re-inicializar, detén el
  contenedor y borra la carpeta `db/data` para que Docker vuelva a ejecutar los
  scripts:

```pwsh
docker compose down
Remove-Item -Recurse -Force .\db\data
docker compose up -d
```

1. Inicia la app en modo desarrollo (hot-reload):

```pwsh
deno task start
```

Esto ejecuta `dev.ts` y carga `.env` automáticamente. La app queda disponible
en:

- <http://localhost:8000>
  - Nota: si ves "Local: <http://localhost:8001/>" en la consola, usa ese
    puerto.

## Comandos útiles

- Lint/format/type-check:

```pwsh
deno task check
```

- Build estático y preview:

```pwsh
deno task build
deno task preview
```

## Consultar la base de datos con Docker

Formas prácticas de ejecutar consultas sin instalar psql en el host.

- Ejecutar una consulta y salir (dentro del contenedor):

```pwsh
# Como lector (solo SELECT)
docker exec -e PGPASSWORD=reader_local_strong_password -it airbnb-db psql -U airbnb_reader -d airbnb_db -c "SELECT 1;"

# Como superusuario (solo para desarrollo local)
docker exec -e PGPASSWORD=postgres -it airbnb-db psql -U postgres -d airbnb_db -c "SELECT 1;"
```

- Sesión interactiva de psql (dentro del contenedor):

```pwsh
docker exec -e PGPASSWORD=reader_local_strong_password -it airbnb-db psql -U airbnb_reader -d airbnb_db
```

- Cliente temporal psql (contenedor aparte en la misma red de docker-compose):

```pwsh
docker run --rm -it --network web_app_default -e PGPASSWORD=reader_local_strong_password postgres:16 psql -h db -p 5432 -U airbnb_reader -d airbnb_db -c "SELECT 1;"
```

- Desde el host usando el puerto publicado (ajusta al que tengas en
  docker-compose; por defecto 55432):

```pwsh
$env:PGPASSWORD="reader_local_strong_password"
psql -h 127.0.0.1 -p 55432 -U airbnb_reader -d airbnb_db -c "SELECT 1;"
```

## Problemas comunes

- Error al iniciar: "Error fatal al inicializar el pool de la base de datos"
  - Verifica que Postgres esté corriendo y que `.env` coincida con los usuarios
    creados por `db/init/02_roles_and_privileges.sql` (por defecto:
    `airbnb_reader/reader_local_strong_password`).
  - Si el contenedor ya existía con datos viejos, borra `db/data` y vuelve a
    levantar.
- En Windows, si la autenticación falla pese a credenciales correctas:
  - Usa `DB_HOST=127.0.0.1` en lugar de `localhost`.
  - El contenedor está mapeado por defecto al puerto `55432` en el host.
    Asegúrate de tener `DB_PORT=55432` en `.env`.
  - Si sospechas conflicto con otro Postgres local, cambia el puerto en
    `docker-compose.yml` (por ejemplo `55432:5432`) y actualiza `.env`.

## Estructura relevante

- `utils/db.ts`: inicializa un pool de Postgres y expone `query(...)` (lectura)
  y `transaction(...)` (escritura).
- `routes/index.tsx`: hace una consulta de lectura y renderiza listados.
- `routes/book/[id].tsx`: crea una reserva y genera una factura UNPAID, luego
  redirige a `/pay`.
- `routes/pay/index.tsx`: formulario de pago simulado y procesamiento seguro.
- `utils/crypto.ts`: utilidades de cifrado AES‑GCM y validaciones de tarjeta.
- `db/init/04_payment_vault.sql`: tabla segura `payment_cards` para guardar PAN
  cifrado.

## Conectar a Postgres externo (VM2)

Para desplegar con dos VMs (VM1: app, VM2: DB):

1. En VM1 (app), crea un `.env` tomando como base `.env.vm.sample` y ajusta:

```env
DB_HOST=<IP_VM2>
DB_PORT=5432
DB_NAME=airbnb_db
DB_USER=airbnb_reader
DB_PASSWORD=reader_local_strong_password
DB_WRITER_USER=airbnb_writer
DB_WRITER_PASSWORD=writer_local_strong_password
DB_SINGLE_USER=false
```

1. En VM2 (DB), habilita acceso remoto:

- `postgresql.conf`: `listen_addresses = '*'`
- `pg_hba.conf`: agrega una línea para permitir a la IP de VM1 usando SCRAM
  (ajusta la subred/IP):

```text
host  airbnb_db  airbnb_reader  <IP_VM1>/32  scram-sha-256
host  airbnb_db  airbnb_writer  <IP_VM1>/32  scram-sha-256
```

Reinicia Postgres tras cambios.

1. Firewall / Red

- Asegura que el puerto 5432 esté abierto en VM2 para conexiones desde VM1.
- Si usas Docker en VM2, expón 5432 en la VM2 (por ejemplo `-p 5432:5432`) y
  apunta desde VM1 a `<IP_VM2>:5432`.

1. Probar conectividad

Desde VM1, prueba con psql (opcional):

```pwsh
docker run --rm -e PGPASSWORD=reader_local_strong_password postgres:16 psql -h <IP_VM2> -U airbnb_reader -d airbnb_db -c "SELECT 1;"
```

Si responde `1`, la app podrá conectarse. Luego inicia la app en VM1 con
`deno task start`.

Notas:

- En local (una sola máquina), usamos `DB_HOST=127.0.0.1` y `DB_PORT=55432`
  porque el contenedor mapea ese puerto para evitar conflictos con otras
  instalaciones de Postgres.
- En VMs separadas, normalmente usarás `DB_PORT=5432` directamente en VM2.

## Modo rápido de desarrollo (1 solo usuario)

Si no quieres separar lectores y escritores en local, puedes activar un modo de
usuario único. Dos opciones:

1. Reutilizar el usuario de lectura también para escritura, sin tocar la BD:

```env
DB_SINGLE_USER=true
```

1. Usar el superusuario creado por Docker (más simple):

```env
DB_USER=postgres
DB_PASSWORD=postgres
DB_WRITER_USER=postgres
DB_WRITER_PASSWORD=postgres
```

Nota: Úsalo solo en desarrollo. En despliegues (por ejemplo, tus VMs del curso)
mantén usuarios separados.

---

## Pago simulado y controles de seguridad

Esta app implementa un flujo de pago “manual/simulado” para fines didácticos,
con salvaguardas para proteger datos sensibles.

Qué hace el flujo:

- Al reservar en `routes/book/[id].tsx` se crea una `booking` y una `invoice`
  con estado `UNPAID`, y se redirige a `/pay?invoice_id=...`.
- En `/pay` (`routes/pay/index.tsx`):
  - Valida número de tarjeta con algoritmo Luhn y fechas de expiración.
  - Detecta marca básica (Visa/Mastercard/Amex/Discover) y enmascara para UI.
  - Cifra el PAN (número completo) con AES‑GCM 256 en capa de aplicación.
  - Inserta (solo) PAN cifrado en `payment_cards` (sin CVV) y registra el pago
    como `SUCCESS` en `payments`.
  - Actualiza la `invoice` a `PAID`.

Controles de seguridad aplicados:

- Cifrado en reposo (app‑layer):
  - `utils/crypto.ts` usa WebCrypto AES‑GCM con una clave de 32 bytes provista
    por `PAYMENT_VAULT_KEY` en `.env`.
  - Se genera un IV aleatorio por operación (12 bytes). Se almacenan
    `pan_iv_b64` y `pan_cipher_b64` en `payment_cards`.
  - Requiere que la clave sea Base64 de 32 bytes; de lo contrario, la app no
    arranca.

- Minimización de datos:
  - Nunca se persiste el CVV/CVC (se usa solo para validación en memoria).
  - Se guarda `pan_last4` para identificación y `brand` para UX; el PAN completo
    solo va cifrado.

- Separación de privilegios (RBAC):
  - `airbnb_reader`: permisos de `SELECT` únicamente (no puede escribir en
    `bookings`, `payments`, `payment_cards`, etc.).
  - `airbnb_writer`: `SELECT, INSERT, UPDATE, DELETE` en esquema `public` y
    acceso a secuencias. Es el único rol de app que puede registrar
    reservas/pagos.
  - Por diseño, la ruta `/pay` usa `transaction(...)` (pool de escrituras), que
    se conecta con `airbnb_writer` cuando `DB_SINGLE_USER=false`.

- Aislamiento de tabla sensible:
  - `db/init/04_payment_vault.sql` crea `payment_cards` y no otorga permisos de
    lectura al rol lector.
  - Únicamente el rol escritor tiene permisos de modificación (y, si se requiere
    lectura para reintentos, se recomienda exponer vistas/funciones controladas,
    no el PAN).

- Claves y secretos:
  - `PAYMENT_VAULT_KEY` debe ser distinta por entorno y mantenerse fuera del
    control de versiones.
  - En producción, almacénala en un gestor de secretos (ej. variables de entorno
    del orquestador, Vault, etc.).

Límites (para el curso):

- Este flujo no integra un procesador real ni realiza cobros. Es para demostrar
  un diseño seguro de manejo de PAN.
- En producción, usa siempre HTTPS/TLS de extremo a extremo y preferiblemente
  tokeniza con un PSP (Stripe/Adyen/etc.).

### Cómo probar el pago simulado

1. Asegúrate de tener `PAYMENT_VAULT_KEY` en `.env` (32 bytes Base64). Puedes
   generar una en PowerShell:

   ```pwsh
   $bytes = New-Object byte[] 32
   [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
   [Convert]::ToBase64String($bytes)
   ```

2. Si tu base ya existía antes, aplica la migración de la bóveda de tarjetas una
   vez:

   ```pwsh
   docker compose exec -T db psql -U postgres -d airbnb_db -f /docker-entrypoint-initdb.d/04_payment_vault.sql
   ```

3. Arranca la app y haz una reserva. Serás redirigido a `/pay`.

4. Ingresa una tarjeta de prueba (por ejemplo, 4111 1111 1111 1111) con
   vencimiento futuro y CVV de 3–4 dígitos.

5. Verifica en la DB:

   ```pwsh
   docker exec -e PGPASSWORD=postgres -it airbnb-db psql -U postgres -d airbnb_db -c "SELECT invoice_id,status FROM invoices ORDER BY invoice_id DESC LIMIT 5;"
   docker exec -e PGPASSWORD=postgres -it airbnb-db psql -U postgres -d airbnb_db -c "SELECT payment_id,invoice_id,status FROM payments ORDER BY payment_id DESC LIMIT 5;"
   docker exec -e PGPASSWORD=postgres -it airbnb-db psql -U postgres -d airbnb_db -c "\d+ payment_cards"
   ```

Deberías ver la factura en `PAID`, un `payment` `SUCCESS`, y la definición de
`payment_cards` con columnas `pan_iv_b64` y `pan_cipher_b64`.
