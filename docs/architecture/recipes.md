# Recetas — modelo de datos (Etapa 03)

## Estado

🟡 En construcción — schema escrito, migración pendiente.

---

## Última actualización

2026-11-27

---

## Objetivo

Documentar las cuatro tablas de la etapa 03, qué significa cada columna y cada
atributo de Prisma, con un ejemplo de los datos que se guardan. Sirve para
implementar el módulo sin tener que interpretar el schema.

La fuente de verdad del comportamiento es
[`docs/specs/stage-03-recipes.md`](../specs/stage-03-recipes.md); este documento
explica el almacenamiento.

---

## Contexto

Cuatro tablas, con responsabilidades separadas:

| Tabla | Guarda | Se borra cuando |
|---|---|---|
| `recipes` | La receta del usuario, generada o manual | El usuario la borra o se borra la cuenta |
| `recipe_generation_caches` | Recetas generadas reutilizables | Vence a los 30 días |
| `generation_quotas` | Cuántas generaciones usó cada usuario cada día | Se borra la cuenta |
| `generation_requests` | Respuestas ya entregadas, por `Idempotency-Key` | Vence a las 24 horas |

Ninguna guarda datos derivados: `allergenWarnings`, `nutritionDisclaimer`, el
resto de la cuota y `cacheHit` se calculan en el momento y no se persisten.

---

## Glosario de atributos de Prisma

| Atributo | Qué hace |
|---|---|
| `@id` | Marca la columna como clave primaria |
| `@default(uuid())` | Si no se envía un valor, el cliente de Prisma genera un UUID v4. No lo genera la base |
| `@default(now())` | Usa la fecha y hora actual |
| `@default(false)` / `@default(0)` | Valor inicial si no se envía nada |
| `@db.Uuid` | Tipo de la columna en Postgres: `uuid` |
| `@db.VarChar(n)` | `varchar(n)`: texto con límite, validado por la base |
| `@db.Text` | `text`: sin límite de longitud |
| `@db.Date` | `date`: solo día, sin hora |
| `String?` | La columna acepta `NULL` |
| `String[]` | Array nativo de Postgres (`text[]`) |
| `Json` | Columna `jsonb` en Postgres |
| `@map("x")` | Nombre de la columna en la base. El cliente de Prisma sigue usando el nombre en camelCase |
| `@@map("x")` | Nombre de la tabla en la base |
| `@unique` | Índice único sobre una columna |
| `@@unique([a, b])` | Índice único compuesto: la combinación no se repite |
| `@@index([a, b])` | Índice común, para acelerar búsquedas y ordenamientos |
| `@updatedAt` | El cliente de Prisma la actualiza en cada `update`. No es un trigger de la base |
| `@relation(...)` | Declara la relación y qué columna es la clave foránea |
| `onDelete: Cascade` | Si se borra el registro padre, se borran los hijos |
| `onDelete: SetNull` | Si se borra el padre, la clave foránea del hijo queda en `NULL` |

---

## Relaciones

```
User 1 ──── N recipes
User 1 ──── N generation_quotas
User 1 ──── N generation_requests
recipe_generation_caches 1 ──── N recipes   (opcional, onDelete: SetNull)
```

`recipe_generation_caches` no tiene `userId`: es compartida entre usuarios. Por
eso la clave incluye la dieta y los alérgenos resueltos, y no la identidad del
usuario.

---

## `recipes`

