## Datos Limpios

**Obtenidos de los datos del cliente**

### Peliculas 

{id_pelicula},{Nombre},{fecha de salida}

### Actores 

{Apellido},{Nombre},{idpelicula}

Donde id_pelicula es la pelicula con la que esta asociada esa entrada para este actor. Por tanto, en este fichero puede aparecer varias veces el mismo actor con distinto id_pelicula.

***

## Datos sin Limpiar

**Obtenidos de https://datasets.imdbws.com/:** Los datos vienen en un fichero tipo .tsv 

### name.basics 

{nconst (id persona)}	{primaryName(nombre)}	{birthYear(año de nacimiento)}	{deathYear(año de muerte, si no \N)}	{primaryProfession} 	{knownForTitles(id de peliculas famosas de esta persona)}

### title.akas 

{titleId(id de pelicula)}	{title language}

### title.basics

{tconst(pelicula id)}	{titleType(distingue peliculas, series, episodios, etc)}	{primaryTitle}	 {originalTitle(en lenguaje original)}	{isAdult(boolean)}  {startYear}	{endYear(en caso de series, \N si es una pelicula)}	 {runtimeMinutes(duración)}	{genres(hasta 3 géneros asociados)}

### title.crew

{tconst(pelicula_id)}	{directors}	{writers}

### title.episode

{tconst(id_episodio)} {parentTconst(id_serie)} {seasonNumber} {episodeNumber(en total)}

### title.principals

{tconst(id_pelicula)} {nconst(id_persona)} {category(categoria del trabajo)} {job characters(nombre del personaje)}

### title.ratings

{tconst(id_pelicula)} {averageRating(puntuacionMedia)} {numVotes(votos totales)}