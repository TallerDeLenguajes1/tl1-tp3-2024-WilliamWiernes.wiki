### :question: En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

:black_nib: La diferencia entre memoria dinámica y estática radica en que, en la primera, la información se guarda de forma aleatoria, mientras que en el segundo de manera secuencial, siendo esta última más veloz, pero así mismo, más costosa en términos de espacio. En la memoria dinámica, la asignación puede suceder en cualquier momento durante la ejecución del programa, siendo responsabilidad del programar de liberar la misma del *HEAP*. En la estática, el tamaño de las variables se debe conocer al momento de realizar la compilación, y del *STACK*, la memoria se libera automáticamente.  

Utilizamos la memoria dinámica (haciendo uso de funciones como `malloc()`, `calloc()` o `realloc()`) cuando no conocemos con antelación la cantidad de memoria a reservar, mientras que la estática requiere que declaremos de forma anticipada la cantidad de memoria a utilizar.




