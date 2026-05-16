# Hermes Calendar Site

Sitio estático mínimo para cumplir enlaces públicos de Google OAuth de **Hermes Calendar**.

Incluye:

- página principal pública
- política de privacidad
- términos de servicio

Sin framework. Solo HTML + CSS. Compatible con GitHub Pages.

## Estructura

- `index.html` — home pública del proyecto
- `privacy.html` — política de privacidad
- `terms.html` — términos de servicio
- `styles.css` — estilos mínimos

## Publicar con GitHub Pages

### Opción simple recomendada

1. Crear un repositorio público nuevo en GitHub, por ejemplo `hermes-calendar-site`.
2. Subir estos archivos al branch `main`.
3. En GitHub, abrir **Settings → Pages**.
4. En **Build and deployment**, elegir **Deploy from a branch**.
5. Elegir:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
6. Guardar.
7. Esperar publicación.
8. URL esperada:
   - `https://TU-USUARIO.github.io/hermes-calendar-site/`

### URLs útiles para Google OAuth

Una vez publicado, usar enlaces como estos en OAuth consent screen:

- Homepage: `https://TU-USUARIO.github.io/hermes-calendar-site/`
- Privacy Policy: `https://TU-USUARIO.github.io/hermes-calendar-site/privacy.html`
- Terms of Service: `https://TU-USUARIO.github.io/hermes-calendar-site/terms.html`

## Nota

El contenido está redactado para un proyecto personal/integración personal de calendario. Revisar nombre legal, email de contacto y URLs finales antes de enviar a Google.
