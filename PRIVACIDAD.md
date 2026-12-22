# Aviso de privacidad de MyWorkSpace

Última actualización: 22 de diciembre de 2026

**En resumen:** MyWorkSpace guarda tus datos en tu equipo. No tiene servidores propios, ni cuentas de usuario, ni publicidad, ni analítica. Su autor no recibe tus datos. Eso sí: para trabajar, la app los envía a los servicios que tú conectas, sobre todo a tu proveedor de IA.

Responsable: Asney Hidalgo, autor de la app.

## Qué se guarda en tu equipo

- **Configuración:** proyectos, preferencias, direcciones y usuarios de tus servicios.
- **Contraseñas y tokens de tus cuentas:** cifrados con el sistema de cifrado de tu sistema operativo. Si no está disponible, no se guardan.
- **Trabajo:** tareas, planes, misiones, histórico, conversaciones con los agentes, archivos que adjuntas y lo que la app recuerda entre sesiones (Memoria).
- **Pruebas en el navegador**, si las usas: la sesión iniciada en tus webs de prueba. No va cifrada; en Linux, el archivo solo lo puede leer tu usuario.
- **Una clave local** para que las sesiones de tu equipo avisen a la app. No va cifrada y no da acceso a tus cuentas.

La carpeta principal es `~/.config/myworkspace` en Linux y `%APPDATA%\myworkspace` en Windows. Los scripts que usan las sesiones de terminal, la clave local y algunos archivos de trabajo pueden estar en `.config/myworkspace` y `.claude`, dentro de tu carpeta de usuario.

La app también lee archivos de Claude Code, como tus sesiones, tu configuración y tus comandos, para mostrarlos y continuar conversaciones. Si conectas tu terminal, añade unas líneas a su configuración, que puedes quitar desde la app.

## A dónde salen datos

| Destino | Qué se envía | Cuándo |
|---|---|---|
| **Tu proveedor de IA**, a través de Claude Code | Tus mensajes y lo que el agente necesite: código, tareas, planes, recuerdos, adjuntos, resultados de órdenes | Al usar el asistente, los agentes, las misiones o las funciones automáticas con IA |
| **Jira, GitHub, Bitbucket, Jenkins o Slack** | Tus credenciales de ese servicio y lo que haga falta para leer o cambiar tareas, PR, builds y mensajes | Solo si los conectas |
| **Tu servidor de git** | Tu código, al subirlo | Al crear o actualizar ramas |
| **Tus webs y API de prueba** | El usuario y la contraseña de prueba que configures | Si usas las pruebas o los recursos del backend |
| **GitHub** (actualizaciones) | Tu dirección IP y un identificador aleatorio de la instalación | Al abrir la app instalada y cuando lo pides |
| **Google** (`gstatic.com`) | Tu dirección IP, en una petición sin contenido | Cada minuto, para saber si hay internet; si falla, se repite cada pocos segundos hasta que vuelve |
| **GitHub y Hugging Face** (voz) | Tu dirección IP | Solo si descargas componentes de voz |

Los agentes también pueden visitar páginas web o usar otras herramientas y servidores MCP que tengas configurados, según los permisos que les des.

Cada servicio trata esos datos según su propia política. Puede estar en otro país y conservarlos. En particular, **revisa las condiciones de tu plan de IA** antes de trabajar con código o datos confidenciales. Si usas la app en tu empresa, comprueba que te lo permite.

## Voz

El dictado y la lectura en voz alta son opcionales y funcionan en tu equipo: el audio no se envía fuera. El texto que dictas se trata después como cualquier otro mensaje.

## Qué recibe el autor

Nada de forma automática. GitHub muestra al autor cuántas veces se ha descargado cada instalador, sin decir quién. Si abres una incidencia en GitHub, lo que escribas será público: no incluyas contraseñas, código ni datos de otras personas.

## Cuánto se conservan y cómo borrarlos

Los datos se quedan en tu equipo hasta que los borres. Desinstalar la app **no** los borra: elimina a mano las carpetas indicadas arriba. En `.claude` hay también archivos de Claude Code, así que no la borres entera. Antes de desinstalar, desconecta la terminal en Configuración → Terminal si la habías conectado.

Lo que ya se haya enviado a otros servicios se borra en cada uno de ellos.

## Tus derechos

Como el autor no tiene tus datos, puedes consultarlos, corregirlos y borrarlos directamente en tu equipo. Para los que estén en otros servicios, dirígete a cada proveedor. También puedes reclamar ante la autoridad de protección de datos de tu país.

## Cambios y contacto

Si la app cambia lo que hace con los datos, se actualizará este aviso y su fecha. Dudas: https://github.com/asneydev/my-work-space-releases/issues (es público).
