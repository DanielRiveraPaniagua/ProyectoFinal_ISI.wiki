* **Simples:**
    * Bienvenida:

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /welcome            | Devuelve la página principal de nuestro proyecto (actualmente solo saluda)  |
    | GET        | /*                  | Devuelve un error 404 que permite redirigir a /welcome |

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
    | | ?genero=x1&genero=x2 | Lista de todas las películas filtrada por varios géneros |
    | | ?year=x |  Lista de todas las películas que sean del año x |
    | | ?year=x-y  |  Lista de todas las películas que sean del año x al año y (ambos incluidos) |
    | | ?idioma=x  |  Muestra las películas con el título en el idioma elegido, o el título por defecto si no está en ese idioma. Los idiomas integrados son ES (español), ES-ca (catalán), FR (francés), IT (italiano) y DE (alemán).|
    | | ?adultos=si/no| Elige mostrar solamente las películas de adultos (si) o no mostrarlas(no). Por defecto muestra todas |
    | | ?duracion=> d |  Devuelve una lista de todas las películas mayores de esa duración ordenadas de mayor a menor.|
    | | ?duracion=< d |  Devuelve una lista de todas las películas menores de esa duración ordenadas de mayor a menor.|
    | | ?duracion= d |  Devuelve una lista de todas las películas con esa duración.|
    | | ?duracion=> d1-d2 |  Devuelve una lista de todas las películas dentro del rango de duración de las peliculas(la duración1 a de ser menor que la duracion2) ordenadas de mayor a menor.|
    | | ?rating=r1-r2 |  Devuelve una lista de todas las películas dentro del rango de rating de las peliculas.|
    | | ?rating=<r1 |  Devuelve una lista de todas las películas menores al rating dado.|
    | | ?rating=>r1 |  Devuelve una lista de todas las películas mayores al rating dado.|
    | | ?rating=r1 |  Devuelve una lista de todas las películas iguales al rating dado.|
    | | ?nvotos=> n1 |  Devuelve una lista de todas las películas mayores de ese número de votos ordenadas de mayor a menor.|
    | | ?nvotos=< n1 |  Devuelve una lista de todas las películas menores de ese número de votos ordenadas de mayor a menor.|
    | | ?nvotos= n1 |  Devuelve una lista de todas las películas con ese número de votos.|
    | | ?nvotos=> n1-n2 |  Devuelve una lista de todas las películas dentro del rango de número de votos de las peliculas(el n1 a de ser menor que el n2) ordenadas de mayor a menor.|
    | | ?order=x | Devuelve la lista de las películas ordenadas por el criterio que el usuario quiera (titulo, año, duracion, rating, nvotos) |
    | | ?format=json |  Devuelve una lista de todas las películas en formato JSON.|
    | | ?format=links |  Devuelve una lista de todas las películas con hipervinculos que enlazan a /peliculas/info.|
    | | ?rating=r1 |  Devuelve una lista de todas las películas iguales al rating dado.|
    | GET  | /peliculas/ranking | Devuelve una lista de las 10 películas mejor valoradas y un formulario para elegir el tipo de filtro deseado (actor,director,guionista,genero o una combinación de varios de estos) |
    | | ?actor=x | Lista las películas ordenadas por ranking del actor x elegido por el usuario |
    | | ?director=x | Lista las películas ordenadas por ranking del director x elegido por el usuario |
    | | ?guionista=x | Lista las películas ordenadas por ranking del guionista x elegido por el usuario |
    | | ?genero=x | Devuelve una lista de las películas ordenadas por ranking del género x elegido por el usuario |
    | GET  | /peliculas/calificacion | Permite introducir una película y ver si es o no de adultos |
    | GET  | /peliculas/filmoftheyear?year=año&score=best/worst  | Devuelve la mejor o peor pelicula de ese año. Si solo le metes el año te sale la mejor por defecto.|
    | GET | /peliculas/filmsbymood |  Formulario para poder meter el mood por el usuario, tras esto se redirigira al mood correspondiente.|    
    | | ?mood=triste/feliz/atrevido/ indiferente/chill  | Devuelve una lista con hasta 20 peliculas pertenecientes a los géneros asociados para el estado de animo introducido.|
    | GET | /peliculas/info | Formulario para introducir el nombre de una película y extraer su información completa |
    | | ?id=x | Búsqueda en base al id |
    | | ?titulo=x | Búsqueda en base al título |

* **Actores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /actores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /actores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /actores/selectAll  |  Devuelve una lista de todos los actores|
    | | ?id_act=... | Devuelve el actor con ese id |
    | | ?name=... | Devuelve una lista de los actores que empiezan por ese nombre |
    | | ?fecha_nac=... | Devuelve una lista de los actores nacidos en ese año. Separando dos fechas con "-" busca un rango|
    | | ?fecha_muer=... | Devuelve una lista de los actores muertos en ese año. Separando dos fechas con "-" busca un rango |
    | | ?guionista=x | Actores que han trabajado con guionista x |
    | | ?director=x | Actores que han trabajado con director x |
    | | ?titulo=x | Actores que han trabajado en la película x |
    | GET        | /actores/selectActByCercania?actor=... | Devuelve la lista de actores clasificados por cercanía al actor seleccionado |
    | | ?dist_max = ... | Indica la distancia a partir de la cuál se considerarán actores con porcentaje de similitud 0% (dist_max > 0) |
    | | ?factor = ... | Indica el porcentaje de actores escogidos (en base a su popularidad) para cada porcentaje de similitud (0 >= factor >= 1) |
    | GET | /actores/info | Formulario para introducir el nombre de un actor y extraer su información completa |
    | | ?id=x | Búsqueda en base al id |
    | | ?nombre=x | Búsqueda en base al nombre |

* **Directores:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /directores/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /directores/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /directores/selectAll  |  Devuelve una lista de todos los directores|
    | | ?id_dir=... | Devuelve el director con ese id |
    | | ?name=... | Devuelve una lista de los directores que empiezan por ese nombre |
    | | ?fecha_nac=... | Devuelve una lista de los directores nacidos en ese año. Separando dos fechas con "-" busca un rango |
    | | ?fecha_muer=... | Devuelve una lista de los directores muertos en ese año. Separando dos fechas con "-" busca un rango |
    | | ?actor=x | Directores que han trabajado con actor x |
    | | ?guionista=x | Directores que han trabajado con guionista x |
    | | ?titulo=x | Directores que han trabajado en la película x |
    | GET | /actores/info | Formulario para introducir el nombre de un actor y extraer su información completa |
    | | ?id=x | Búsqueda en base al id |
    | | ?nombre=x | Búsqueda en base al nombre |

* **Guionistas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /guionistas/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST | /guionistas/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET | /guionistas/selectAll  |  Devuelve una lista de todos los guionistas|
    | | ?id_guio=... | Devuelve el guionista con ese id |
    | | ?name=... | Devuelve una lista de los guionistas que empiezan por ese nombre |
    | | ?fecha_nac=... | Devuelve una lista de los guionistas nacidos en ese año. Separando dos fechas con "-" busca un rango |
    | | ?fecha_muer=... | Devuelve una lista de los guionistas muertos en ese año. Separando dos fechas con "-" busca un rango |
    | | ?actor=x | Guionistas que han trabajado con actor x |
    | | ?director=x | Guionistas que han trabajado con director x |
    | | ?titulo=x | Guionistas que han trabajado en la película x |
    | GET | /actores/info | Formulario para introducir el nombre de un actor y extraer su información completa |
    | | ?id=x | Búsqueda en base al id |
    | | ?nombre=x | Búsqueda en base al nombre |

* **Géneros:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /generos/uploadTable?key=1234   | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /generos/upload   | Crear la tabla pero borra si existía para no crear conflicto 
    | GET        | /generos/selectAll  | Devuelve una lista de todos los géneros|
    | GET        | /generos/searchByGenero  |  Devuelve un listado para poder filtrar por los diferentes tipos de género. |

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
