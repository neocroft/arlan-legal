# Arlan — Políticas legales (GitHub Pages)

Sitio estático con la documentación legal pública de **Arlan**, lista para publicar en GitHub Pages y usar en Meta Developer (política de privacidad, eliminación de datos).

## Archivos

| Archivo | Uso en Meta / legal |
|---------|---------------------|
| `privacidad.html` | **URL de política de privacidad** |
| `eliminacion-datos.html` | **URL de eliminación de datos de usuario** (o instrucciones) |
| `terminos.html` | Términos de uso (opcional, recomendado) |
| `index.html` | Página índice |

## Publicar en GitHub Pages

1. Subí esta carpeta al repositorio (ya está en `docs/legal-arlan/`).
2. En GitHub: **Settings** → **Pages**.
3. **Build and deployment** → Source: **Deploy from a branch**.
4. Branch: `main` (o tu rama principal).
5. Folder: **`/docs`** (carpeta raíz de Pages del repo).
6. Guardá y esperá 1–3 minutos.

### URLs resultantes

Si el repo es `https://github.com/TU_USUARIO/atrium-arq`, las URLs serán:

```
https://TU_USUARIO.github.io/atrium-arq/legal-arlan/privacidad.html
https://TU_USUARIO.github.io/atrium-arq/legal-arlan/eliminacion-datos.html
https://TU_USUARIO.github.io/atrium-arq/legal-arlan/terminos.html
```

> GitHub Pages sirve el contenido de `/docs` como raíz del sitio. Por eso la ruta incluye `legal-arlan/`.

## Configuración en Meta Developer

En **Configuración de la app** → **Básico**:

| Campo | URL |
|-------|-----|
| Política de privacidad | `.../legal-arlan/privacidad.html` |
| Eliminación de datos del usuario | `.../legal-arlan/eliminacion-datos.html` |

Verificá que Meta pueda abrir la URL (sin login). Si falla el crawler, revisá que el repo sea público o que Pages esté habilitado.

## Repo privado

GitHub Pages en repos privados requiere plan de pago en GitHub. Alternativas:

- Repo público solo con esta carpeta (`arlan-legal`).
- Publicar en tu dominio (`app.atrium-arq.com/legal/...`) cuando esté en producción.

## Contacto en los documentos

Los HTML usan `mauroullo@gmail.com`. Actualizalo en los cuatro archivos si cambia el contacto legal.

## Vista local

Abrí `index.html` en el navegador o serví la carpeta:

```bash
npx --yes serve docs/legal-arlan
```
