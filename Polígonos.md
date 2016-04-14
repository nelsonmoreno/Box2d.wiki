Box2d soporta la creación de círculos, rectángulos y cuadrados, así como polígonos más complejos. 

Para crear un circulo debemos definir el radio: 

    this.fixDef = new b2FixtureDef;
    this.fixDef.density = 1.0;
    this.fixDef.friction = 0.5;
    this.fixDef.restitution = 0.2;

    this.bodyDef = new b2BodyDef;
    this.bodyDef.type = b2Body.b2_dynamicBody;
    this.fixDef.shape = new b2CircleShape(radius);

    this.bodyDef.position.x = x;
    this.bodyDef.position.y = y;
    this.world.CreateBody(this.bodyDef).CreateFixture(this.fixDef);

y para un rectángulo la altura y el ancho:

    this.fixDef = new b2FixtureDef;
    this.fixDef.density = 1.0;
    this.fixDef.friction = 0.5;
    this.fixDef.restitution = 0.2;

    this.bodyDef = new b2BodyDef;
    this.bodyDef.type = b2Body.b2_dynamicBody;
    this.fixDef.shape = new b2PolygonShape;
    this.fixDef.shape.SetAsBox(halfWidth, halfHeight);

    this.bodyDef.position.x = x;
    this.bodyDef.position.y = y;
    this.world.CreateBody(this.bodyDef).CreateFixture(this.fixDef);

Los polígonos deben ser convexos, no deben tener más de ocho vértices, y los vértices deben ser definidos en sentido de las manecillas del reloj.
