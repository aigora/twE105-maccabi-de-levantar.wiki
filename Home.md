Bienvenido a la wiki de **Minijuegos**!


Aquí podrás encontrar toda la información necesaria para poder usar y disfrutar del programa a la perfección. Desde un tutorial sobre cómo jugar correctamente hasta imágenes y vídeos de ejemplos. Esperemos que le sea de gran ayuda!

Contenido del trabajo:

El programa consiste en una plataforma de minijuegos interactiva que cuenta con 3 minijuegos clásicos: cifras y letras, hundir la flota y trivial. Al finalizar cada juego, el jugador recibe (dependiendo de su desempeño en el juego) una serie de puntos, que se traducen en tickets que puede usar en una tienda virtual para adquirir premios.

Funcionalidades implementadas en el programa: 

El programa cuenta con una gran serie de funcionalidades, para empezar cuenta con una opción inicial de jugador o administrador la cuál te permite modificar las listas de la tienda y de animales. Aquí podemos observar esta funcionalidad: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/OpciónAdmin.jpg)

A continuación accedemos a un menú principal mediante el cuál podemos acceder a las distintas partes de los minijuegos o incluso salir del programa: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/MenúPrincipal.jpg)

En la opción de cifras y letras nos encontramos el primer juego del programa, el cuál reta a nuestro intelecto, nos da la opción de leer las instrucciones y nos deja elegir entre cifras o letras. El inicio es el siguiente: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/PrincipioCifrasyLetras.jpg)

En la opción de hundir la flota podemos disponer de un tablero similar a cualquier juego de hundir la flota en cualquier plataforma. El resultado obtenido es: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/TableroHundirFlota.jpg)

En la opción del trivial, nos permite empezar a jugar a este maravilloso juego con una introducción acerca del juego y la elección (disponible en todos los juegos) de leer las instrucciones. La disposición es la siguiente: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/PrincipioTrivial.jpg)

Finalmente la opción de la tienda te muestra todos los premios posibles y los puntos que se necesitan para obtenerlos. El escaparate es el siguiente: ![](https://github.com/aigora/twE105-maccabi-de-levantar/blob/master/Images/Tienda.jpg)


Funciones implementadas, sus prototipos y organización:

Como se puede comprobar sin ningún tipo de problema, el programa está dividido principalmente en tres minijuegos: _Cifras y letras_,_Hundir la flota_ y _Trivial_. Esta forma de organizar el trabajo fue pensada para una mayor precisión en cada parte del código y una mejor organización a la hora de estructurar el programa. Cada componente del equipo se ha encargado personalmente de cada juego y las partes generales, como el diagrama de flujo o esta misma wiki, han sido repartidas equitativamente para que cada uno tengo la misma cantidad de trabajo y se centre en el éxito de cada parte para un resultado final exitoso.

El _main_ del código está principalmente formado por 4 funciones: `int cifrasyletras(int *tickets)`,`int hundirlaflota(int *tickets)`,`int trivial(int *tickets)`,`void tienda(int *tickets)`. Una con cada juego y la opción de tienda. No obstante, cada función tiene dentro sus propias funciones. Otra función global es la de ` int instrucciones()` cuya función es mostrar las instrucciones si el usuario lo desea, también están las funciones globales ` void listanimales()` y `void listatienda()` que permiten modificar a los administradores los ficheros _tienda.txt_ y _animales.txt_. A continuación podemos encontrar funciones para escribir letras con delay `int imprime(char frase[], int s, int e)`, generar números aleatorios dentro de un intervalo que escribimos como imput ` int numal(int num1, int num2)` y una función ` void semilla()` para no generar siempre los mismos números aleatorios. Dentro del cifras y letras existen funciones para generar consonantes y vocales al azar, generar las puntuaciones en ambos juegos, comprobar que los números y operadores introducidos son correctos, comprobar que los animales existen, comprobar que las letras pertenecen al vector de letras disponibles, una calculadora para operar, comprobar que el número obtenido es el ganador.. En el trivial las funciones se encargan de: comprobar que la solución es la correcta y dar puntuación en función de ello siempre y cuando esté dentro del tiempo, para comprobar que la pregunta no es repetida, para "lanzar el dado"... Y finalmente en el hundir la flota hay funciones para que la máquina dispare al azar, para que el jugador dispare (estas funciones abarcan todas las opciones que pueden pasar al disparar ya sea al agua, dando a un barco o hundiéndolo), para ver el tablero como una matriz y sea todo mucho más realista, para generar barcos al azar, para comprobar que la colocación de barcos del usuario es correcta y posible, para la animación del disparo y para generar la puntuación. Todas las funciones en el código están comentadas para ver y comprender qué realiza cada una.


Ficheros:

El programa está formado por diversos archivos, entre ellos, tres ficheros con extensión .txt. Ellos son: _animales.txt_, _usuarios.txt_ y _tienda.txt_. Cada fichero tiene su función imprescindible en el transcurso del programa.

Para empezar, el fichero _tienda.txt_, es un fichero que contiene la opción tienda del programa. Esta opción, a la que puedes acceder desde el menú, te permite canjear los puntos conseguidos en los tres minijuegos a lo largo de tus partidas por premios disponibles como por ejemplo un llavero o una pelota saltarina. Utilizanco una función en el archivo _.c_, el programa detecta mediante un _gets()_ el premio que solicita el jugador y si coincide con el premio introducido anteriormente en el fichero, que lo detecta entre _;_ con un _fscanf_,  podrá conseguirlo siempre y cuando tenga los puntos suficientes para adquirirlo.

Como usuario puedes ir acumulando puntos a medida que vas jugando y ganando juegos pero, ¿y si tienes que parar para descansar o tienes algo que hacer? No te preocupes porque el fichero _usuarios.txt_ guarda tu nombre de usuario y acumula la puntuación que vas consiguiendo a lo largo de tu aventura. Al abrir el juego, basta con que introduzcas el mismo nombre de usuario y ahí tendrás disponible tu puntuación para poder canjearla o ahorrarla, lo que el usuario prefiera. ¿Cómo se consigue esto? El usuario introduce un nombre al empezar el juego y el programa lo introduce al fichero _usuarios.txt_ y lo almacena. La próxima vez que el usuario quiera acceder y el programa detecte que el nombre coincide con el nombre introducido anteriormente en el fichero, conservara su puntuación intacta.

Por último, el fichero _animales.txt_ realiza una función vital en este caso para el juego de: cifras y letras. Si eliges la opción de las letras, el juego consiste en introducir nombres de animales con letras generadas al azar. No obstante, almacenar todos los animales existentes es algo complicado, pero gracias a este fichero se convierte en algo más accesible. Mediante un programa _.c_ realizado aparte, mediante un bucle _while (strcmp(animal)!="fin")_ el administrador introduce animales que se van escribiendo en el fichero separados por _;_. Finalmente en una función del proyecto principal el programa compara el animal introducido por el usuario con los animales del fichero y si coinciden, el animal es válido, sino, el animal no es aceptado y tienes que seguir intentándolo.




