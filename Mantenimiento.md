### **Práctica Mantenimiento**

Tras realizar la prueba de Testing, se ha procedido a solventar algunos de los errores encontrados en el proyecto,
todos ellos han sido documentados y especificados en un Plan de Mantenimiento. Para ver qué errores íbamos a corregir, lo primero que hicimos fue modificar el pom.xml para que este añadiese plugins que nos permitiesen ver algunos bugs o errores de estilo que tiene el proyecto. Podemos ver como quedó el pom tras añadir los plugins en este commit:

[Commit con el pom.xml modificado](https://github.com/Agustin6199/ISO_II_C1_04_TEST/commit/7c0d97e90fdd1fcf2b6d50cfea230393fd403ad4)

Una vez vimos todos los errores que había en el proyecto, especificamos un Plan de Mantenimiento en el que establecimos el conjunto de errores que iba a ser arreglado mediante el mantenimiento. El **Plan de Mantemiento** se encuentra en el siguiente enlace:

* [Plan de Mantenimiento](https://drive.google.com/file/d/1ILKzhSkVNeoyO4cwQ_nZWaYOMM0Xxqya/view?usp=sharing)

Con el Plan de Mantenimiento especificado se creo una rama en Github denominada Mantenimiento, junto con un issue por cada error que iba a ser arreglado. En esta rama se ha ejecutado el plan de mantenimiento, cada miembro del equipo a llevado a cabo el mantenimiento de 2 de los issues que teníamos. Con el último commit del proyecto en esta rama llamada Mantenimiento, se pueden generar los reports post-mantenimiento, a continuación vamos a mostrar una pequeña comparación en imagenes de ambos reports.

[Último commit de la rama Mantenimiento](https://github.com/Agustin6199/ISO_II_C1_04_TEST/tree/Mantenimiento)

### Comparación reports antes y después del mantenimiento

Tras realizar y seguir nuestro plan de mantenimiento, os mostraremos una comparativa de los cambios que se han realizado.

-En el plugin de FindBugs :

[Imagen del plugin FindBugs antes del mantenimiento  ](https://drive.google.com/open?id=1nsG-928j5OvLAWc7GiXJ0he__F0cpV_a)

[Imagen del plugin FindBugs después del mantenimiento ](https://drive.google.com/open?id=1LK-fKk2FsJEhw23vwr_6iZAbpdP2VAZV)

Como se puede observar al principio había 7 bugs. Tras seguir el plan de mantenimiento donde explicamos la solución a seguir para resolver uno de los bugs, se puede observar que se cumple satisfactoriamente, con lo que ahora solo hay 6.

-En el plugin Surefire Report:

[Imagen del plugin Surefire Report antes del manteminiento ](https://drive.google.com/open?id=1SMwUyrR-kaYlLr6UDgKSqnwb3FAkQc8C)

[Imagen del plugin Surefire Report  depués del mantemiento ](https://drive.google.com/open?id=1xgzIbTHBAIpBXzp0mysdJ0n7NFCCQ1kI)

Como se puede  observar en la imagen de antes del mantenimiento, nos encontramos con 123 test y en la de después con 124 test, se debe a que uno de los test generados producía un error, y en el plan de manteamiento se explica el proceso a seguir para la resolución  de este problema y que es resuelto satisfactoriamente.

-En el plugin Checkstyle:

[Imagen del plugin Checkstyle antes del mantenimiento ](https://drive.google.com/open?id=1JGg1wEq8omHtkGI-o04z-BmRpPyuC1M7)

[Imagen del plugin Checkstyle después del mantenimiento ](https://drive.google.com/open?id=14d8o9UcuhmGbd83D-fDK75n6-1mAihtx)

Como se puede observar tras seguir nuestro plan de manteamiento se han corregido una cantidad notable de errores recogidos en este plugin, pasando de 656 a 650. 

Todas las soluciones a estos errores están documentadas y explicadas en nuestro  [Plan de Mantenimiento](https://drive.google.com/file/d/1ILKzhSkVNeoyO4cwQ_nZWaYOMM0Xxqya/view?usp=sharing)

