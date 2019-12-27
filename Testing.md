### **Práctica Testing**

En esta página de la Wiki vamos a exponer cómo se ha realizado la parte de Testing de la práctica.

Lo primero que hicimos para esta práctica fue descargarnos el proyecto denominado "banco3capas2019" otorgado por los profesores de la asignatura. Este proyecto se subió en el commit inicial de nuestro repositorio, ya que será el proyecto sobre el que realizaremos las labores de Testing.

Sobre este proyecto se cambió el pom.xml para tratar las diferentes dependencias necesarias para generar los reports indicados para la práctica. El pom.xml resultante de aplicar dichos cambios podemos verlo en el siguiente enlace:

[Commit en el que se modifica el pom.xml por primera vez](https://github.com/Agustin6199/ISO_II_C1_04_TEST/commit/b384552a43d58e4f11c358942c8fde0a8cd70c2c#diff-600376dffeb79835ede4a0b285078036)

Con el pom modificado, se realizó un commit sobre la rama master. Después de esto se crearon 4 ramas, una por cada integrante del equipo, con el objetivo de que cada uno implementase unos casos de prueba sobre el proyecto, y una vez estos estuviesen implementados, se realizase un merge de su rama con la rama master.
El diseño de los diferentes casos de prueba implementados está explicado en el siguiente documento:

[Documento de diseño de los casos de prueba](https://drive.google.com/file/d/12rjGJq5cxIteRFggVwpLh2M1TvXoIc7D/view?usp=sharing)

Debido a no superar el objetivo, el cual era asegurar como mínimo un 75% de cobertura, diseñamos mas casos de prueba a fin de conseguirlo, los cuales se especifican en el siguiente documento. Y obtuvimos un 80% de cobertura.

[Documento de diseño de los casos de prueba V1.2](https://drive.google.com/file/d/1TG-zMF2RlHhDNEw_8dN1KinLN8I0Tuoz/view?usp=sharing)

Una vez se implementaron todos los casos de prueba, y se realizó el merge de todas las ramas con la rama master, se procedió a generar los reports indicados para la práctica, mediante la ejecución del comando mvn site:site sobre el proyecto. Estos se pueden reports de testing se pueden generar a partir del proyecto del siguiente commit:

[Commit para generar los reports de Testing](https://github.com/Agustin6199/ISO_II_C1_04_TEST/commit/7c0d97e90fdd1fcf2b6d50cfea230393fd403ad4)