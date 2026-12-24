# LoL Assistant

[![Versión](https://img.shields.io/github/v/release/Krisa17/LolAssistant?label=versi%C3%B3n&color=E2B24C)](https://github.com/Krisa17/LolAssistant/releases)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11%20x64-0078D4)]()
[![Descargas](https://img.shields.io/github/downloads/Krisa17/LolAssistant/total?label=descargas&color=58B7D4)](https://github.com/Krisa17/LolAssistant/releases)

Asistente de escritorio para **League of Legends** (y TFT): perfil y LP, selección de campeón con recomendaciones, overlay en partida, análisis post-partida y más. Interfaz en español, tema "liquid glass" y auto-actualización integrada.

## Descargar

**[⬇ Descargar la última versión](https://github.com/Krisa17/LolAssistant/releases/latest/download/LoLAssistant-win-Setup.exe)**

- **Windows 10/11 (x64)** — la app es autocontenida, **no necesita .NET ni runtimes**.
- El instalador pesa ~74 MB y se instala **en tu perfil, sin permisos de administrador**.
- Crea accesos directos en el Escritorio y el Menú Inicio, con desinstalador incluido.

## Auto-actualización

Disponible **desde la v0.28.0-beta.2** (instalada con el Setup.exe de Velopack). Desde la **v0.31.0-beta.1** funciona sin configuración: la app busca nuevas versiones en GitHub Releases por defecto.

Una vez instalada, la app **se actualiza sola**: comprueba nuevas versiones al abrirla y cada 6 horas, las descarga en segundo plano (solo lo que cambia) y las aplica automáticamente al reiniciar. Puedes ver el estado en **Ajustes → MANTENIMIENTO → ACTUALIZACIONES** o forzar la comprobación con el botón "Buscar actualización ahora".

> **¿Tienes una versión anterior a 0.31 y la auto-actualización no responde?** En esas versiones había que crear a mano el archivo `%APPDATA%\LoLAssistant\update_feed.txt` con la URL del repositorio, y la comprobación podía quedarse colgada en "Comprobando…". La forma más simple es **descargar la última versión** con el botón de arriba e instalarla encima — no se pierde ningún dato (viven en `%APPDATA%\LoLAssistant`). A partir de ahí las actualizaciones son automáticas.

## Funciones principales

- **Perfil**: LP por cola con gráfico, historial de partidas, drafts y rivales, pool de campeones, informes de parche y cuenta favorita.
- **Pre-Game**: recomendaciones OP.GG en champ select (runas, build, orden de habilidades), análisis por línea, composición de equipo y auto-aceptar ready check. Soporta **ARAM, ARAM: Caos, Arena y Grieta** con datos por modo en caché persistente.
- **In-Game**: overlay de estadísticas en vivo (CS, KP, objetivos, cronómetro), panel de hechizos con timers y notificaciones de objetivos. Se ajusta solo al estado del juego y consume muy poco en partida.
- **Post-Game**: análisis de la partida, revisión de muertes, LP tracker y resumen local.
- **TFT**: perfil, historial y composiciones (selector LoL | TFT en la cabecera).
- **Ajustes → MANTENIMIENTO**: registro de rendimiento, precalentamiento de datos de modos y control de actualizaciones.

## Notas

- Los datos de la app viven en `%APPDATA%\LoLAssistant` — desinstalar no borra tu historial ni ajustes.
- Funciona mejor con el **cliente de League of Legends abierto** (lee datos locales del juego y de la LCU/Live Client API); sin cliente abierto muestra lo último guardado.
- Para reportar un problema, la app tiene **Ajustes → Exportar diagnóstico** (logs + versión en un .zip sin credenciales).

## Novedades

El catálogo de cambios está dentro de la app: **etiqueta de versión (cabecera) → "Novedades"**.
