# Boda Luis y Erika

Planificador de boda: invitados (con viaje y hospedaje o solo asisten, menú y alergias), tareas con fechas, proveedores, presupuesto, plan de mesas, horario del día y regalos.

`prueba.html` es una copia de prueba con datos de ejemplo que se guardan solo en el dispositivo; no toca la base de datos.

- Página estática servida con GitHub Pages.
- Datos compartidos en Firebase Firestore, bajo `bodas/<código>/...`.
- El código de acceso viaja en el enlace (`#c=...`) y nunca se guarda en este repositorio.
- `firestore.rules` contiene las reglas de seguridad que se pegan en la consola de Firebase.
- `config.js` contiene la configuración web pública de Firebase.
