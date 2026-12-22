# Redacción de mensajes

Prepara borradores de correos, comentarios de Jira y consultas para pedir una decisión. Solo genera borradores.

## Instalar en ChatGPT

1. Instala **Plugin Creator** desde el [directorio de plugins de ChatGPT](https://chatgpt.com/plugins).
2. [Descarga redaccion-de-mensajes-1.1.0.zip](redaccion-de-mensajes-1.1.0.zip). En GitHub, pulsa **Download raw file** y conserva el ZIP.
3. En un chat nuevo, selecciona **Plugin Creator**, adjunta el ZIP y envía este mensaje:

   > Instala el plugin Redacción de mensajes desde el ZIP adjunto. Créalo privado en mi cuenta y sin conexiones externas.

4. Abre el enlace que devuelve Plugin Creator y selecciona **Redacción de mensajes** en ChatGPT.

Esta instalación crea una copia privada para tu cuenta o tu espacio de trabajo activo. Si actualizamos el repositorio, tu copia requerirá una actualización.

## Usarlo en Codex desde VS Code

Si el plugin aparece en el selector de Codex, selecciónalo y empieza a usarlo. También puedes usar las tres skills localmente. Descomprime el ZIP y copia las carpetas `comentario-jira`, `redactar-mensaje` y `solicitar-respuesta` de `skills/` a `~/.agents/skills/` en el entorno donde corre Codex. Si usas VS Code con WSL, hazlo en WSL. Crea la carpeta de destino si hace falta.

Abre un chat nuevo de Codex y prueba con `$redactar-mensaje Acorta este correo para confirmar que el calendario ya está disponible`.
