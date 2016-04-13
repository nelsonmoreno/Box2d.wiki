## Introducción

Este artículo, pretende explorar la implementación del motor de física box2d para construir varios modelos de física. 

## ¿Qué es un motor de física?

Es un software que realiza simulaciones de sistemas físicos tales como movimiento rectilíneo, movimiento circular, caída libre, lanzamiento parabólico, dinámica de fluidos, colisiones, elasticidad etc.      

Los motores de física se pueden clasificar en dos: los de alta precisión y en tiempo real. Los sistemas de alta precisión se usan sobre todo en sistemas críticos o de alta complejidad, donde no hay lugar a errores y los motores de tiempo real se utilizan en su mayoría en videojuegos. 

## Box2d

Box2d es un motor de física de código abierto escrito en C++ por [ Erin Catto](https://twitter.com/erin_catto) que cuenta con una gran comunidad la cual ha escrito juegos como [Rolando](http://rolando.ngmoco.com/) y [Angry Birds](http://chrome.angrybirds.com/).

### Control de flujo del motor 

Debido a que box2d es un motor en tiempo real que debe ejecutar infinitamente los cálculos hasta que el usuario decida detenerlo es muy importante tener muy claro cual es el control de flujo de....


### Lenguajes
Box2d se a movido a otros lenguajes adicionales a C++ como JavaScript que es en el que trabajaremos.