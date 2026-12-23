# Japón en grupo

Sitio inicial para organizar el viaje: encuesta de preferencias, resumen preliminar y registro de acompañantes.

## Publicación
El workflow `.github/workflows/pages.yml` publica el contenido de la raíz en GitHub Pages cuando hay cambios en `main`.

## Estado actual
- La encuesta y el registro de acompañantes funcionan como prototipo en el navegador.
- Los datos se guardan en `localStorage` del dispositivo; **todavía no se comparten entre integrantes**.
- Los permisos para que solo ciertas personas agreguen acompañantes todavía no están activados.
- No se deben usar los resultados locales para tomar decisiones grupales hasta conectar una base de datos compartida.

## Siguiente paso: Supabase
Para habilitar colaboración real, conectar Supabase con:
- respuestas de encuesta;
- integrantes y acompañantes;
- roles/permisos (administración y personas autorizadas para registrar extras);
- resúmenes grupales en tiempo real.

No poner claves secretas en el frontend. La clave pública anon puede usarse con políticas RLS bien configuradas; las operaciones administrativas deben protegerse en el servidor.
