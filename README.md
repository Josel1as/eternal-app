# Eternal para Windows

La app del clan Eternal: chat, muro de tareas, avisos y estados, al lado del reloj como Discord.
Este repositorio solo guarda las **versiones del instalador**. El código está en otro lado.

## Instalarla

1. Abre la [última versión](../../releases/latest) y baja **`Eternal-Setup-<versión>.exe`**.
2. Ábrelo. Si Windows dice "Windows protegió tu PC": **Más información → Ejecutar de todas formas** (pasa
   porque el instalador no está firmado, no porque tenga algo malo).
3. Escribe tu nombre de Minecraft y pega la clave que te da el bot con **`/clave`** en el Discord de Eternal.

Desde la 1.1.0 la app **se actualiza sola**: cuando sale una versión nueva la baja, revisa que sea la original
(su huella SHA-256 tiene que ser la que da el servidor de Eternal) y se instala cuando cierras Eternal.

## Revisar que el archivo es el original

Cada versión trae su huella SHA-256 en las notas. En PowerShell:

```powershell
(Get-FileHash .\Eternal-Setup-1.1.0.exe -Algorithm SHA256).Hash
```

Tiene que dar lo mismo que dicen las notas de esa versión (mayúsculas o minúsculas da igual).

## Sacar una versión nueva (para los que la mantienen)

1. Arma el instalador nuevo y crea un *Release* acá con la etiqueta `v<versión>` (por ejemplo `v1.2.0`), con
   el `.exe` adjunto y su huella en las notas.
2. En Cloudflare pon `APP_VERSION`, `APP_DESCARGA` (el link directo al `.exe` de ese Release) y `APP_SHA256`.
   Las apps instaladas se actualizan solas en las próximas horas.

El link directo de cada versión es:
`https://github.com/<dueño>/eternal-app/releases/download/v<versión>/Eternal-Setup-<versión>.exe`
