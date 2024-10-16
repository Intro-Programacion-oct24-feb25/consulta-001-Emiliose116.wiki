## ¿Qué es Docker?

Docker es una plataforma de software que le permite crear, probar e implementar aplicaciones rápidamente, que incluyen todo lo necesario para que el software se ejecute, incluidas bibliotecas, herramientas de sistema, código y tiempo de ejecución. Con Docker, puede implementar y ajustar la escala de aplicaciones rápidamente en cualquier entorno con la certeza de saber que su código se ejecutará.

## La virtualización

La virtualización permite la creación de una instancia virtual de recursos reales, como servidores y redes. En informática, la virtualización permite que varias instancias aisladas de un componente virtualizado funcionen en el componente real.

Por ejemplo, varios servidores virtuales podrían ejecutarse en un servidor físico. Al compartir recursos reales entre varias instancias virtuales, se utilizan mejor y su ejecución es más rentable. La virtualización es la base de una cantidad significativa de desarrollo e implementación de aplicaciones.

## Qué ventajas tiene usar Docker

Docker simplifica enormemente arrancar aplicaciones pre-configuradas, gracias a que la comunidad ha dejado miles de servicios bien empaquetados en imágenes que fácilmente pueden ser arrancados en un PC normal. Con pocos conocimientos un usuario avanzado podrá empaquetar sus propias aplicaciones que podrá distribuir al resto de usuarios.

Para dar flexibilidad a las aplicaciones, éstas suelen aceptar parámetros en forma de variables de entorno, que permiten adaptar la aplicación según el entorno. Por ejemplo, algunas imágenes permiten ser parametrizadas con la dirección donde está ubicada la base de datos.

Otra de la gran ventaja del uso de Docker, es que a estos contenedores se les asignan cuotas de cpu, de memoria y disco para mantenerlos aislados respecto al resto de procesos y contenedores que se ejecutan en el host. Y típicamente se hace una redirección del tráfico de red con reglas TCP/IP para que las comunicaciones entrantes del host se propaguen hasta el contenedor adecuado, ya sea mediante el uso de puertos diferentes o mediante algún proxy reverso que usa diferentes nombres de dominios o rutas Http para redirigir el tráfico.

## ¿Qué son los contenedores?

El estándar de la industria hoy en día es usar máquinas virtuales (VM) para ejecutar aplicaciones de software. Las máquinas virtuales ejecutan aplicaciones dentro de un sistema operativo invitado, que se ejecuta en hardware virtual alimentado por el sistema operativo host del servidor.

Las máquinas virtuales son excelentes para proporcionar un aislamiento completo del proceso para las aplicaciones: hay muy pocas formas en que un problema en el sistema operativo host puede afectar el software que se ejecuta en el sistema operativo invitado, y viceversa. Pero este aislamiento tiene un gran costo: la sobrecarga computacional gastada en la virtualización del hardware para que un sistema operativo huésped la use es sustancial.

Los contenedores adoptan un enfoque diferente: al aprovechar la mecánica de bajo nivel del sistema operativo host, los contenedores proporcionan la mayor parte del aislamiento de las máquinas virtuales a una fracción de la potencia informática requerida.

## ¿Por qué usar contenedores?

Los contenedores ofrecen un mecanismo de empaquetamiento lógico en el que las aplicaciones pueden abstraerse del entorno en el que realmente se ejecutan. Este desacoplamiento permite que las aplicaciones basadas en contenedores se implementen de manera fácil y consistente, independientemente de si el entorno objetivo es un centro de datos privado, la nube pública o incluso la computadora portátil personal de un desarrollador. Esto brinda a los desarrolladores la capacidad de crear entornos predecibles que están aislados del resto de las aplicaciones y que se pueden ejecutar en cualquier lugar.

## Bibliografía

Amazon Web Services. (n.d.). Comparación entre Docker y máquinas virtuales: Diferencias clave. AWS. https://aws.amazon.com/es/compare/the-difference-between-docker-vm/

Red Hat. (n.d.). ¿Qué es Docker?. Red Hat. https://www.redhat.com/es/topics/containers/what-is-docker

Arteco Consulting. (n.d.). Tutorial Docker. Arteco Consulting. https://www.arteco-consulting.com/articulos/tutorial-docker/





