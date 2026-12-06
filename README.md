# BullCreations

Web de BullCreations (bullcreations.net): contenido con IA para marcas y academia.

- `public/index.html`: página para marcas
- `public/academia.html`: tutoriales, prompts reales y recursos
- `public/media/`: videos e imágenes
- `public/prompts/`: prompts completos que muestra la academia

Publicada como Cloudflare Worker con archivos estáticos (`wrangler.jsonc`, deploy `npx wrangler deploy`, sin build). Cada push a `main` se publica solo.

Para editar:
- WhatsApp: `const WHATSAPP` al final de `index.html` (número con código de país, sin + ni espacios).
- Skool: `const SKOOL` en `academia.html`.
- Tutoriales nuevos: array `TUTS` en `academia.html` (id de YouTube).
