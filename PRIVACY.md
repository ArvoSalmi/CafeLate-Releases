# Privacidad de CafeLate 0.3.0

CafeLate reproduce música local sin cuentas, perfiles, registro, servidor propio ni sincronización online. No incorpora analítica ni envío de la biblioteca a un servicio remoto.

## Datos en el dispositivo

La biblioteca guarda referencias a pistas, favoritos, listas, preferencias y, cuando está habilitado, la última pista y posición. Las imágenes de portada se leen de archivos locales. Windows conserva el catálogo en `%APPDATA%\app.cafelate\CafeLate`; Android utiliza el almacenamiento privado de la app y conserva copias de los archivos importados.

Retirar la integración online no elimina audios ni imágenes descargados previamente ni altera las listas que los referencian. No se cambia el formato del catálogo. Las actualizaciones conservan los datos existentes. Desinstalar en Android o borrar sus datos desde el sistema sí elimina los datos y copias privadas de la app; los originales externos permanecen donde los guardaste. El desinstalador Windows no elimina la carpeta de datos separada del programa.

## Conexiones y permisos

Desde 0.3.0, CafeLate no busca, descarga ni consulta imágenes o audio en YouTube. Escuchar archivos locales no requiere conexión.

El botón de actualización consulta GitHub Releases y descarga allí los metadatos y el paquete cuando lo solicitás. Estas solicitudes no incluyen nombres de canciones, archivos de música, listas ni favoritos. GitHub puede recibir datos normales de conexión, como dirección IP y agente de usuario. La app verifica el manifiesto firmado y el hash del paquete antes de ofrecer la instalación.

El enlace de apoyo abre Cafecito en tu navegador cuando lo pulsás. El navegador y el sitio externo tienen su propio tratamiento de datos.

El permiso Android de internet se conserva para las actualizaciones; los de reproducción y servicio en primer plano mantienen el audio en segundo plano. La importación usa el selector de archivos/carpetas del sistema y no solicita acceso amplio al almacenamiento. El permiso de instalación de paquetes corresponde al actualizador y la instalación requiere confirmación de Android.

Esta información describe la app 0.3.0. Versiones anteriores podían tener una integración online que se retira en esta versión.
