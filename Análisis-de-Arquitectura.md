### Resumen

Este proyecto se puede analizar desde 2 perspectivas, el algoritmo general o estados del juego donde se manejan los aspectos generales del juego, los sistemas específicos a secciones del juego como los enemigos o el jugador.

Podemos dividir el desarrollo en 3 faces principales: la creación del proyecto base con el jugador y enemigos, las interacciones entre estos grupos y la creación de elementos gráficos y, por ultimo, la incorporación de todos los elementos buscando la mayor cercanía con el juego original

- En la primera fase nos concentramos en mostrar tanto el jugador y los enemigos con sus elementos principales, el movimiento con las flechas y los disparos para el jugador y el movimiento, rebote y perseguir al jugador para los enemigos

- En la segunda fase revisamos las interacciones entre jugador y enemigos, revisando las colisiones y que aumente el puntaje. Además, añadimos los elementos gráficos como el puntaje, el récord, las vidas y el nivel

- Por ultimo ajustamos los elementos para parecerse con el juego original ajustando los puntajes, velocidades, fondos e interacciónes 

### Análisis arquitectónico

## Funciones transversales

Como base del proyecto utilizamos el proyecto de semana 4, esto causa que existan un par de sistemas compartidos para todos los elementos:

- Cada elemento en pantalla usualmente tiene los componentes de posición, velocidad y superficie
- El sistema de movement se encarga de mover todos los elementos
- El sistema de animations muestra el frame correspondiente de cada elemento con animación
- Se sigue la estructura del game_engine.py

## Estados del juego

## Enemigos

## Jugador

## Elementos gráficos

## Estrellas 

### Patrones usados

### Reflexión