# Distribución y canal de actualización

Repositorio público único: `ArvoSalmi/CafeLate-Releases`. Aloja documentación, descargas y metadatos de actualización. El código fuente continúa en un repositorio privado separado.

| Uso | URL estable del canal vigente |
| --- | --- |
| Página para compartir | https://github.com/ArvoSalmi/CafeLate-Releases |
| Última publicación | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest |
| Instalador Windows x64 | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-windows-x64-setup.exe |
| Windows portátil x64 | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-windows-x64.zip |
| Android APK | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/CafeLate-android.apk |
| Manifiesto firmado | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/update.json |
| Firma Ed25519 | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/update.sig |
| Sumas de control | https://github.com/ArvoSalmi/CafeLate-Releases/releases/latest/download/SHA256SUMS.txt |
| Descubrimiento usado por la app | https://api.github.com/repos/ArvoSalmi/CafeLate-Releases/releases/latest |

Los enlaces estables de descarga son copias idénticas de los paquetes identificados por versión dentro del mismo Release. `update.json` conserva rutas inmutables por versión para que los clientes instalados verifiquen y descarguen el paquete exacto. La app no usa `main` como fuente de ejecutables ni interpreta scripts descargados arbitrariamente de una rama.

La clave pública Ed25519 está fijada dentro de la app. Las claves privadas no se publican. El manifiesto firmado fija versión, compilación, commit, nombres, destinos permitidos, tamaños y SHA-256. La firma protege también la información de las copias con nombre estable. Android verifica además la identidad `app.cafelate.cafelate`, un código de versión creciente y el certificado permanente. Su huella SHA-256 es `9c6f0a845d80f9099bf0597ce080d68dc24e7a795e8cea88d76286d36415e1df`.

Windows conserva el AppId de instalación `{8D858506-AAD6-4877-A680-665DDBF40B2F}` y usa el ZIP verificado para reemplazar el programa, con respaldo. El instalador se instala por usuario en `%LOCALAPPDATA%\Programs\CafeLate`. La firma del manifiesto es propia del proyecto; no equivale a un certificado comercial Authenticode para el EXE.

El historial de Releases y las identidades existentes se mantienen. Los archivos técnicos y paquetes residen en assets de Releases, no en carpetas `v1`, `v2` o binarios acumulados en el árbol principal.
