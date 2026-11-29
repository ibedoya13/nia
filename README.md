# NIA

Blog de NIA sobre las últimas novedades de inteligencia artificial, agentes y herramientas relacionadas.

## Stack

- Astro 7 con salida `server`
- EmDash como CMS y panel de administración
- Cloudflare Workers como runtime
- Cloudflare D1 para contenido, usuarios y configuración
- Cloudflare R2 para archivos multimedia
- Durable Objects para las salas de coedición
- Cron Trigger para publicación programada

El Worker está preparado para el dominio `nia.amarrete.com`.

## Desarrollo local

Requisitos: Node.js 22.23.4 o posterior.

```bash
npm install
cp .env.example .env
# Reemplaza EMDASH_ENCRYPTION_KEY por un valor aleatorio.
npm run dev
```

Abre `http://localhost:4321/_emdash/admin` para completar la configuración de EmDash. En desarrollo, EmDash usa los recursos simulados localmente por Wrangler/Miniflare.

## Verificación

```bash
npm run typecheck
npm run build
npx wrangler deploy --dry-run
```

`npm run doctor` también comprueba el enlace entre el Cron Trigger y el
handler. En este proyecto su comprobación `database` reporta el SQLite local
como ausente porque la base de datos real usa D1; esa observación no afecta al
despliegue de Cloudflare.

## Producción

La configuración de [wrangler.jsonc](wrangler.jsonc) provisiona en el primer despliegue:

- Worker: `nia`
- D1: `nia`
- R2: `nia-media`
- Dominio personalizado: `https://nia.amarrete.com`

Antes del despliegue, sube la clave de cifrado:

```bash
npx wrangler secret put EMDASH_ENCRYPTION_KEY
```

Después se puede construir y desplegar:

```bash
npm run deploy
```

Completa inmediatamente el asistente en `https://nia.amarrete.com/_emdash/admin/`: la primera persona que termine el proceso quedará como administradora. Al usar un dominio personalizado, las passkeys se registran para ese dominio.

## Contenido

La estructura inicial se define en [seed/seed.json](seed/seed.json):

- entradas con imagen, resumen y contenido Portable Text;
- categorías para modelos, agentes, herramientas y tendencias;
- etiquetas para IA generativa, LLM, automatización y desarrollo;
- perfil editorial de NIA;
- página pública «Sobre NIA»;
- navegación, búsqueda, RSS y archivo.

Las nuevas entradas se publican desde `/_emdash/admin`.
