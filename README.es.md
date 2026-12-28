# FER FEROZ // DOWNLOADER

**Android 10 o superior · ARM64 · Kotlin · Jetpack Compose · v1.0.0**

[Read in English](README.md)

Desarrollé esta aplicación para guardar contenido público que tengo permiso de descargar. Quería compartir una publicación desde la app que ya estaba usando, revisar los archivos disponibles y elegir cuál guardar.

| Descarga en curso | Pantalla de inicio |
|:---:|:---:|
| <img src="assets/screenshots/dark.png" width="264" alt="Tema oscuro con una descarga de YouTube al 50 %"> | <img src="assets/screenshots/light.png" width="264" alt="Tema claro con los controles de enlace, formato y calidad"> |

*Capturas de versiones de desarrollo en un OPPO Reno6 Lite. La interfaz ha evolucionado desde estas pruebas.*

## Cómo terminé con un video en otro idioma

Al probar un Short en español, obtuve una copia doblada al inglés. La pista original estaba disponible, pero la versión doblada tenía una tasa de bits mayor. Cambié el criterio de selección para dar prioridad al audio original cuando la plataforma lo identifica. Si hay varios idiomas, puedes elegir antes de guardar.

## Cómo funciona

1. Comparte un enlace compatible de Instagram, YouTube o X con la app, o pégalo y pulsa **Analizar**.
2. Revisa la vista previa y los formatos disponibles. Elige MP4, MP3 o una foto individual cuando sea compatible. Si hay datos suficientes, verás el tamaño estimado.
3. Pulsa **Descargar**. Puedes cancelar con **Detener**. Si la app reconoce una descarga anterior, te pregunta antes de guardar otra copia.

## Cómo está construida

La interfaz utiliza Kotlin y Jetpack Compose. Un servicio en primer plano gestiona las transferencias. La app utiliza yt-dlp y FFmpeg para obtener y procesar el contenido, y MediaStore de Android para guardar los archivos. Funciona desde el teléfono y consulta directamente las plataformas de origen. No incluye anuncios ni telemetría propia.

## Límites actuales

Algunos enlaces de fotos con música de Instagram pueden fallar durante el análisis. El soporte para publicaciones mixtas de fotos y videos es incompleto. Las plataformas pueden limitar las consultas o modificar los formatos disponibles. La aplicación respeta los requisitos de inicio de sesión y las restricciones de DRM.

Este repositorio documenta el proyecto. El código fuente y el APK permanecen privados.

Documentación en inglés · [Funciones](docs/FEATURES.md) · [Arquitectura](docs/ARCHITECTURE.md) · [Mejoras previstas](docs/ROADMAP.md) · [Historial](CHANGELOG.md)

**Fernando Miranda Medina · Fer Feroz**
