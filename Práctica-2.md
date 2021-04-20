
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/CapturaP2.JPG)

## Front-end
- La tienda deberá tener al menos una página principal donde se muestren todos los productos disponibles, cada producto tendrá su propia página donde aparecerá toda su información (que se leerá de la base de datos) y un botón para añadir al carrito de la compra.
- Deberá tener una página para hacer el login del usuario, y otra para hacer el procesamiento del pedido.

- **Usuarios:**  
En la tienda debe haber al menos dos usuarios: root y otro, que ya están previamente registrados y son los que usaremos para las pruebas. La primera vez que te conectas la tienda mostrará su página principal, donde estará la opción de acceder a tu cuenta (login). Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima.

- **Login:**  
El acceso a tu cuenta se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el nombre del usuario. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora)

- **Carrito de la compra:**  
Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito
 
- **Procesamiento de la compra:**  
Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para finalizar la compra. La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: dirección de envío y número de tarjeta para realizar el pago. Una vez introducidos, la tienda confirmará que el pedido se ha realizado y almacenará este pedido en la base de datos (fichero tienda.json)
 
- **Búsqueda con autocompletado:**  
La página principal debe ofrecer la opción de buscar un producto mediante una caja de búsqueda. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto).
 
## Mejoras
Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho
 
Estas son algunas propuestas de mejoras:
- Autenticación con usuario y password. Dentro del fichero tienda.json se deberá incluir un campo nuevo con la clase (por simplicidad pondremos la clave en texto plano). Al pinchan en login nos pedirá el usuario y el password. Sólo podremos acceder si son válidos
- Listado de pedidos pendientes: El usuario root tendrá la opción de poder ver los pedidos que hay pendientes
- Gestor para introducir productos nuevos. Permitir que el usuario root pueda añadir nuevos productos mediante un formulario. Al crear uno nuevo se guardará en el base de datos




## Manual de usuario. ¿Cómo lo ejecuto en local?.
### Paso 1. Versión Node.js.
- Necesitarás tener instalado Node.js a partir de la versión 14.15.5.

### Paso 2. Descargamos los archivos usados para crear la tienda.
- Descargaremos los archivos usados para la tienda que se encuentra en **https://github.com/carmengl98/2020-2021-LTAW-Practicas/tree/main/P2**.
- Estos archivos los guardaremos en una carpeta en nuestro ordenador.

### Paso 3. Lanzamos el servidor web con node.js.
- Una vez descargados los archivos que necesita nuestra aplicación web procedemos a lanzar el servidor. Abrimos un terminal en la carpeta donde se encuentren los archivos de la tienda que hemos descargado y ejecutamos los siguiente: node tienda.js

### Paso 4. Abrimos un navegador.
- Abrimos un navegador e introducimos la url del localhost en el puerto 9000, ya que es el puerto donde está escuchando el servidor: **http://localhost:9000**.

### Paso 5. Tienda cargada!!!

## Licencia
![](https://github.com/carmengl98/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia.png)