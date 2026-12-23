# Chatsuite

WhatsApp, Google Chat, YouTube, X, Reddit y un navegador con pestañas en una sola ventana de Windows, con el menor consumo de memoria posible.

## Usar
Baja **[Chatsuite-portable.zip](https://github.com/Paoko03/chatsuite-descargas/raw/main/Chatsuite-portable.zip)**, descomprime la carpeta donde quieras y abre `Chatsuite.exe`. No se instala. `WebView2Loader.dll` tiene que quedar en la misma carpeta. Necesita Windows 10 u 11 de 64 bits con Microsoft Edge WebView2, que normalmente ya viene incluido.

- **Ctrl+1 a Ctrl+6**: WhatsApp, Chat, YouTube, X, Reddit, Navegador.
- **Navegador**: los enlaces que abras desde cualquier panel llegan aquí, en una pestaña nueva. YouTube queda aparte y sigue sonando.
- **YouTube**: Ctrl+clic o clic con la rueda sobre un video lo deja en otra pestaña, sin interrumpir el que estás viendo. No usa memoria hasta que la eliges.
- En ambos: **Ctrl+T** pestaña nueva, **Ctrl+W** cerrar, **Ctrl+Tab** siguiente. El clic con la rueda sobre una pestaña la cierra. En el Navegador, **Ctrl+L** va a la barra de dirección.
- Clic derecho en un ícono: recargar, recibir mensajes en segundo plano (solo chats), cerrar y liberar memoria.
- **Actualizar** (abajo a la izquierda): busca una versión nueva y la instala. Un punto rojo avisa que hay una.
- Punto de color en un ícono: la página está cargada en memoria. Abajo va el consumo total.

## Tus datos
Las sesiones y la configuración quedan en la carpeta `datos`, junto al programa. **No compartas esa carpeta**: contiene tus sesiones. Para darle la app a otra persona, pásale el ZIP original. En cada computador hay que iniciar sesión de nuevo.


## Cómo ahorra memoria
- Cada página se carga recién cuando la abres.
- Los chats ocultos piden al motor bajar su consumo, pero siguen conectados.
- Las demás páginas y pestañas, ocultas y en silencio, se suspenden al minuto y se descargan a los 10 minutos. El tiempo parte de cero cada vez que suena algo. Al volver, abren la misma página.
- Las pestañas se recuerdan al cerrar la app, pero cada una se carga recién cuando la eliges.
