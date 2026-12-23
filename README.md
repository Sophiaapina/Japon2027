# Japón en grupo

Sitio colaborativo para organizar el viaje del 26 de diciembre de 2026 al 7 de enero de 2027.

## Publicación
El sitio se publica desde la raíz del repositorio con GitHub Pages.

## Firebase conectado
La aplicación web usa Firebase SDK modular desde CDN:
- **Firebase Authentication anónima:** identifica una sesión del navegador sin pedir correo ni contraseña.
- **Cloud Firestore:** sincroniza encuestas, propuestas de vuelos/hospedaje, gastos y acompañantes en tiempo real.
- Los datos de configuración web de Firebase están en `index.html`. La API key web no es una contraseña; la protección depende de las reglas de Firestore.

## Activación obligatoria en Firebase Console
1. Abre el proyecto `japon2027-481c0`.
2. En **Build → Authentication → Sign-in method**, habilita **Anonymous**.
3. En **Build → Firestore Database**, crea la base de datos.
4. En la pestaña **Rules**, copia y publica el contenido de `firestore.rules`.
5. Espera a que termine el despliegue de GitHub Pages y prueba desde dos dispositivos.

## Datos compartidos
La app guarda documentos en `sharedData/surveys`, `sharedData/ideas`, `sharedData/costs` y `sharedData/extras`.

## Aviso de permisos
Las reglas iniciales permiten leer y modificar los datos a cualquier visitante que pueda iniciar una sesión anónima. No hay cuentas ni identidad verificada; no guardes información sensible. Si el enlace se comparte públicamente, cualquier visitante puede modificar los datos. Para restringirlo con un código realmente validado se necesita una función de servidor o un sistema de acceso adicional. La autenticación anónima por sí sola no limita el acceso al grupo.

## Alcance actual
- Los datos principales se sincronizan entre dispositivos mediante Firestore.
- Los datos antiguos que existan en el almacenamiento local se copian a Firestore cuando el documento compartido todavía no existe.
- Firebase Storage aún no está integrado; por ahora se guardan enlaces, no archivos subidos.
- Los cálculos de presupuesto se muestran por gasto/categoría, por persona y por mensualidad configurable (12 por defecto).
