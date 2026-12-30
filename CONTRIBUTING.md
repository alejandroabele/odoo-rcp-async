# Publicación en npm

El workflow [`publish.yml`](.github/workflows/publish.yml) publica cada tag `v*` mediante [Trusted Publishing](https://docs.npmjs.com/trusted-publishers), sin tokens guardados en GitHub.

## Configuración inicial (una sola vez)

En npmjs.com, entrá a la configuración del paquete, sección **Trusted Publisher**, y elegí **GitHub Actions** con estos datos:
- Organization or user: `alejandroabele`
- Repository: `odoo-rcp-async`
- Workflow filename: `publish.yml`
- Allowed actions: habilitá `npm publish`

La configuración vence si no se publica con ella dentro de los 2 días.

## Publicar una versión nueva

Desde `master` actualizado:

```bash
npm version patch   # o minor / major
git push --follow-tags
```

`npm version` actualiza `package.json` y crea el commit y el tag. El workflow falla si el tag no coincide con la versión.
