# Proyecto Web_Scraping y proceso de obtención del dataset hometogo.csv
## Proyecto realizado por:

* Elisabeth Anna López Simpson 
* Jesús Antonio Blay Tamarit 

## En este proyecto se incluyen los siguientes archivos: 

* README.md (pequeña introducción al proyecto)
* README_images (Imagenes utilizadas para el README.md) 
* main.py (script para la obtención del dataset) 
* hometogo.csv (dataset obtenido con la ejecución de main.py) 
* proyecto.pdf (detalle del proyecto y proceso de obtención de nuestro dataset) 
* LICENSE 

## 1. Contexto. 

Este proyecto de scraping tiene como finalidad conseguir un dataset con el objetivo de poder filtrar y resumir las distintas alternativas para encontrar el mejor destino de alquiler vacacional en un lugar y fechas pre-establecidas por el usuario, con la información obtenida del portal hometogo.com. El motivo de elegir dicha web es que se trata de un agregador de alquileres vacacionales, que aglutina la información de la mayoría de fuentes y portales de este tipo, como Booking, Airbnb o Tripadvisor, entre muchas otras. 

Sin embargo, dada la finalidad del proyecto, nuestro principal objetivo era que este proyecto fuese reutilizable (asumiendo que toda modificación de la web hometogo.com requerirá en principio una revisión y actualización del script main.py), para que nosotros mismos y todos aquellos interesados, puedan adaptarlo a otras fechas y características, con el fin de poder obtener el dataset que se adapte a la búsqueda y a las circunstancias personales de cada usuario. 

## 2. Definir un título para el dataset.
Hemos optado por conservar como nombre del dataset el mismo de la web desde la que hemos obtenido la información, ya que resume muy bien el objetivo que perseguíamos con este proyecto (encontrar una casa a la que ir de vacaciones), pero especialmente por tratarse de un dataset dinámico que no necesitaremos conservar en el tiempo, sino que será útil para un momento y circunstancias concretas; y que por tanto se deberá ejecutar el script cada vez que se pretenda obtener un dataset actualizado y adaptado a las preferencias de cada momento y usuario (destino, época, precio máximo, etc).  

## 3. Descripción del dataset
En nuestro caso concreto, dadas nuestras preferencias personales, hemos obtenido el dataset para toda Suiza, filtrando las alternativas disponibles entre el 31/05 y el 6/06 (antes de que comience la temporada alta) y con un precio inferior a 175 euros la noche. 

Para ello hemos escrapeado la url: 
https://www.hometogo.com/search/5460aea910151?adults=2&arrival=2021-05-31&duration=6&maxPricePerNight=175EUR

## 4. Representación gráfica
![Process Flowchart](https://user-images.githubusercontent.com/80647481/113911333-2ab37200-97da-11eb-97b8-82121975e364.png)

## 5. Contenido

Tras realizar el escraping a la url especificada y valorar la información que nos interesa de cada inmueble, nos quedamos con los campos que se detallan a continuación, por ser la información que encontramos relevante para después comparar y filtrar entre todos los inmuebles disponibles que integran el dataset obtenido.  

Hay que tener en cuenta, qué dada nuestra finalidad, así como el tipo de portal y su contenido, el dataset obtenido contiene todos aquellos inmuebles que se encuentran disponibles en el momento de la búsqueda (ejecución del script main.py), pero que podrían no estar ya disponibles en un muy breve espacio de tiempo si los inmuebles son alquilados por terceros.  

Los campos o atributos de interés de nuestro dataset son los siguientes: 

name: nombre o descripción con la que el propietario publica el inmueble. 
price: precio para el periodo de selección (en nuestro caso del 31/05 al 6/06). 
location: localización del inmueble. 
rating: puntuación media obtenida por el inmueble a partir de sus valoraciones 
important_info: se incluye la característica más destacada; el literal ‘Free cancellation’ en los casos en los que esta opción está disponible para el inmueble o la valoración media sobre 5 en su defecto. 
specifications: descripción y características generales del inmueble. 
link: enlace al inmueble dentro de la web de hometogo, conservando los criterios de búsqueda. 

## 6. Agradecimientos

## 7. Inspiracion

## 8. Licencia

Hemos añadido en el repositorio el fichero LICENSE para especificar la licencia que aplica a todo el repositorio. Optamos por una licencia “Released Under CC BY-SA 4.0” para apoyar el uso de datos abiertos y también para animar a la eventual actualización del script main.py en caso de que fuese necesario debido a la actualización o modificación de la página hometogo.com. 

La licencia escogida aplica igualmente al dataset incluido en este repositorio, hometogo.csv, de manera que cualquier usuario es libre de compartir - copiar y redistribuir el material en cualquier medio o formato- y de Adaptar - remezclar, transformar y construir a partir del material para cualquier propósito, incluso comercialmente-, bajo los siguientes términos: 

Attribution - Se debe dar crédito de manera adecuada, brindar un enlace a la licencia, e indicar si se han realizado cambios. Puede hacerse en cualquier forma razonable, pero no de forma tal que sugiera que el usuario o su uso tienen el apoyo de la licenciante. 

ShareAlike - Si se remezcla, transforma o crea a partir del material, debe distribuirse su contribución bajo la misma licencia original. 

## 9. Código.  

Cómo se ha indicado, el dataset hometogo.csv se ha obtenido a partir de la ejecución del script de Python main.py, incluido en este repositorio. Asmismo, publicamos el dataset en formato CSV en Zenodo (obtención del DOI) con una breve descripción. [Zenodo](https://zenodo.org/record/4670287#.YG3yGegzaUl)

