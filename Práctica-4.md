![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/CapturaP4.JPG)

En esta práctica convertimos el servidor de Chat de la práctica 3 en una aplición Electron nativa.
## Front-end

## Mejoras
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:
- Empaquetado de la app, para el sistema operativo que uses
- Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada
- Mostrar más información del sistema: arquitectura, máquina, directorios...
Este es un pantallazo de otro servidor de chat en el que se incluye la URL en un código QR:

## Manual de usuario. ¿Cómo lo ejecuto en local?.

### Paso 1. Versión Node.js.
- Necesitarás tener instalado Node.js a partir de la versión 14.15.5.

### Paso 2. Descargamos los archivos usados para crear la tienda.
- Descargaremos los archivos usados para el chat que se encuentra en **https://github.com/carmengl98/2020-2021-LTAW-Practicas/tree/main/P4**.
- Estos archivos los guardaremos en una carpeta en nuestro ordenador.

### Paso 3. Descargaremos los módulos que hemos utilizado para crear el chat.
- Mediante los siguientes comandos instalamos los módulos:  
`npm i websocket`  
`npm i colors`   
`npm i express`  
`npm i socket.io`
`npm i electron`  
`npm i electron-builder --save-dev`

### Paso 4. Lanzamos el servidor web con node.js.
Abrimos un terminal en la carpeta donde se encuentren los archivos del chat que hemos descargado y ejecutamos los siguiente: `npm start`


### Paso 5. Abrimos un navegador.
- Abrimos un navegador e introducimos la url del localhost en el puerto 9000, ya que es el puerto donde está escuchando el servidor: **http://localhost:9000**.


### Paso 6. Chat cargada!!!

## Licencia
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.png)