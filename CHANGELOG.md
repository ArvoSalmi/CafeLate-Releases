# Notas de cambios

## 0.3.0

- Se retiran el acceso, pantalla, búsqueda y descarga de YouTube y sus dependencias exclusivas.
- La búsqueda de música de la biblioteca permanece disponible.
- Se conservan audios, portadas, biblioteca, favoritos, listas, preferencias e identidades de aplicación y firma existentes.
- El actualizador permite reintentar la comprobación y distingue los reintentos de descarga e instalación; no instala sin acción del usuario.
- Windows espera la terminación del proceso original mediante su identificador de sistema, evitando un falso error de cierre cuando el lanzador conserva una referencia al proceso terminado.
- Descargas Windows/Android mediante enlaces estables del último Release, con paquetes y manifiesto firmado en el mismo repositorio público.
- Documentación de instalación, actualizaciones, privacidad y datos locales actualizada.

## 0.2.2

Instalador Windows por usuario y reparación del arranque del aplicador de actualizaciones, con confirmación de preparación y registros de error. Se incluyeron los DLL redistribuibles de Visual C++ necesarios. Se mantuvo el certificado Android permanente.

## Versiones anteriores

Las notas y paquetes originales se conservan en [el historial de Releases](https://github.com/ArvoSalmi/CafeLate-Releases/releases). Windows 0.2.0 y 0.2.1 requieren instalar manualmente una versión posterior por el fallo de su actualizador. No se eliminan esas publicaciones como parte de esta actualización.
