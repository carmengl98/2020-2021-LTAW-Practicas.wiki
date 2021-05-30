# Práctica 3
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/CapturaP3.JPG)

## Especificaciones
En esta aplicación Web de Chat se pueden conectar múltiples usuarios a los cuales les asignaremos un nombre numerado. Estos usuarios pueden hablar entre si a través del Navegador. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida que sólo él verá, y se anunciará al resto de usuarios. Los mensajes que cada usuario envie podrán ser vistos por todos los participantes pero si el mensaje corresponde a un comando especial, el servidor enviará la respuesta únicamente al usuario que envie dicho comando especial. Los comando especiales son los siguientes: 
- /help: Mostrará una lista con todos los comandos soportados.
- /list: Devolverá el número de usuarios conectados.
- /hello: El servidor nos devolverá el saludo.
- /date: Nos devolverá la fecha.

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará. Si el mensaje empieza por el carácter '/' pero no se corresponde con ningún comando se le enviará al usuario una respuesta de error.


## Mejoras
- Incluir sonidos cuando se reciben mensajes
- Permitir que los usuarios tengan nicknames
- Añadir la funcionalidad de "El usuario x está escribiendo..."
- Mostrar los usuarios que están conectados
- Mensajes directos entre usuarios
----------------------------------------------------------
- Podemos ver que usuario nos ha enviado cada mensaje. 

## Manual de usuario. ¿Cómo lo ejecuto en local?.
### Paso 1. Versión Node.js.
- Necesitarás tener instalado Node.js a partir de la versión 14.15.5.

### Paso 2. Descargamos los archivos usados para crear el chat.
- Descargaremos los archivos usados para el chat que se encuentra en **https://github.com/carmengl98/2020-2021-LTAW-Practicas/tree/main/P3**.
- Estos archivos los guardaremos en una carpeta en nuestro ordenador.

### Paso 3. Descargaremos los módulos que hemos utilizado para crear el chat.
- Mediante los siguientes comandos instalamos los módulos:  
`npm i websocket`  
`npm i colors`   
`npm i express`  
`npm i socket.io`

### Paso 4. Lanzamos el servidor web con node.js.
- Abrimos un terminal en la carpeta donde se encuentren los archivos del chat que hemos descargado y ejecutamos los siguiente: node chat-server.js

### Paso 5. Abrimos un navegador.
- Abrimos un navegador e introducimos la url del localhost en el puerto 9000, ya que es el puerto donde está escuchando el servidor: **http://localhost:9000**.
  
### Paso 6. Chat cargado!!!

## Licencia
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.png)