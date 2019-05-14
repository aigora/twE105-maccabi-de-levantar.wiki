Bienvenido a la wiki de **Minijuegos**!


Aquí podrás encontrar toda la información necesaria para poder usar y disfrutar del programa a la perfección. Desde un tutorial sobre cómo jugar correctamente hasta imágenes y vídeos de ejemplos. Esperemos que le sea de gran ayuda!

Ficheros:
El programa está formado por diversos archivos, entre ellos, tres ficheros con extensión .txt. Ellos son: _animales.txt_, _usuarios.txt_ y _tienda.txt_. Cada fichero tiene su función imprescindible en el transcurso del programa.

Para empezar, el fichero _tienda.txt_, es un fichero que contiene la opción tienda del programa. Esta opción, a la que puedes acceder desde el menú, te permite canjear los puntos conseguidos en los tres minijuegos a lo largo de tus partidas por premios disponibles como por ejemplo un llavero o una pelota saltarina. Utilizanco una función en el archivo _.c_, el programa detecta mediante un _gets()_ el premio que solicita el jugador y si coincide con el premio introducido anteriormente en el fichero, que lo detecta entre _;_ con un _fscanf_,  podrá conseguirlo siempre y cuando tenga los puntos suficientes para adquirirlo.

Como usuario puedes ir acumulando puntos a medida que vas jugando y ganando juegos pero, ¿y si tienes que parar para descansar o tienes algo que hacer? No te preocupes porque el fichero _usuarios.txt_ guarda tu nombre de usuario y acumula la puntuación que vas consiguiendo a lo largo de tu aventura. Al abrir el juego, basta con que introduzcas el mismo nombre de usuario y ahí tendrás disponible tu puntuación para poder canjearla o ahorrarla, lo que el usuario prefiera. ¿Cómo se consigue esto? El usuario introduce un nombre al empezar el juego y el programa lo introduce al fichero _usuarios.txt_ y lo almacena. La próxima vez que el usuario quiera acceder y el programa detecte que el nombre coincide con el nombre introducido anteriormente en el fichero, conservara su puntuación intacta.

Por último, el fichero _animales.txt_ realiza una función vital en este caso para el juego de: cifras y letras. Si eliges la opción de las letras, el juego consiste en introducir nombres de animales con letras generadas al azar. No obstante, almacenar todos los animales existentes es algo complicado, pero gracias a este fichero se convierte en algo más accesible. Mediante un programa _.c_ realizado aparte, mediante un bucle _while (strcmp(animal)!="fin")_ el administrador introduce animales que se van escribiendo en el fichero separados por _;_. Finalmente en una función del proyecto principal el programa compara el animal introducido por el usuario con los animales del fichero y si coinciden, el animal es válido, sino, el animal no es aceptado y tienes que seguir intentándolo.




