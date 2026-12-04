# Buffalo

App Next.js App Router + TypeScript + Supabase + Vercel.

- Validación: `npm run test:ci` (lint + type-check + suites core) y `npm run build`.
- Nunca versionar secretos, `.env*`, certificados ni claves (`*.pem`, `certificados/`).
- Validar variables de entorno y destino antes de correr scripts de AFIP o impresión.
