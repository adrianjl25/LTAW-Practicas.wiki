# Índice.
* [Especificaciones](#Especificaciones)
* [Back-End](#Back-End)
* [Front-End](#Front-End)
* [Manual de usuario](#Manualdeusuario)
* [Autor](#Autor)
* [Licencia](#Licencia)
## Especificaciones
En esta practica creamos una aplicación chat, en la que múltiples usuarios pueden hablar entre sí a través del Navegador. Para ello creamos un servidor con node.js, al que se conectan distintos clientes desde los distintos navegadores, o desde el mismo pero en diferentes ventanas. Cuando un usuario se conecta al servidor, anunciaremos al resto de usuarios que alguien se ha conectado o que se ha desconectado. Usaremos la biblioteca de socket.io para el intercambio de datos entre el usuario y el cliente. Un mensaje debe ser visible para el resto de usuarios salvo que haga uso de los comandos especiales:

/help: Mostrará una lista con todos los comandos soportados
/list: Devolverá el número de usuarios conectados
/hello: El servidor nos devolverá un saludo
/date: Nos devolverá la fecha
Cualquier palabra que comience / sera detectada por comando especial y si no se encuentra en la lista anterior nos mostrara el siguiente mensaje: Comando no valido Estos comandos solo serán visibles por el usuario que lo solicita.
## Back-End.
### Servidor.
Dentro del servidor debemos importar las siguientes dependencias:

* http
* express
* colors
* socket.io
Declaramos el puerto donde escucha dicho servidor, en este caso, el puerto 9000. 
### Cliente.
Obtenemos los elementos de la interfaz y declaramos las variables necesarias. El usuario puede introducir su nick y mandar mensajes bajo ese nombre.
## Front-End.
Está formado por los archivos "Chat.css" y "Chat.html".
