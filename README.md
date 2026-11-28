# Proyecto-python
Esquiva los bloques es un videojuego arcade sencillo desarrollado en Python en el que el jugador controla un bloque verde en la parte inferior de la pantalla para evitar los obstáculos rojos que caen desde la parte superior. El objetivo principal es sobrevivir el mayor tiempo posible y acumular la mayor puntuación esquivando los bloques.

Esquiva los Bloques
Esquiva los bloques es un videojuego arcade sencillo desarrollado en Python en el que controlas un bloque en la parte inferior de la pantalla y debes esquivar obstáculos que caen desde arriba, sumando puntos por cada bloque evitado mientras la dificultad aumenta de forma progresiva.

¿Por qué hice este proyecto?
Este proyecto nació como una práctica directa para construir un videojuego funcional desde cero, resolviendo el reto técnico de programar un bucle en tiempo real con movimiento continuo, aparición periódica de objetos, detección de colisiones y actualización de marcador sin depender de motores pesados ni librerías externas complicadas.

Cómo ejecutarlo
Para correr el juego solo necesitas tener instalado Python 3 en tu computadora y contar con Tkinter, el cual viene incluido por defecto en la instalación estándar de Python en Windows, macOS y la mayoría de distribuciones de Linux, por lo que no hace falta instalar paquetes adicionales.

Guarda el código del juego en un archivo llamado juego_mejorado.py dentro de tu carpeta de trabajo, abre una terminal o símbolo del sistema en esa ubicación y ejecuta el comando python juego_mejorado.py. Una vez que abra la ventana, muévete hacia los lados con las flechas izquierda y derecha del teclado y, cuando pierdas, presiona la tecla R para iniciar una nueva partida.

Bitácora con IA
Al inicio pedí un videojuego sencillo y recibí una propuesta en un solo archivo HTML para abrir en el navegador, pero al intentar ejecutarlo dentro de un archivo .py obtuve un error de sintaxis por el código CSS (height: 100vh;). A partir de eso decidí pedir una versión nativa en Python usando Tkinter para ejecutar el juego directamente desde Python sin instalar librerías extra.   
image_5ad8e9.png

Cuando pedí una breve descripción del juego y de su funcionamiento, ajusté el formato para que se presentara en párrafos corridos sin listas con viñetas ni símbolos especiales, logrando un texto más claro y directo.

Después solicité mejoras visuales y de jugabilidad para hacerlo más entretenido, e incorporé tres vidas con parpadeo de invencibilidad temporal tras cada choque, monedas que otorgan puntos extra, bloques naranjas más rápidos y un contador de récord durante la sesión.

Finalmente, al integrar el reinicio rápido con la tecla R, decidí conservar el récord alcanzado en la sesión mientras se restablecen los puntos, las vidas y los objetos en pantalla, evitando tener que cerrar y volver a abrir el programa para jugar de nuevo.
