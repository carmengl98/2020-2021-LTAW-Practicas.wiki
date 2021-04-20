
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/CapturaP1.JPG)

Aplicación web de una tienda de libros online. Para esta tienda he creado tanto un servidor web (back-end) como la presentación al usuario (front-end).

## Servidor web
- Utilizamos nodejs para implementar el servidor web. 
- Usamos los módulos url, http y fs. 
- El servidor debe estar en la carpeta P1 con el nombre tienda.js. 
- Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran. 
- El servidor escucha en el puerto 9000.
- El servidor sirve archivos html, css, javascript e imágenes y en caso de solicitarse algún recurso no disponible, genera una página html de error.

## Front-end
- La tienda está formada por una página principal donde se muestren 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. 
- Desde la página de cada producto se puede volver a la principal.

## Back-end

## Mejoras
Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho
Una mejora que se propone es la siguiente:
Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

## ¿Cómo lo ejecuto en el local?
A continuación, veremos como poner en marcha la tienda, como realizar pruebas con ella e incluso modificarla.

### Paso 1. Versión Node.js
- Necesitarás tener instalado Node.js a partir de la versión 14.15.5.  

### Paso 2. Descargamos los archivos usados para crear la tienda.
- Descargaremos los archivos usados para la tienda que se encuentra en **https://github.com/carmengl98/2020-2021-LTAW-Practicas/tree/main/P1**.
- Estos archivos los guardaremos en una carpeta en nuestro ordenador.

### Paso 3. Lanzamos el servidor web con node.js.
- Una vez descargados los archivos que necesita nuestra aplicación web procedemos a lanzar el servidor. Abrimos un terminal en la carpeta donde se encuentren los archivos de la tienda que hemos descargado y ejecutamos los siguiente: **node tienda.js**

### Paso 4. Abrimos un navegador.
- Abrimos un navegador e introducimos la url del localhost en el puerto 9000, ya que es el puerto donde está escuchando el servidor: **http://localhost:9000**

### Paso 5. Tienda cargada!!!
 

## Licencia
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.png)