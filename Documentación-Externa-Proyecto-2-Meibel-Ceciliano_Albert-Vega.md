                                                             Instituto Tecnológico de Costa Rica

                                                          Área Académica Ingeniería en Computadores
                                                                    
                                                                          Profesor: 
                                                              
                                                                   Araya Martínez Leonardo

                                                                        Estudiantes: 

                                                                   Ceciliano Picado Meibel

                                                                     Vega Camacho Albert

                                                                          Grupo #3

                                                              Proyecto 2 Taller de programación 

                                                                       I Semestre 2021


***
### **Tabla de contenidos**

1.Introducción..........................................3

2.Secciones de código importantes......................	3

3.Resultados: .......................................	5

4.Referencias bibliográficas...........................11


***
###  **1.Introducción** 

Como parte del desarrollo de un nuevo producto en una organización para la cual usted trabaja, se le encomendó a usted la creación de una aplicación prueba de concepto que permita comprobar las capacidades del producto. Mientras usted desarrolla dicha aplicación, la organización decide que sería conveniente realizar otra aplicación similar. Las pruebas a realizar tienen el propósito de evaluar el desempeño en escenarios en que la cantidad de elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares. Para el momento en que los requisitos para esta nueva aplicación de prueba son definidos, usted ya ha terminado la primera aplicación. Se considera que su experiencia le permitiría completar la nueva aplicación más rápidamente que otro de los trabajadores disponibles, por lo cual se le asigna a usted esta tarea.

***

### **2.Secciones de código importantes:**

Inicialmente se procede a leer con detalle las especificaciones técnicas del proyecto, así como las mecánicas que deben abarcarse, a nivel general debe desarrollarse un juego que permita a un jugador esquivar obstáculos, la temática a elegir es distinta que la anterior, pues se desea innovar e implementar la creatividad de los estudiantes, se elige un tema acuático, donde el jugador será representado por un pez, y los proyectiles a esquivar serán sus depredadores (tiburones). 

Teniendo la idea central, se investiga el funcionamiento de la plataforma GitHub, la cual nos permitirá trabajar en conjunto el código y acceder a sus actualizaciones con facilidad, para crear el repositorio correctamente fue necesario observar una serie de tutoriales. 

Cabe mencionar que para el desarrollo del juego se decide utilizar tanto Tkinter como Pygame. El primer paso será importar ambas bibliotecas en Visual Studio Code, así como sus módulos `from tkinter import * `, `from import pygame, random` , `import game` ;  se comienza diseñando la pantalla de inicio con su correspondiente fondo, nombre del juego “The Fish Adventure”, y su logo, además se programan sus respectivos botones enlazados a cada nivel, pantalla de about con los datos personales y una caja de texto mediante la cual el jugador podrá insertar su nombre. Esta pantalla inicial es elaborada con Tkinter y se colocan unas dimensiones de  `("900x700")` 

Seguidamente a través de pygame se realiza la pantalla que contiene el nivel 1, se añade un fondo y logo distinto, además de sus sprites, los cuales se mantienen en formato png, es importante mencionar que al insertarlos en pantalla se debió eliminar el relleno que traen por defecto mediante `.convert_alpha()` ;luego se sitúan en la ventana definiendo la posición para los enemigos que iniciará en la coordenada “y” superior, pues el pez se localizará en el margen inferior. 

En cuanto al movimiento del Jugador, se configura para que al presionar las teclas direccionales del teclado pueda dirigirse ya sea a la derecha, izquierda, abajo o arriba, `keystate= pygame.key.get.pressed()` `if keystate [pygame.K_LEFT]:` `self.speed_x=-5` ; asi sucesivamente, la funcion reconoce cuando la persona oprime cada tecla y ese sera el comportamiento que adaptara el pez. Por otro lado, el desplazamiento de los enemigos sera distinto, ya que deben deambular alrededor de la pantalla de juego, por lo tanto, mediante random se establecen las lineas de codigo que seran capaces de asignar al azar una componente vertical y horizontal a cada tiburon, asi como una velocidad diferente. Ejemplificando esto `self.seep_y = random.radrange(WIDTH-self.rect.width)`

Es necesario señalar que se delimitaron los márgenes para que los sprites no se muevan infinitamente y salgan de la pantalla, se muestra el limite del margen inferior `if self.rect.bottom > HEIGTH:` `self.seed_y -=1` . Después de tener los limites definidos se programa para que cada vez que un enemigo choque con un extremo de la pantalla invierta su movimiento a otra posición aleatoria, para el primer nivel el rango que se utiliza es de `(1,4)` para el tiburón 1, y `(-2,5)` para el tiburón 2. Este mismo procedimiento se repite para el segundo y tercer nivel, la diferencia radica en los valores colocados y la cantidad de tiburones, pues en el nivel 1 se añaden 4 tiburones al grupo enemies_sprites, en el nivel 2 van 5 tiburones y finalmente en el nivel 3 se colocan 7 enemigos, con la finalidad de ir aumentando la dificultad.

