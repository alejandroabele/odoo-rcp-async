# odoo-rcp-async

Cliente de Odoo para JavaScript basado en JSON-RPC, con `async`/`await` y sin dependencias. Usa los endpoints web de Odoo (`/web/session/authenticate` y `/web/dataset/call_kw`).

## Requisitos

Un entorno con `fetch` global, por ejemplo Node.js 18 o superior, o React Native.

## Instalación

```bash
npm install odoo-rcp-async
```

## Uso rápido

```js
const Odoo = require("odoo-rcp-async");

const odoo = new Odoo({
  host: "https://mi-odoo.example.com",
  database: "mi_base",
  username: "usuario",
  password: "clave",
});

async function main() {
  const login = await odoo.connect();
  if (!login.result || !login.result.uid) {
    throw new Error("No se pudo iniciar sesión en Odoo");
  }

  const partners = await odoo.search_read("res.partner", {
    domain: [["is_company", "=", true]],
    fields: ["name", "email"],
    order: "name asc",
    limit: 10,
    offset: 0,
  });
  console.log(partners);
}

main().catch(console.error);
```

## Configuración

| Opción     | Descripción                                                                                |
| ---------- | ------------------------------------------------------------------------------------------ |
| `host`     | URL base con protocolo, sin barra final. Si hace falta, incluí el puerto: `http://localhost:8069` |
| `database` | Nombre de la base de datos                                                                 |
| `username` | Usuario                                                                                    |
| `password` | Contraseña                                                                                 |

`port` y `secure` se aceptan, pero hoy no tienen efecto: el puerto y el protocolo se toman de `host`.

## API

Todos los métodos son asíncronos. Salvo `connect()`, devuelven directamente el `result` de la respuesta de Odoo.

### `connect()`

Inicia sesión y devuelve la respuesta completa de Odoo. Si es exitosa, guarda `uid`, `session_id`, `context` y `username` en la instancia. También conserva la cookie de sesión y la envía en las llamadas siguientes.

### `search(model, { domain })`

Devuelve los IDs de los registros que cumplen el dominio.

```js
const ids = await odoo.search("res.partner", {
  domain: [["is_company", "=", true]],
});
```

### `search_read(model, { domain, fields, limit, offset, order })`

Busca registros y devuelve sus campos. Ver el [uso rápido](#uso-rápido).

### `read_group(model, { domain, fields, groupby, orderby, limit, offset, lazy })`

Agrupa registros y calcula totales. Para ordenar, usá `orderby`.

```js
const porPais = await odoo.read_group("res.partner", {
  domain: [["is_company", "=", true]],
  fields: ["country_id"],
  groupby: ["country_id"],
});
```

### `get(model, { ids, fields })`

Lee registros por ID. No envía el contexto del usuario.

```js
const partners = await odoo.get("res.partner", {
  ids: [1, 2],
  fields: ["name", "email"],
});
```

### `browse_by_id(model, { fields, limit, offset, order })`

Lista los registros del modelo sin filtrar. A pesar del nombre, no recibe IDs: usa `search_read` con el dominio `id > 0` y reemplaza cualquier `domain` recibido. Para leer IDs concretos, usá `get`.

### `create(model, values)`

Crea un registro y devuelve el resultado de `create` de Odoo, normalmente el ID nuevo.

```js
const id = await odoo.create("res.partner", { name: "Cliente nuevo" });
```

### `update(model, id, values)`

Actualiza un registro. Devuelve `null`, sin llamar a Odoo, si no se indica un `id`.

```js
await odoo.update("res.partner", id, { email: "cliente@example.com" });
```

### `delete(model, id)`

Elimina un registro.

```js
await odoo.delete("res.partner", id);
```

### `rpc_call(endpoint, params)`

Llama a cualquier endpoint o método. No agrega el contexto automáticamente.

```js
const total = await odoo.rpc_call("/web/dataset/call_kw", {
  model: "res.partner",
  method: "search_count",
  args: [[["is_company", "=", true]]],
  kwargs: { context: odoo.context },
});
```

## Manejo de errores

Los errores de red rechazan la promesa. **Los errores de Odoo no**: si la respuesta contiene `error`, los métodos devuelven `undefined` y el detalle se pierde. En `connect()`, el error queda en la propiedad `error` de la respuesta.

```js
const id = await odoo.create("res.partner", { name: "Cliente nuevo" });
if (id === undefined) {
  throw new Error("Odoo rechazó la operación");
}
```

## Publicación en npm

El workflow [`publish.yml`](.github/workflows/publish.yml) publica cada tag `v*` mediante [Trusted Publishing](https://docs.npmjs.com/trusted-publishers), sin tokens guardados en GitHub.

### Configuración inicial (una sola vez)

En npmjs.com, entrá a la configuración del paquete, sección **Trusted Publisher**, y elegí **GitHub Actions** con estos datos:
- Organization or user: `alejandroabele`
- Repository: `odoo-rcp-async`
- Workflow filename: `publish.yml`
- Allowed actions: habilitá `npm publish`

La configuración vence si no se publica con ella dentro de los 2 días.

### Publicar una versión nueva

Desde `master` actualizado:

```bash
npm version patch   # o minor / major
git push --follow-tags
```

`npm version` actualiza `package.json` y crea el commit y el tag. El workflow falla si el tag no coincide con la versión.

## Licencia

ISC
