**Sistema de Transmision Shaft Protection**
    Elimina la carga radial y axial sobre el eje de salida de la caja reductora
    Se usa para evitar
        El desgaste de los engranajes de la caja reductora (debido a la friccion generada por la carga radial)
        La flexion del eje de la caja reductora [o_max =  P * L * (2 / pi) / r^3]
        Deformaciones en el eje que resulten en movimiento excentrico
        Perdida de energia debido a la friccion en los engranajes por carga radial
        Perdida de energia debido a la friccion en el eje (o engranajes) por carga axial
    Esta presente en los sitemas de suspension de vehiculos mediante el cardan y la suspension
    No se visualiza mucho en rovers, pero puede que si lo requiera segun la carga, se puede probar y hacer el analisis entre 
        Diseno con shaft protection
        Diseno sin shaft protection
El mecanismo se llama in wheel motor

Solo necesitas una rueda que tenga parte fija y parte movil, asi como los carros, si tienes eso ya se puede armar la suspension, no es necesario el cardan
Siempre el eje de la rueda soporta carga radial, la idea es no transmitirla al motor, y hacer que esta carga radial genere la menor falla posible
Igual la carga radial es fija, no hay forma de reducirla
Lo que si se reduce es la flexion generada al hacer el mecanismo de shaft protection, el eje de la rueda tiene longitud minima, y del rodamiento para atras deja de estar sometido a flexion (por la restriccion de movimiento) y no dania los ejes que se conecten por ahi

Los rodamientos siguen dos reglas iso

Relga ISO Miniatura Serie 600, xyz, x -> tipo de rodamiento, y -> robustez (define diametro exterior y ancho para un z), z -> diametro interior

Regla ISO Normal Serie 6000, xyzz, x -> tipo de rodamiento, y -> robustez (define diametro exterior y ancho para un zz), zz -> tabla diametro interior
