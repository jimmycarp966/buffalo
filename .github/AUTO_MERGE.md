# Integración de cambios

GitHub Actions está desactivado. Los archivos de `.github/auto-merge/` conservan la configuración anterior. No ejecutan la revisión ni autorizan un merge o una migración.

Daniel trabaja directamente sobre `main`. Los pedidos de Mily van por rama y PR. Daniel decide el merge después de revisar el último commit y las verificaciones locales aplicables. Respetá las restricciones de pruebas del proyecto.

Confirmá el commit en `origin/main` y, si corresponde, la versión que sirve Vercel. Si hay una migración, verificá por separado su aplicación y registro en la base de destino. No reintentes una operación solo porque falte el aviso de un workflow.