| Columna | Tipo | Regla | Ejemplo |
|---|---|---|---|
| `id` | uuid | PK | `3f1b2c9e-8a54-4c0b-9b1e-2f0d5c7a1b44` |
| `user_id` | uuid | FK a `users`, `Cascade` | `a1d7...` |
| `title` | varchar(120) | 3 a 120 caracteres | `Tortilla de papas` |
| `description` | varchar(500) | opcional | `Tortilla clásica de cuatro huevos.` |
| `servings` | int | 1 a 12; la validación real va en el DTO | `2` |
| `prep_time_minutes` | int | 0 a 1440, obligatorio | `15` |
| `cook_time_minutes` | int | 0 a 1440, obligatorio | `25` |
| `tags` | text[] | hasta 10, en minúsculas | `{española,sin gluten}` |
| `ingredients` | jsonb | array de ingredientes | ver abajo |
| `steps` | jsonb | array de strings | ver abajo |
| `nutrition` | jsonb | objeto de siete campos o `null` | ver abajo |
| `image_url` | text | siempre `null` en esta etapa | `null` |
| `is_favorite` | boolean | default `false` | `false` |
| `source` | enum | `generated` o `manual` | `generated` |
| `generation_id` | uuid | FK opcional a la caché, `SetNull` | `9c02...` |
| `created_at` | timestamp | al crear | `2026-11-27T14:03:11.482Z` |
| `updated_at` | timestamp | en cada `update` | `2026-11-27T14:20:05.117Z` |

`source` se guarda en minúsculas por el `@map` del enum. En el código de Prisma
se escribe `RecipeSource.GENERATED`.

`prep_time_minutes` y `cook_time_minutes` no tienen `@default` a propósito: si
faltan, la inserción falla. Un default de 40 minutos inventaría un dato que
nadie declaró.

`generation_id` usa `SetNull` y no `Cascade` porque la receta guardada es del
usuario: si la entrada de caché vence y se borra, la receta tiene que
sobrevivir, solo pierde la referencia.

`@@index([userId, createdAt])` cubre el listado: filtra por dueño y ordena por
fecha.

### Ejemplo de fila

| Columna | Valor |
|---|---|
| `title` | `Tortilla de papas` |
| `servings` | `2` |
| `prep_time_minutes` | `15` |
| `cook_time_minutes` | `25` |
| `tags` | `["española", "sin gluten"]` |
| `is_favorite` | `false` |
| `source` | `generated` |

### `ingredients`

```json
[
  { "name": "papa", "quantity": 500, "unit": "g" },
  { "name": "huevo", "quantity": 4, "unit": null },
  { "name": "sal", "quantity": null, "unit": null }
]
```

`quantity: null` con `unit: null` significa "al gusto". `quantity: 4` con
`unit: null` significa cuatro unidades ("4 huevos"). La combinación
`quantity: null` con `unit: "g"` es inválida y el DTO la rechaza.

### `steps`

```json
[
  "Pelar y cortar las papas en láminas finas.",
  "Freír las papas 8–10 min, hasta que estén tiernas.",
  "Batir los huevos, mezclar y cuajar en la sartén 4–5 min por lado."
]
```

El orden es la posición en el array. No hay campo `order` porque el array ya lo
expresa, y evita el caso de órdenes repetidos o salteados.

### `nutrition`

```json
{
  "calories": 380,
  "proteinGrams": 18,
  "carbsGrams": 32,
  "fatGrams": 20,
  "fiberGrams": 3,
  "sugarGrams": 2,
  "sodiumMg": 620
}
```

Los siete campos son obligatorios dentro del objeto. Cero es válido. Se guarda
sodio y no sal: la sal es sodio × 2.5.

Por qué `jsonb` y no tablas hijas: una receta se lee y se escribe completa, y
nunca se consulta "todas las recetas que tengan tomate". El costo aparece en la
etapa 05, cuando la lista de compras necesite agregar por ingrediente; ahí se
migra.

---

## `recipe_generation_caches`

| Columna | Tipo | Regla | Ejemplo |
|---|---|---|---|
| `id` | uuid | PK | `9c02b1f0-...` |
| `cache_key` | varchar(255) | única; hash de la entrada | `dab208f2ff23...` |
| `payload` | jsonb | la receta generada, sin `id` | ver abajo |
| `provider` | varchar(50) | default `groq` | `groq` |
| `model` | varchar(50) | modelo exacto usado | `gpt-oss-120b` |
| `hit_count` | int | veces reutilizada | `3` |
| `created_at` | timestamp | inicio del vencimiento (30 días) | `2026-11-27T14:03:11.482Z` |
| `updated_at` | timestamp | último cambio | `2026-11-27T18:11:02.004Z` |

