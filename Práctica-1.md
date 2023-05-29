# Índice.
* [Servidor web](#Servidorweb)
* [Navegador](#Navegador)
* [Manual de usuario](#Manualdeusuario)
* [Autor](#Autor)
* [Licencia](#Licencia)

***

# Documentación técnica.
## Servidor web.
En esta práctica, hemos implementado un servidor que trabaja con nodejs, un módulo de Visual Code que nos permite crear un entorno de pagina web mediante un puerto local de la red, en este caso hemos utilizado el puert 9000, junto a un Front-End. En el servidor utilizamos los módulos: HTTP, FS y URL. El servidor escucha las peticiones de las páginas que solicita el cliente y se le envía con un 200 OK. Si el recurso no se encuentra, se devuelve una página de error.
## Navegador.
Para el front-end hemos elegido una tienda de videojuegos, el html corresponde al archivo tienda.html. Dentro de la tienda encontramos 3 plataformas, al pinchar sobre su icono nos llevará a otra página donde encontraremos los productos de cada plataforma. Al pinchar sobre la carátula de los videojuegos nos llevará a otra página donde encontraremos el precio y una pequeña sinopsis sobre este.
## Manual de usuario
1. Es necesario tener Node js instalado en nuestro ordenador.
2. Descargar la carpeta P1.
3. Abrir un terminal y ejecutar el comando: node tienda.js
4. Abrir cualquier navegador y buscar la dirección "localhost:9000"
5. Listo. Estarás en la tienda y podrás navegar por ella libremente.
## Mejoras
* He añadido más de 3 productos a la tienda, teniendo 9 productos.
* He añadido css a la página web.
* Cada producto tiene un css con una estética relacionada a la de su portada o con fondos extraidos de la historia de cada videojuego.
* He añadido un menú desplegable con el que podemos navegar a cualquier página.
## Autor
[Adrián Jiménez Lozano](https://github.com/adrianjl25)
## Licencia
![](https://github.com/adrianjl25/LTAW-Practicas/raw/main/P0/Wiki/CC_BY-SA_icon.svg.png)