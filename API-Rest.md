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
    | GET  | /peliculas/uploadTable?key=1234 | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST | /peliculas/upload | Crear la tabla pero borra si existía para no crear conflicto |
    | GET  | /peliculas/selectAll | Devuelve una lista de todas las películas. Admite varias querys que filtran las películas que se muestran en la respuesta |
    | | ?titulo=x |  Lista de todas las películas cuyo título empiece por x |
    | | ?actor=x | Lista todas las películas en las que ha participado x actor |
    | | ?director=x| Lista todas las películas dirigidas por x director |
    | | ?guionista=x| Lista todas las películas escritas por x guionista |
    | | ?year=x |  Lista de todas las películas que sean del año x |
    | | ?year=x-y  |  Lista de todas las películas que sean del año x al año y (ambos incluidos) |
    | | ?idioma=x  |  Muestra las películas con el título en el idioma elegido, o el título por defecto si no está en ese idioma. Los idiomas integrados son ES (español), ES-ca (catalán), FR (francés), IT (italiano) y DE (alemán).|
    | | ?adultos=si/no| Elige mostrar solamente las películas de adultos (si) o no mostrarlas(no). Por defecto muestra todas |
    | | ?time=> d |  Devuelve una lista de todas las películas mayores de esa duración ordenadas de menor a mayor.|
    | | ?time=< d |  Devuelve una lista de todas las películas menores de esa duración ordenadas de menor a mayor.|
    | | ?time= d |  Devuelve una lista de todas las películas con esa duración.|
    | | ?time=> d1-d2 |  Devuelve una lista de todas las películas dentro del rango de duración de las peliculas(la duración1 a de ser menor que la duracion2) ordenadas de menor a mayor.|
    | GET  | /peliculas/ranking | Devuelve una lista de las 10 películas mejor valoradas y un formulario para elegir el tipo de filtro deseado (actor,director,guionista,genero o una combinación de varios de estos) |
    | | ?actor=x | Lista las películas ordenadas por ranking del actor x elegido por el usuario |
    | | ?director=x | Lista las películas ordenadas por ranking del director x elegido por el usuario |
    | | ?guionista=x | Lista las películas ordenadas por ranking del guionista x elegido por el usuario |
    | | ?genero=x | Devuelve una lista de las películas ordenadas por ranking del género x elegido por el usuario |
    | GET  | /peliculas/calificacion | Permite introducir una película y ver si es o no de adultos |
    | GET  | /peliculas/searchByGenero  | Muestra los diferentes géneros obtenidos en la base de datos y envía un formulario con la opción correcta  |
    | GET  | /peliculas/filmsByGenero  | Devuelve una lista de las películas según el género elegido por el usuario |

* **Actores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /actores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /actores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /actores/selectAll  |  Devuelve una lista de todos los actores|
    | GET        | /actores/selectActByFechaNac?fecha_nac=... | Devuelve una lista de los actores nacidos en el año fecha_nac.
    | GET        | /actores/selectActMuertos | Devuelve una lista de los actores que han muerto ya.
    | GET        | /actores/selectActByIntervaloNac?fecha_in=...?fecha_fin=... | Devuelve una lista de los actores nacidos entre los años fecha_in y fecha_fin.

* **Directores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /directores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /directores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /directores/selectAll  |  Devuelve una lista de todos los directores|
    | GET        | /directores/selectDirByFechaNac?fecha_nac=... | Devuelve una lista de los directores nacidos en el año fecha_nac.
    | GET        | /directores/selectDirMuertos | Devuelve una lista de los directores que han muerto ya.
    | GET        | /directores/selectDirByIntervaloNac?fecha_in=...?fecha_fin=... | Devuelve una lista de los directores nacidos entre los años fecha_in y fecha_fin.


* **Guionistas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /guionistas/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /guionistas/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /guionistas/selectAll  |  Devuelve una lista de todos los guionistas|
    | GET        | /guionistas/selectGuioByFechaNac?fecha_nac=... | Devuelve una lista de los guionistas nacidos en el año fecha_nac.
    | GET        | /guionistas/selectGuioMuertos | Devuelve una lista de los guionistas que han muerto ya.
    | GET        | /actores/selectGuioByIntervaloNac?fecha_in=...?fecha_fin=... | Devuelve una lista de los guionistas nacidos entre los años fecha_in y fecha_fin.



* **Géneros:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /generos/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /generos/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /generos/selectAll  | Devuelve una lista de todos los géneros|

* **PeliculasActores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasactores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasactores/upload   | Crear la tabla pero borra si existía para no crear conflicto |

* **PeliculasDirectores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasdirectores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasdirectores/upload   | Crear la tabla pero borra si existía para no crear conflicto |

* **PeliculasGuionistas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasguionistas/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasguionistas/upload   | Crear la tabla pero borra si existía para no crear conflicto |

* **PelículasGéneros:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculasgeneros/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculasgeneros/upload   | Crear la tabla pero borra si existía para no crear conflicto  |
