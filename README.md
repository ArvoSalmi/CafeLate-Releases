# CafeLate

Reproductor gratuito de música local para **Windows y Android**. Escuchá los archivos guardados en tu dispositivo sin cuentas, registro ni servidor propio.

**[Descargar para Windows](https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-windows-x64-setup.exe)** · **[Descargar para Android](https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-android.apk)**

[Windows portátil](https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-windows-x64.zip) · [Última publicación y paquetes](https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest) · [Notas de cambios](CHANGELOG.md)

## Versión 0.3.0

Se retira la integración de búsqueda y descarga de YouTube. Se conservan la búsqueda local, biblioteca, reproducción, favoritos, listas, importación de carpetas, personalización y actualizador. Los audios e imágenes guardados con versiones anteriores permanecen en el dispositivo.

## Instalación

- **Windows x64:** ejecutar `CafeLate-windows-x64-setup.exe`. Instala para el usuario actual y crea el acceso en Inicio. El ZIP es una alternativa portátil y debe extraerse completo antes de abrir `cafelate.exe`.
- **Android 7 o posterior:** instalar `CafeLate-android.apk` y aceptar el instalador del sistema. Si ya tenés 0.2.0 o posterior, instalar encima conserva los datos y la firma; no hace falta desinstalar.

## Cómo actualizar

Abrir **Ajustes → Buscar actualizaciones**. La app indica si está al día o hay una versión disponible, y permite reintentar ante un error. Descargar y luego instalar requiere tu acción. Se verifican la firma Ed25519 del editor, el tamaño y SHA-256 del paquete.

Windows prepara el reemplazo, cierra y reinicia CafeLate, con respaldo de los archivos de programa. Android verifica la identidad, versión y certificado y solicita confirmación del instalador del sistema. No se requiere una cuenta de GitHub y no se ejecuta código obtenido de `main`.

**Windows 0.2.0 y 0.2.1:** instalar manualmente la versión vigente una vez para reemplazar su actualizador defectuoso. Después abrir desde Inicio; los accesos a carpetas portátiles antiguas siguen abriendo esas copias.

**Android 0.1.0 de depuración:** tenía una firma distinta. Conservar los datos importantes antes de una eventual reinstalación: desinstalar elimina los datos y las copias privadas de la app. Los APK desde 0.2.0 mantienen el certificado permanente.

## Tu música y tus datos

Favoritos, listas y preferencias se guardan localmente. En Windows se referencian los archivos elegidos; Android conserva copias privadas de los archivos importados. Las actualizaciones no limpian ni eliminan las descargas de versiones anteriores. Escuchar música local no necesita internet; comprobar y descargar actualizaciones y abrir enlaces externos sí.

[Privacidad y datos locales](PRIVACY.md) · [Canal técnico de actualización](UPDATE-CHANNEL.md)

Este repositorio contiene distribución y documentación. El código fuente y su historial permanecen privados. No se acumulan binarios en el árbol del repositorio: los paquetes actuales e históricos están en Releases. Los nombres estables de arriba permiten compartir el mismo enlace en cada actualización.

Apoyo voluntario: [🧉Un café o un mate☕](https://cafecito.app/matedetroll).
