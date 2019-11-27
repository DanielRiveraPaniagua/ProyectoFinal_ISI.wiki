El objetivo final del proyecto consiste en crear una API REST a la que se le puedan hacer una serie de preguntas sobre datos de actores y películas contenidos en una base de datos.

## Requisitos
* Los datos partirán de un fichero de texto plano.
* Es necesario programar un software de grafos que muestre la cercanía entre los actores en base a su distancia en películas que han trabajado
* El despliegue de la APP se realizará en Heroku.
* Se usará Spark Framework para realizar el despliegue y la programación de los microservicios
* Se requiere una base de datos relacional con la información que se pueda extraer de los ficheros.
* Se usará JDBC para acceder a la base de datos.

## Implementación
* Es necesario trabajar en JAVA (JDK 1.8)
* Todas las partes del software llevarán sus tests. Para ello usaremos Junit y Mockito 
* Para el control de dependencias utilizaremos Maven
* Haremos despliegue continuo con Travis utilizando éste repositorio de github que acabará por desplegarlo en Heroku

## Documentación
* Para la documentación haremos uso de páginas en la wiki del proyecto
* Para la organización de los trabajos haremos uso de los projectos github. Los pull request e issues están automatizados.