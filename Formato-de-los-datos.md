## Datos Limpios
### peliculas.txt
	id_film '\t' titulo '\t' año '\t' isAdult '\t' rating '\t' numVotos '\t' duracion
	
	### actores.txt
	id_actor '\t' nombre_actor '\t' año_nacimiento '\t' año_muerte
	
	### directores.txt
	id_director '\t' nombre_director '\t' año_nacimiento '\t' año_muerte
	
	### generos.txt
	nombre_genero
	
	### guionistas.txt
	id_guionista '\t' nombre_guionista '\t' año_nacimiento '\t' año_muerte
	
	### relacion_directores_peliculas.txt
	id_film '\t' id_director
	
	### relacion_guionistas_peliculas.txt
	id_film '\t' id_guionista
	
	### relacion_pelicula_actor.txt
	id_pelicual '\t' id_actor
	
	### relacion_peliculas_generos.txt
	id_pelicula '\t' nombre_genero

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