Mediante el `mixer` se inserta música ambiente a cada nivel y con `sound `se coloca el sonido de impacto que tiene cada tiburón al chocar con los bordes. El formato que se utiliza es mp3 y se define mediante `set_volume `la intensidad con la cual sonará, en este caso se elige de `0.5.`

Por otra parte, se coloca el nombre del jugador mediante una variable global llamada `playername`, la cual podrá almacenar el texto que se introduce en la `text_box`  y colocarlo en cada nivel, a su vez se posiciona las vidas del jugador, el tiempo transcurrido que serán 60 segundos, esto se realiza haciendo una diferencia entre el tiempo que ha pasado y el que pasara, obteniendo el tiempo actual `actual_time= time.time() - start_time`. En cuanto a la puntuación se decide que en el primer nivel estará igualada a los segundos, es decir que cuando se lleven 10 segundos tendrá una puntuación de 10 puntos, en el nivel 2 se irá aumentando el porcentaje de 3 en 3, y el ultimo nivel de 5 en 5.

Finalmente, teniendo el juego casi terminado se implementará el algoritmo de Quicksort para la parte de mejores puntajes, a continuación se explicará un poco de este proceso: se efectuó la búsqueda de algún video que sirviera como inspiración para implementar el algoritmo al juego realizado, afortunadamente se hayo uno que se adapto justo a lo que se necesitaba, los créditos del autor se encuentran en su respectiva referencia bibliográfica.

Una vez que se logra programar el algoritmo, se requiere hacer 3 variables globales más, las cuales corresponden a las puntuaciones obtenidas en el nivel 1, 2 y 3 respectivamente. De igual forma se crea una ventana de tkinter adicional, a la cual se puede acceder con el botón `puntajes` que aparece en la pantalla de inicio. 

Registro de puntuaciones: cuando un jugador ingresa su nombre y procede a jugar los 3 niveles, ese texto ingresado se almacenará como se menciono anteriormente en la variable global `playername`, que luego se utilizara para el ordenamiento de los puntajes mas altos. Obtenidas las 3 puntuaciones, la suma de estas se guardara en `puntuación global` , ese valor final junto con el playername se colocan en una lista que será ordenada mediante el algoritmo quicksort, esto se hace con la ayuda de la función `def quick_sort(lista)` 


***

 ### **3.Resultados:**
Se observa la pantalla de inicio, con su fondo, nombre del juego, botones para cada nivel y caja de texto

![Imagen 1](https://i.imgur.com/z4LsKTn.jpg)


La imagen muestra la pantalla de about

![Imagen 2](https://i.imgur.com/wXalZEV.jpg)


Se inserta el jugador al nivel 1 

![Imagen 3](https://i.imgur.com/udDG7Oe.jpg)


Movimiento del jugador mediante las teclas direccionales 

![Imagen 4](https://i.imgur.com/GLDUJCP.jpg)


Se añaden los enemigos a la pantalla de juego 

![Imagen 5](https://i.imgur.com/A3BMA4h.jpg)


Movimiento y posición al azar de los tiburones 

![Imagen 6](https://i.imgur.com/QcyRnXk.jpg)


Se coloca la puntuación tiempo transcurrido y vida del jugador, al nivel 1

![Imagen 7](https://i.imgur.com/SI93kFQ.jpg)


Colisión del jugador con un enemigo, viéndose reflejado en una vida menos 

![Imagen 8](https://i.imgur.com/QzOQIzU.jpg)


Se agrega el nombre del jugador en pantalla

![Imagen 9](https://i.imgur.com/f3ZOLDx.jpg)


Nivel 2 completo 

![Imagen 10](https://i.imgur.com/ecGpv1g.jpg)


Nivel 3 completo

![Imagen 11](https://i.imgur.com/EH2F0gQ.jpg)


Pantalla de inicio junto al botón de puntajes

![Imagen 12](https://i.imgur.com/biyaI9X.jpg)


Ventana de mejores puntajes

![Imagen 13](https://i.imgur.com/nc176Xt.jpg)


Segmento de código del algoritmo Quicksort

![Imagen 14](https://i.imgur.com/Pdmd77K.jpg) 


***

### **4.Referencias Bibliográficas:**

Araya,L.(2021). Proyecto 2. Especificaciones segundo proyecto. https://tecdigital.tec.ac.cr/dotlrn/classes/E/CE1102/S-1-2021.CA.CE1102.3/evaluation/view//11/02/58/95/0/110259022?revision%5fid=110259022

Flaticon. (s. f.). Flaticon, the largest database of free vector icons. https://www.flaticon.com/

Ortiz Ordoñez, J. [John Ortiz Ordoñez (InfZero)]. (2020, 11 febrero). Python - Ejercicio 613: Crear una Función Personalizada para el Algoritmo de Ordenamiento Quicksort [Vídeo]. YouTube. https://www.youtube.com/watch?v=_8WxIOIsj7Y&feature=youtu.be


