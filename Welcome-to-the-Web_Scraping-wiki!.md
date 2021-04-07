# Proyecto Web_Scraping y proceso de obtención del dataset hometogo.csv
## Proyecto realizado por:

Elisabeth Anna López Simpson 
Jesús Antonio Blay Tamarit 

## En este proyecto se incluyen los siguientes archivos: 

README.md (pequeña introducción al proyecto)
README_images (Imagenes utilizadas para el README.md) 
main.py (script para la obtención del dataset) 
hometogo.csv (dataset obtenido con la ejecución de main.py) 
proyecto.pdf (detalle del proyecto y proceso de obtención de nuestro dataset) 
LICENSE 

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
![Process Flow](https://user-images.githubusercontent.com/80647481/113910475-29ce1080-97d9-11eb-95df-555714261400.PNG)

## 5. 