### Cómo se arma `cache_key`

Primero se arma un texto canónico con todo lo que define la respuesta:

```
dishName|tortilla de papas|maxTime=30|occ=cena|servings=2|diet=vegetariano|allergens=lactosa
```

Después se aplica SHA-256 y se guarda el hexadecimal (64 caracteres):

```
dab208f2ff2347b5078f391b27b8e078abb239ca6d7adc1f67f41a05275325
```

El texto original no se guarda: alcanza con el hash para buscar. Los textos se
normalizan antes (minúsculas, sin tildes, sin espacios extra) para que
`Tortilla` y `tortilla ` den la misma clave.

`diet` y `allergens` son los **efectivos**: si el pedido no los envía, se usan
los del perfil; si los envía, esos. Dos usuarios con dietas distintas nunca
comparten fila.

### Ejemplo de `payload`

```json
{
  "title": "Tortilla de papas",
  "description": "Tortilla clásica de cuatro huevos.",
  "servings": 2,
  "prepTimeMinutes": 15,
  "cookTimeMinutes": 25,
  "tags": ["española", "sin gluten"],
  "ingredients": [{ "name": "papa", "quantity": 500, "unit": "g" }],
  "steps": ["Pelar y cortar las papas en láminas finas."],
  "nutrition": { "calories": 380, "proteinGrams": 18, "carbsGrams": 32, "fatGrams": 20, "fiberGrams": 3, "sugarGrams": 2, "sodiumMg": 620 }
}
```

No incluye `id`, `userId`, `source` ni fechas: es un borrador. Al guardarlo se
crea una fila en `recipes` con `generation_id` apuntando a esta entrada.

### Por qué `hit_count`

Es la métrica que dice si la caché sirve. Si después de un mes casi todas las
filas tienen `hit_count = 0`, la clave está demasiado específica o los usuarios
piden cosas distintas y la tabla solo ocupa espacio.

---

## `generation_quotas`

| Columna | Tipo | Regla | Ejemplo |
|---|---|---|---|
| `id` | uuid | PK | `b71d...` |
| `user_id` | uuid | FK a `users`, `Cascade` | `a1d7...` |
| `quota_date` | date | día en UTC, sin hora | `2026-11-27` |
| `current_count` | int | generaciones usadas | `4` |
| `created_at` | timestamp | primera generación del día | `2026-11-27T08:12:44.120Z` |
| `updated_at` | timestamp | último consumo | `2026-11-27T19:40:09.771Z` |

`@@unique([userId, quotaDate])` garantiza una fila por usuario y día. Eso
permite consumir con un `UPSERT` atómico, sin leer primero:

```ts
await prisma.generationQuota.upsert({
  where: { userId_quotaDate: { userId, quotaDate } },
  create: { userId, quotaDate, currentCount: 1 },
  update: { currentCount: { increment: 1 } },
});
```

Dos peticiones simultáneas no pueden leer el mismo contador y escribir 5 las
dos: la base resuelve el incremento.

### Ejemplos

| user_id | quota_date | current_count |
|---|---|---|
| `a1d7...` | `2026-11-27` | `4` |
| `a1d7...` | `2026-11-28` | `0` |
| `f9c2...` | `2026-11-27` | `10` |

La tercera fila está agotada: la siguiente petición responde `429` sin llamar al
modelo. La segunda es de otro día: el corte es a las 00:00 UTC, y como la fecha
es parte de la clave, el día nuevo arranca en cero sin borrar nada.

`quota_date` se calcula siempre en UTC, no en la zona del usuario. Si un día se
quiere cuota por zona horaria, hay que agregar la zona a la clave.

---

## `generation_requests`

