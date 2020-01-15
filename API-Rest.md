## API REST Provisional:
* **Simples:**
    * Bienvenida:

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /welcome            | Devuelve la página principal de nuestro proyecto (actualmente solo saluda)  |
    | GET        | /*                  | Actualmente se ha implementado para que redirija todo a /welcome |

* **Peliculas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculas/uploadTable?key=1234          | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculas/upload   | Crear la tabla pero borra si existía para no crear conflicto
    | GET        | /peliculas/selectAll                  | Devuelve una lista de todas las películas. Admite varias querys que filtran las películas que se muestran en la respuesta |
    | | ?actor=x | Lista todas las películas en las que ha participado x actor |
    | | ?director=x| Lista todas las películas dirigidas por x director |
    | | ?guionista=x| Lista todas las películas escritas por x guionista |
    | | ?year=x |  Lista de todas las películas que sean del año x |
    | | ?year=x-y  |  Lista de todas las películas que sean del año x al año y (ambos incluidos) |
    | | ?adultos=si/no| Elige mostrar solamente las películas de adultos (si) o no mostrarlas(no). Por defecto muestra todas |
    | | ?time=> duracion |  Devuelve una lista de todas las peliculas mayores de esa duración ordenadas de menor a mayor.|
    | | ?time=< duracion |  Devuelve una lista de todas las peliculas menores de esa duración ordenadas de menor a mayor.|
    | | ?time= duracion |  Devuelve una lista de todas las peliculas con esa duración.|
    | | ?time=> duracion1-duracion2 |  Devuelve una lista de todas las peliculas dentro del rango de duracion de las peliculas(la duración1 a de ser menor que la duracion2) ordenadas de menor a mayor.|
    | | ?titulo=x |  Lista de todas las películas cuyo título empiece por x |
    | GET        | /peliculas/searchByGenero  | Muestra los diferentes géneros obtenidos en la base de datos y envía un formulario con la opción correcta  |
    |GET         | /peliculas/filmsByGenero  | Devuelve una lista de las películas según el género elegido por el usuario |
    |GET         | /peliculas/ranking | Devuelve una lista de las 10 peliculas mejor valoradas y un formulario para elegir el tipo de filtro deseado |
    |GET         | /peliculas/ranking?actor=x | Devuelve una lista de las películas ordenadas por ranking del actor x elegido por el usuario |
    |GET         | /peliculas/ranking?director=x | Devuelve una lista de las películas ordenadas por ranking del director x elegido por el usuario |
    |GET         | /peliculas/ranking?guionista=x | Devuelve una lista de las películas ordenadas por ranking del guionista x elegido por el usuario |
    |GET         | /peliculas/ranking?genero=x | Devuelve una lista de las películas ordenadas por ranking del género x elegido por el usuario |
    |GET         | /peliculas/calificacion | Permite elegir entre películas de niños y películas de adulto |

* **Actores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /actores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /actores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /actores/selectAll  |  Devuelve una lista de todos los actores|
    | GET        | /actores/selectActByFechaNac?fecha_nac=... | Devuelve una lista de los actores nacidos en el año fecha_nac.
    | GET        | /actores/selectActMuertos | Devuelve una lista de los actores que han muerto ya.
    | GET        | /actores/selectActByIntervaloNac?fecha_in=...?fecha_fin=... | Devuelve una lista de los actores nacidos entre los años fecha_in y fecha_fin.

* **PeliculasActores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasactores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasactores/upload   | Crear la tabla pero borra si existía para no crear conflicto |

* **Directores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /directores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /directores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /directores/selectAll  |  Devuelve una lista de todos los directores|

* **PeliculasDirectores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasdirectores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasdirectores/upload   | Crear la tabla pero borra si existía para no crear conflicto |

* **Guionistas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /guionistas/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /guionistas/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /guionistas/selectAll  |  Devuelve una lista de todos los guionistas|

* **PeliculasGuionistas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasguionistas/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasguionistas/upload   | Crear la tabla pero borra si existía para no crear conflicto |


* **Géneros:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /generos/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /generos/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /generos/selectAll  | Devuelve una lista de todos los géneros|

* **PelículasGéneros:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasgeneros/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasgeneros/upload   | Crear la tabla pero borra si existía para no crear conflicto  |
