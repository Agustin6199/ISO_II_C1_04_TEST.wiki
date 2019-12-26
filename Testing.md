### **Práctica Testing**

En esta página de la Wiki vamos a exponer cómo se ha realizado la parte de Testing de la práctica.

Lo primero que hicimos para esta práctica fue descargarnos el proyecto denominado "banco3capas2019" otorgado por los profesores de la asignatura. Este proyecto se subió en el commit inicial de nuestro repositorio, ya que será el proyecto sobre el que realizaremos las labores de Testing.

Sobre este proyecto se cambió el pom.xml para tratar las diferentes dependencias necesarias para generar los reports indicados para la práctica. El pom.xml resultante de aplicar dichos cambios podemos verlo en el siguiente enlace:

pom.xml

Con el pom modificado, se realizó un commit sobre la rama master. Después de esto se crearon 4 ramas, una por cada integrante del equipo, con el objetivo de que cada uno implementase unos casos de prueba sobre el proyecto, y una vez estos estuviesen implementados, se realizase un merge de su rama con la rama master.
El diseño de los diferentes casos de prueba implementados está explicado en el siguiente documento:

[Documento de diseño de los casos de prueba](https://drive.google.com/file/d/12rjGJq5cxIteRFggVwpLh2M1TvXoIc7D/view?usp=sharing)

[Documento de diseño de los casos de prueba V1.2](https://drive.google.com/file/d/1TG-zMF2RlHhDNEw_8dN1KinLN8I0Tuoz/view?usp=sharing)

Una vez se implementaron todos los casos de prueba, y se realizó el merge de todas las ramas con la rama master, se procedió a generar los reports indicados para la práctica, mediante la ejecución del comando mvn site:site sobre el proyecto. Los reports generados se pueden ver en el siguiente enlace:

Report Testing