# BullCreations

Web de BullCreations (bullcreations.net): contenido con IA para marcas y academia.

- `index.html`: página para marcas
- `academia.html`: tutoriales, prompts reales y recursos
- `media/`: videos e imágenes
- `prompts/`: prompts completos que muestra la academia

Publicada con Cloudflare Pages: sin build, carpeta de salida `/`. Cada push a `main` se publica solo.

Para editar:
- WhatsApp: `const WHATSAPP` al final de `index.html` (número con código de país, sin + ni espacios).
- Skool: `const SKOOL` en `academia.html`.
- Tutoriales nuevos: array `TUTS` en `academia.html` (id de YouTube).
