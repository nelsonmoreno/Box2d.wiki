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

## El mundo

En Box2d se debe definir un vector de gravedad y una variable de tipo booleano para indicar si los objetos en reposo deben  puestos en modo sleep. No es necesario indicar cuales son las dimensiones del mundo.

    world = new b2World(
      new b2Vec2(0, 10)    //gravity
      , true               //allow sleep
    );

## El suelo

Box2d no proporsiona un suelo por omisión por lo que hay que definirlo, sin embargo esto es algo muy simple ya que su comportamiento es igual al de cualquier otro objeto estatico dentro del mundo y solo se requiere establecer 3 propiedades para crearlo:

**La cosa**: define los atributos del objeto tales como densidad, fricción y elasticidad. 

    var fixDef = new b2FixtureDef;
    fixDef.density = 1.0;
    fixDef.friction = 0.5;
    fixDef.restitution = 0.2;

**El cuerpo**: define donde esta ubicado el objeto y si es estático o dinámico (reacciona en un evento con otros objetos).

    var bodyDef = new b2BodyDef;
    bodyDef.type = b2Body.b2_staticBody;
       
    // positions the center of the object (not upper left!)
    bodyDef.position.x = CANVAS_WIDTH / 2 / SCALE;
    bodyDef.position.y = CANVAS_HEIGHT / SCALE;

**La forma**: define el tipo de objeto referente a la geometría (circulo, cuadrado...).

    fixDef.shape = new b2PolygonShape;
    
    // half width, half height.
    fixDef.shape.SetAsBox((600 / SCALE) / 2, (10/SCALE) / 2);  

Habiendo definido el suelo este puede ser adherido al mundo:

    world.CreateBody(bodyDef).CreateFixture(fixDef);

## Un objeto que cae

Habiendo creado el mundo podemos crear un objeto y agregarlo al mundo, el resto lo hace la gravedad!!

    //create object as box 
    bodyDef.type = b2Body.b2_dynamicBody;
    fixDef.shape = new b2PolygonShape;
    fixDef.shape.SetAsBox(
          Math.random() + 0.1 //half width
          ,  Math.random() + 0.1 //half height
        );
    //at this point 
    bodyDef.position.x = Math.random() * 25;
    bodyDef.position.y = Math.random() * 10;
    world.CreateBody(bodyDef).CreateFixture(fixDef);

## Visualizar la simulación

Box2D permite inspeccionar lo que sucede durante la simulación, para ello hay que especificar la escala con la que se dibujan los objetos (normalmente es 30m) y hacer referencia al Canvas de HTML5.

Código HTML

    <canvas id="c" width="640" height="480" style="border: 1px solid black"></canvas>

Código JavaScript

    //setup debug draw
    var debugDraw = new b2DebugDraw();
    debugDraw.SetSprite(document.getElementById("c").getContext("2d")); //canvas reference
    debugDraw.SetDrawScale(SCALE);
    debugDraw.SetFillAlpha(0.3); //specify the scale into the graphics canvas
    debugDraw.SetLineThickness(1.0);
    debugDraw.SetFlags(b2DebugDraw.e_shapeBit | b2DebugDraw.e_jointBit);
    
    world.SetDebugDraw(debugDraw);

## Ejecutar la simulación

Para ejecutar la simulación se requiere configurar tres fases: la frecuencia de repetición de las imagenes (Frame Rate), el impulso necesario que requiere un objeto para moverse (velocity iteration) y por último la fase de posicionamiento (position iterations) que ajusta las posiciones para prevenir solapamientos o desprendimientos de objetos que están adheridos. Tenga en cuenta que todas estas son una relación entre rendimiento y precisión.

    world.Step(
        1 / 60      //frame-rate
        ,  10       //velocity iterations
        ,  10       //position iterations
    );

Solo nos queda poner todo junto dentro del loop de animación usando el API rAF.

    function update() {
       world.Step(
             1 / 60   //frame-rate
             ,  10    //velocity iterations
             ,  10   //position iterations
       );
       world.DrawDebugData();
       world.ClearForces();
     
       requestAnimFrame(update);
    }; // update()