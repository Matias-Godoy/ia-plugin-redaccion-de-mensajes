# Redacción de mensajes

Prepara borradores de correos, comentarios de Jira y consultas para pedir una decisión. Solo genera borradores.

## Instalar en ChatGPT

1. Instala **Plugin Creator** desde el [directorio de plugins de ChatGPT](https://chatgpt.com/plugins).
2. [Descarga redaccion-de-mensajes-1.1.0.zip](redaccion-de-mensajes-1.1.0.zip). En GitHub, pulsa **Download raw file** y conserva el ZIP.
3. En un chat nuevo, selecciona **Plugin Creator**, adjunta el ZIP y envía este mensaje:

   > Instala el plugin Redacción de mensajes desde el ZIP adjunto. Créalo privado en mi cuenta y sin conexiones externas.

4. Abre el enlace que devuelve Plugin Creator y selecciona **Redacción de mensajes** en ChatGPT.

Esta instalación crea una copia privada para tu cuenta o tu espacio de trabajo activo. Si actualizamos el repositorio, tu copia requerirá una actualización.

## Instalar en Codex desde VS Code

En la terminal del entorno donde usas Codex (WSL si VS Code está conectado a WSL), ejecuta estos dos comandos con una versión actual de Codex CLI y acceso al repositorio privado:

```bash
codex plugin marketplace add Matias-Godoy/ia-plugin-redaccion-de-mensajes
codex plugin add mensajes-a-bo@ia-redaccion-de-mensajes
```

`mensajes-a-bo` es el identificador que usa Codex para instalar **Redacción de mensajes**. Abre un chat nuevo en la extensión de VS Code y prueba con «Usa Redacción de mensajes para acortar este correo: el calendario ya está disponible y no hace falta realizar ningún cambio». Si tenías VS Code abierto durante la instalación, recarga la ventana antes de crear el chat.

Las dos instalaciones usan el mismo plugin completo, con sus tres funciones incluidas. Cada compañero instala su copia en ChatGPT y registra el plugin en el entorno local donde usa Codex.

[Documentación de plugins y catálogos de Codex](https://developers.openai.com/plugins/build/plugins)
