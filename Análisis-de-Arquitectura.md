## Resumen

Este proyecto se puede analizar desde 2 perspectivas, el algoritmo general o estados del juego donde se manejan los aspectos generales del juego, los sistemas específicos a secciones del juego como los enemigos o el jugador.

Podemos dividir el desarrollo en 3 faces principales: la creación del proyecto base con el jugador y enemigos, las interacciones entre estos grupos y la creación de elementos gráficos y, por ultimo, la incorporación de todos los elementos buscando la mayor cercanía con el juego original

- En la primera fase nos concentramos en mostrar tanto el jugador y los enemigos con sus elementos principales, el movimiento con las flechas y los disparos para el jugador y el movimiento, rebote y perseguir al jugador para los enemigos

- En la segunda fase revisamos las interacciones entre jugador y enemigos, revisando las colisiones y que aumente el puntaje. Además, añadimos los elementos gráficos como el puntaje, el récord, las vidas y el nivel

- Por ultimo ajustamos los elementos para parecerse con el juego original ajustando los puntajes, velocidades, fondos e interacciónes 

## Análisis arquitectónico

### Funciones transversales

Como base del proyecto utilizamos el proyecto de semana 4, esto causa que existan un par de sistemas compartidos para todos los elementos:

- Cada elemento en pantalla usualmente tiene los componentes de posición, velocidad y superficie
- El sistema de movement se encarga de mover todos los elementos
- El sistema de animations muestra el frame correspondiente de cada elemento con animación
- Se sigue la estructura del game_engine.py

### Estados del juego

Estos son los estados del juego:

![image](https://github.com/je-guerreroa1-uniandes/RetroGalaxy/assets/88894919/853d480b-2cf1-4792-b352-060ae1c0e326)

- UNPAUSED es donde ocurre el juego en si, los enemigos se mueven, el jugador puede interactuar y se ejecutan la mayoría de sistemas
- PAUSED ocurre cuando se presiona la tecla "p", no se puede interactuar con el juego pero se muestran las animaciones
- DIED surge cuando el jugador explota por una bala enemiga, se mantiene hasta que se cumpla un tiempo definido y pasa a UNPAUSED o a OVER según la cantidad de vidas
- OVER es el estado final del juego donde se acabaron las vidas 
- START es una pausa inicial para mostrar un mensaje y cuando se acaba el tiempo definido
- CHANGE_LEVEL se encarga de actualizar los datos y mostrar otra vez los enemigos cuando son todos eliminados, instantáneamente se cambia a UNPAUSED

### Enemigos

Para los enemigos se utilizaron los siguientes estados:

![image](https://github.com/je-guerreroa1-uniandes/RetroGalaxy/assets/88894919/ed6aa262-565e-4085-8cc3-0d9b5b83dadf)

- MOV: el enemigo se mueve de izquierda a derecha y ocasionalmente dispara
- CHASE: aleatoriamente el enemigo inicia a perseguir al jugador hasta que toca la parte inferior de la pantalla
- RETURN: cuando llega al fondo de la pantalla se mueve hasta su posición original

### Jugador

El jugador no posee se guía por la estructura de estados pero es posible moverlo en dirección izquierda y derecha, el jugador puede disparar con la tecla "z" y al morir no es destruido solo se mueve a la parte de abajo de la pantalla donde no es visible hasta que se cumpla el tiempo.

### Elementos gráficos

Los elementos gráficos de interfaz están principalmente en prefab_creator.py donde simplemente se instancian y se les añade el componente de CMessage para controlar su actualización, cada ciclo se eliminan estos componentes y se muestran con las actualizaciones necesarias 

### Estrellas 

Para las estrellas se creo un sistema especifico que las genera aleatoriamente según un rango definido en un archivo de configuración, al caer al fondo de la pantalla son eliminadas 

## Patrones usados

### ECS

Se utilizó extensivamente a lo largo del proyecto para poder definir diferentes entidades, compuestas por componentes y almacenadas dentro de Esper. Dicho esto, los diferentes instantes de entidades que debían procesar un cambio en cada iteración del game loop, se procesaban dentro de sistemas, con el fin de centralizar el procesamiento de ciertas entidades en específico dentro de dicho sistema.

### Service Locator

Esta clase a modo de proveedor de servicios, permite la centralización del funcionalidades comunes dentro del juego para evitar la instanciación o carga innecesaria de contenido. Habilitando el acceso a un recurso previamente cargado, a partir de la convención llave-valor. Evitando instanciar recursos más de una vez.

### State

Este patrón se enfoca en definir un conjunto de estados enumerados, los cuales se irán transicionando dependiendo del cambio en el estado actual de la entidad que se desea modificar.

## Reflexión

El desarrollo de juegos es un proceso ágil que, a simple vista, puede parecer similar a cualquier otro proceso de desarrollo. Sin embargo, se enfoca más en la optimización de recursos y en el intercambio constante de información. Además, la arquitectura de código representa un cambio de paradigma al distanciarse de la programación orientada a objetos (OOP), buscando la optimización de la información en uso para cada una de las entidades presentes en una escena o contexto puntual. Este flujo de información a partir de las direcciones en memoria sería impensable utilizando OOP, ya que no se cuenta con objetos provistos de comportamiento. En su lugar, este comportamiento se delega a un sistema para mantener la velocidad de acceso en el game loop.

El game feel del juego se va construyendo a lo largo del desarrollo, haciéndose visible en el primer demo funcional. Las mecánicas planteadas inicialmente van mutando, adaptándose las dinámicas y obteniendo un producto que se ajusta a los gustos del jugador. Sin embargo, se trata de mantener la esencia o identidad ideada al principio para hacer el juego más llamativo y divertido para el usuario.