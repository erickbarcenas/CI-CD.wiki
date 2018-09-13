Integración continua 
## ¿qué es integración continua?
“Práctica de desarrollo software donde los miembros del equipo integran su trabajo frecuentemente, al menos una vez al día. Cada integración se verifica con un build automático (que incluye la ejecución de pruebas) para detectar errores de integración tan pronto como sea posible.”

## ¿Por qué utilizarla?
Para evitar integrar el código independiente de cada desarrollador al final del desarrollo del software.[Esto se traduce en integraciones difíciles, que tardan mucho en completarse y mucho sufrimiento, ya que hay muchos cambios, mucho código que integrar.](http://www.javiergarzas.com/2014/08/implantar-integracion-continua.html)

## "Cada integración se verifica con un build automático”
Una primera comprobación es que el código que se ha integrado tiene que compilar correctamente.
Con integración continua queremos detectar los fallos lo más rápidamente posible, de poco en poco, en cada pequeña integración.
Una práctica que suele estar asociada a la integración continua es el smoke test, pruebas simples, básicas para comprobar que la integración es correcta y tener un feedback rápido.
Luego ya pasaríamos a otras etapas dentro del pipeline (de los pasos que establezcamos en nuestra estrategia de integración continua) donde haríamos pruebas más profundas sobre el código.

## Componentes de la integración continua

Esta parte no es tan trivial como parece, ya que tendremos que definir qué estrategia de control de versiones vamos a seguir: ¿desarrollaremos en distintas ramas? ¿tendremos una rama de integración que vigilará el servidor de integración continua? ¿mantendremos una única rama?

![Diagrama de integracion continua](http://www.javiergarzas.com/wp-content/uploads/2014/08/esquema-integracion-continua.png)