# Boda Luis y Erika

Planificador de boda: invitados (con viaje y hospedaje o solo asisten), proveedores y presupuesto.

- Página estática servida con GitHub Pages.
- Datos compartidos en Firebase Firestore, bajo `bodas/<código>/...`.
- El código de acceso viaja en el enlace (`#c=...`) y nunca se guarda en este repositorio.
- `firestore.rules` contiene las reglas de seguridad que se pegan en la consola de Firebase.
- `config.js` contiene la configuración web pública de Firebase.