| Columna | Tipo | Regla | Ejemplo |
|---|---|---|---|
| `id` | uuid | PK | `7e0f...` |
| `user_id` | uuid | FK a `users`, `Cascade` | `a1d7...` |
| `idempotency_key` | varchar(255) | la cabecera del cliente | `8f1c2a90-...` |
| `request_hash` | text | SHA-256 del cuerpo canónico | `3d807901da6e...` |
| `response` | jsonb | la respuesta entregada | ver abajo |
| `created_at` | timestamp | inicio de la ventana (24 h) | `2026-11-27T14:03:11.490Z` |
| `updated_at` | timestamp | sin uso lógico | idem |

`@@unique([userId, idempotencyKey])`: la clave es única **por usuario**. Dos
usuarios distintos pueden mandar la misma clave sin chocar.

`request_hash` es el SHA-256 del cuerpo serializado de forma estable (mismas
claves, mismo orden). Ejemplo del cuerpo:

```json
{ "dishName": "Tortilla de papas", "maxTimeMinutes": 30, "occasion": "cena", "servings": 2, "diet": ["vegetariano"] }
```

y su hash:

```
3d807901da6e789886b85b73f81bdaf8852d945438a5f3eadf09f1e0f60a59df
```

### Los tres casos

| Petición | Resultado |
|---|---|
| Misma clave, mismo `request_hash`, dentro de 24 h | Devuelve `response` guardada, `200`, sin consumir cuota |
| Misma clave, `request_hash` distinto | `409`, no consume cuota |
| Clave nueva, o la fila ya venció | Genera de nuevo y consume cuota |

Sin `request_hash` no se puede distinguir el segundo caso del primero, y el
cliente recibiría una receta que no pidió.

### Ejemplo de `response`

```json
{
  "generationId": "9c02b1f0-...",
  "cacheHit": false,
  "recipe": { "title": "Tortilla de papas", "servings": 2 },
  "quota": { "used": 4, "limit": 10, "remaining": 6, "resetsAt": "2026-11-28T00:00:00.000Z" }
}
```

Se guarda la respuesta completa, incluida la cuota tal como se informó. Si se
repite la petición, el cliente recibe lo mismo que la primera vez, aunque su
cuota ya haya cambiado. Es el precio de la idempotencia: la respuesta es
idéntica o no es idempotente.

---

## Datos que no se guardan

| Dato | Por qué |
|---|---|
| `allergenWarnings` | Depende del perfil actual. Si el usuario cambia sus alérgenos, las advertencias de todas sus recetas cambian. Se calcula al leer |
| `nutritionDisclaimer` | Es un texto fijo. Guardarlo por receta lo duplicaría miles de veces |
| `remaining` y `resetsAt` de la cuota | Se derivan de `current_count`, del límite y de la fecha |
| `cacheHit` | Se conoce en el momento de la respuesta, no tiene sentido después |

---

## Limpieza

| Tabla | Regla | Cómo |
|---|---|---|
| `recipe_generation_caches` | 30 días | `DELETE WHERE created_at < now() - interval '30 days'` |
| `generation_requests` | 24 horas | `DELETE WHERE created_at < now() - interval '24 hours'` |
| `generation_quotas` | Sin límite | Es una fila por usuario y día; crece lento y sirve de historial |

La etapa 03 todavía no tiene workers. Alcanza con ejecutar la limpieza al
arrancar una generación (borrar lo vencido de ese usuario) y, más adelante,
moverlo a un cron.

---

## Verificación

```bash
cd backend-jarvis
pnpm prisma validate
pnpm prisma migrate dev --name recipes
```

Si `validate` falla, no generes la migración: el error apunta a la línea.

---

## Referencias

- [`backend-jarvis/prisma/schema.prisma`](../../backend-jarvis/prisma/schema.prisma)
- [`docs/specs/stage-03-recipes.md`](../specs/stage-03-recipes.md) — contrato
  HTTP y reglas de negocio.
- [`docs/planing/stage-03-recipes.md`](../planing/stage-03-recipes.md) — alcance
  y riesgos.
