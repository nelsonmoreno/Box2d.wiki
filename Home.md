## Introducción

Este artículo, pretende explorar la implementación del motor de física box2d para construir la estructura básica de un juego. 

## Box2d

Box2d es un motor de física de código abierto escrito en C++ por [ Erin Catto](https://twitter.com/erin_catto) que cuenta con una gran comunidad la cual ha escrito juegos como [Rolando](http://rolando.ngmoco.com/) y [Angry Birds](http://chrome.angrybirds.com/).

## ¿Qué es un motor de física?

Es un software que realiza simulaciones de sistemas físicos tales como movimiento rectilíneo, movimiento circular, caída libre, lanzamiento parabólico, dinámica de fluidos, colisiones, elasticidad etc.      

Los motores de física se pueden clasificar en dos: los de alta precisión y en tiempo real. Los sistemas de alta precisión se usan sobre todo en sistemas críticos o de alta complejidad, donde no hay lugar a errores y los motores de tiempo real se utilizan en su mayoría en videojuegos. 

## Control de flujo del motor

Para el motor de física de estos ejemplos, usare box2d, un motor en tiempo real que debe ejecutar infinitamente los cálculos hasta que el usuario decida detenerlo.


## Lenguajes
Box2d se a movido a otros lenguajes adicionales a C++ como JavaScript que es en el que trabajaremos.

## Simulación

Box2d puede simular objetos rígidos cóncavos y/o convexos de tamaños que van desde 0.1 metros a 10 metros. Los objetos pueden interactuar con fuerzas como la gravedad, el impulso, la fricción, el rebote y la elasticidad. La fricción tal como la gravedad pueden ser diferentes para cada objeto y en el caso de la gravedad esta necesariamente es hacia abajo.

## requestAnimationFrame (rAF)

rAF es la API base para construir cualquier animación en un navegador WEB, esto permite que el navegador optimice las animaciones y pueda dibujar en un solo ciclo de varias animaciones simultaneas. Lo que a la larga es optimizar el uso de la GPU, la CPU la memoria y por ende el uso de la batería. 

Cualquier otra técnica como por ejemplo crear un ciclo con `setInterval `or `setTimeout `provocara que en cualquier momento tu navegador detenga la animación en aras de prevenir un bucle indeseado. El siguiente código es un ejemplo de como usar esta API.

    // shim layer with setTimeout fallback
    window.requestAnimFrame = (function(){`
      return  window.requestAnimationFrame       ||
              window.webkitRequestAnimationFrame ||
              window.mozRequestAnimationFrame    ||
              function( callback ){
                window.setTimeout(callback, 1000 / 60);
              };
    })();


    // usage:
    // instead of setInterval(render, 16) ....

    (function animloop(){
      requestAnimFrame(animloop);
      render();
    })();
    // place the rAF *before* the render() to assure as close to
    // 60fps with the setTimeout fallback.