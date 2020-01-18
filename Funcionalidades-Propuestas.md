## Funcionalidad del ISSUE [#88](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/88)
* Información completa de actores, guionistas y directores.
* Información completa de películas.
* Adición de Actores cercanos y populares al actor buscado
* Lista de películas con url a su página de información

## Funcionalidad del ISSUE [#72](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/72)
* Realizar un filtrado de los actores por su fecha de nacimiento.
* Filtrar a los actores por su fecha de muerte, y así poder ver los que siguen vivos y los que no.

## Funcionalidad del ISSUE [#70](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/70)
* Mostrar listado de géneros que se pueden tener en las películas 
* Filtrar por género de la película eligiendo el usuario un género en concreto; así como también saber a qué género pertenece cada película mostrando el identificador de la película y el género que le corresponde.

## Funcionalidad del ISSUE [#67](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/67)
* Filtrar películas por título. El filtrado será del tipo "empieza por", de manera que si filtramos por "Harry Potter", devolverá las 8 películas que empiezan por "Harry Potter"
* Filtrar películas por año. Tanto por año exacto como por rango de años.

## Funcional del ISSUE [#39](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/39)

* Recomendar películas según la edad del usuario, distinguiendo el campo is_adult de las bases de datos de IMDB. Funcionalidad parecida a Netflix infantil o Youtube Kids

## Funcionalidad del ISSUE [#17](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/17)

* Hacer que en las peticiones se pueda proporcionar un idioma y devolver el título de la película en el idioma especificado

## Funcionalidades definidas [(4/12/2019)](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/wiki/4-12-2019)

* Según el estado de ánimo del cliente, recomendar un número de películas pertenecientes a un genero.

* Según rango de duración introducido por el cliente, mostrar películas en ese rango de duración. Además el usuario puede obtener todas las peliculas con un tiempo dado.

## Funcionalidad del ISSUE [#97](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/issues/97)
* filtrar las peliculas por la puntuación.La funcionalidad estaría en el end-point /peliculas/selectAll, y utilizariamos queries para filtrar por igual a esa puntuacion ?rating=x, filtrado por rango ?rating=5-8 , o con > y <.
* posibilidad de mostrar la pelicula mejor valorada de un año dado de la siguiente forma:
peliculas/filmoftheyear?year=año&score=best/worst
Por defecto si solo metes el año te muestra la mejor pelicula de ese año.

## Funcionalidades que se propusieron [(27/11/2019)](https://github.com/DanielRiveraPaniagua/ProyectoFinal_ISI/wiki/27-11-2019)

* Recomendaciones de películas en base a otras que le gustan a un usuario
* Trazar información de las consultas más recientes para mostrar los temas más buscados recientemente
* Relaciones de los actores (los que trabajan juntos más a menudo, los que trabajan en el mismo género, como de cercanos son en base a las películas en las que han trabajado), software de histogramas.
* Datos cruzados entre películas, actores, directores, guionistas ... (Qué actores han trabajado en cierta película)
* Extraer críticas de usuarios de las películas (mostrar buenas y malas para que los usuarios valoren si les interesa)
* Ranking de películas en base a la puntuación (por categoría, de un actor, de un director...)