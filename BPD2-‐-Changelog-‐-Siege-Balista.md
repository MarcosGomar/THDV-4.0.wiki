# Ver 0.2.0 - 10/11/2024
## Publicación: Itch.io: https://marcos-gomar-image-campus.itch.io/siege-balista

# Ver 0.1.9 - 4/11/2024
## Cambio: Codigo
- Se ha implementado ScriptableObject para los valores de la ballesta
- El Enemigo ahora posee un LookAt para que el modelo apunte a la torre
- El HUD del enemigo ahora posee un LookAt para que el texto indicador se muestre desde todos los ángulos posibles

# Ver 0.1.8 - 3/11/2024
## Arreglo: HUD
- Se ha agregado un mensaje para saber cuando puedes lanzar la balista

# Ver 0.1.7 - 2/11/2024
## Arreglo: Modelo
- Se ha insertado un modelo de magicavoxel para la ballesta
- Se ha insertado un modelo de magicavoxel para la flecha de la ballesta
- Se ha insertado un modelo de magicavoxel para los enemigos
- Se ha insertado un modelo de magicavoxel para la espada

## Cambio: Codigo
- El tiempo de spawner de los enemigos ahora utiliza scriptableObject

# Ver 0.1.6 - 31/10/2024
## Cambio: Codigo
- La vida del jugador, la torre y el daño enemigo ahora utilizan ScriptableObjects

# Ver 0.1.5 - 24/10/2024
## Arreglo: UI
- La UI ahora escala segun la pantalla en la build
- Se ha agre Hud para identificar a los enemigos 

## Arreglo: Animación
- La animación de ataque ahora solo se activa al hacer click izquierdo

# Ver 0.1.4 - 20/10/2024
## Agregado: Escena
- Se ha agregado la escena "Book" la cual permite ver los tipos de armas de asedio, estadisticas base y si se encuentran en el prototipo o no (Solicitud de THDV para el uso de ScriptableObjects, muy probablemente será eliminado y los ScriptableObjects se usarán en otro elemento)

# Ver 0.1.3 - 15/10/2024
## Agregado: Daño
- El jugador recibe daño al colisionar con un enemigo
- La torre recibe daño al colisionar con un enemigo
- La torre enemiga recibe daño al disparar la Balista

# Ver 0.1.2 - 14/10/2024
## Agregado: Menú de pausa
- Opción reanudar
- Opción volver al menú
- Opción salir del juego
## Arreglo: Enemigos
- Ya poseen gravedad
- Ya se chocan con los objetos del escenario

# Ver 0.1.1 - 11/10/2024
## Agregado: Menú
- Titulo
- Opción jugar
- Opción salir

# Ver 0.1.0 - 1/10/2024

## Nivel - Tutorial
- Agregado Blocking
    - Suelo
    - Muros
    - Plataformas
    - Ballesta - Cubo
- Agregado Texturas
    - Suelo - Cesped.png
    - Muros - Piedra.png
    - Torre - Piedra.png
    - Plataformas - Madera.png
    - Enemigos - Material Rojo
    - Jugador - Material Azul
- Agregado Enemigo melé
- Agregado Animación Movimiento de plataforma

## Jugador
- Agregado Movimiento WASD - Velocidad: 5
- Agregado Movimiento Sprint con SHIFT - Velocidad: 9
- Agregado Movimiento Salto con ESPACIO - Fuerza: 2
- Agregado Movimiento de Camara - Movimiento con mouse
- Agregado Animación espada
- Agregado Cámara primera persona
- Agregado Lanzar ballesta - Se mantiene E cerca del cubo

## Enemigo
- Agregado Movimiento enemigo melé - Movimiento hacia la torre
- Agregado Matar enemigo
- Agregado Spawner enemigo
