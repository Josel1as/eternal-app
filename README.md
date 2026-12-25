# Eternal para Windows

La app del clan Eternal: chat, muro de tareas, avisos y estados, al lado del reloj como Discord.
El instalador se baja de la página de Eternal. Acá está cómo instalarla y cómo revisar que el archivo es el
original.

## Instalarla

1. Entra a la página de Eternal (el link está en el Discord del clan) y toca **Descargar la app para
   Windows**. También está en la respuesta del bot a **`/clave`**: el botón **Descargar la app**.
2. Abre `Eternal-Setup-<versión>.exe`. Si Windows dice "Windows protegió tu PC": **Más información →
   Ejecutar de todas formas** (pasa porque el instalador no está firmado, no porque tenga algo malo).
3. Escribe tu nombre de Minecraft y pega la clave que te da el bot con **`/clave`** en el Discord de Eternal.

Si tenías una versión anterior, no la desinstales: el instalador nuevo la quita solo.

La app **se actualiza sola**: cuando sale una versión nueva la baja, revisa que sea la original (su huella
SHA-256 tiene que ser la que da el servidor de Eternal) y te llega la notificación **Eternal X está lista**,
con el botón **Instalar** (también en la campana y como aviso de Windows). Si no la tocas, se instala cuando
cierras Eternal.

Lo de adentro (chat, tareas, diseños, el buscador…) viene de la página de Eternal: cuando cambia, la app lo
avisa con **Actualizar** y, si no la estás mirando, se pone al día sola. Para eso no hay que bajar nada.

## Revisar que el archivo es el original

En PowerShell, en la carpeta donde lo bajaste:

```powershell
(Get-FileHash .\Eternal-Setup-1.2.0.exe -Algorithm SHA256).Hash
```

Tiene que dar la huella de esa versión (mayúsculas o minúsculas da igual):

| Versión | Huella SHA-256 |
| --- | --- |
| 1.2.0 | `73e6d01e9c484aeec48f46e8fa76d53cf12307cd8f7d462255dda00662d15d38` |
