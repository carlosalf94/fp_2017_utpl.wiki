# La clase estándar Scanner
La clase Scanner de Java provee métodos para leer valores de entrada
de varios tipos y está localizada en el paquete java.util. Los valores de
entrada pueden venir de varias fuentes, incluyendo valores que se entren por
el teclado o datos almacenados en un archivo.
Para utilizar esa clase tenemos que crear primero un objeto de ella
para poder invocar sus métodos. La siguiente declaración crea un objeto de la
clase Scanner que lee valores de entrada del teclado.

**Scanner teclado = new Scanner(System.in);**

# Scanner teclado

Este codigo declara una variable llamado teclado. El tipo de data de esta variable es Scanner. Ya que Scanner es una clase, la variable teclado es un objeto de la clase Scanner.

La segunda parte:

****= new Scanner(System.in);****

Lo primero que vemos es el simbolo =, lo cual esta asignando un valor a la variable teclado. El valor es Scanner(System.in) que en palabras comunes esta diciendo que el valor de teclado es lo que System.in tenga. Osea, cuando un usuario presiona una tecla, la computadora convierte esta informacion en bytes. Estos bytes son guardados en el objeto System.in, y por ultimo son asignados a la variable teclado. Despues del simbolo = vemos la palabra clave new lo cual crea un nuevo objeto en la memoria, el tipo de objeto que creara es Scanner(System.in), basicamente esta reservando memoria en la computadora para que se pueda guardar la informacion de System.in.

****A continuacion  el siguiente ejemplo para dar mas claridad:****

* int edad# ;
* Scanner teclado = new Scanner(System.in);
* System.out.println(“Que edad tienes”);
* edad = teclado.nextInt();

****Metodos****:
* nextByte
* nextDouble
* nextFloat
* nextInt
* nextLine
* nextLong

La mayoria de estos metodos se sobre entienden. Hay 2 que necesitan un poco mas de explicacion. El metodo nextByte no significa que va a reconvertir la informacion en bytes, sino que va a transformar la informacion en el valor byte la cual puede ser un numero del -128 al +127. El siguiente metodo que quisiera explicar es nextLine, nextLine convierte los bytes
