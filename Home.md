Welcome to the idealistaScraper wiki!

## Componentes

* Jose Javier Marti Camarasa (jomarca1@uoc.edu)
* Luis Villazón Esteban (lvillazon@uoc.edu)

## Descripción Ficheros.

### IdealistaScrapper.py

Contiene el código para realizar el scraping de la página de idealista. Permite realizar una búsqueda a alto nivel o en profundidad. A alto nivel únicamente extrae información del listado de inmuebles.
Cuando se indica una búsqueda en profundidad una vez realizada la búsqueda a alto nivel se introduce en la página de detalle de cada inmueble para extraer su información.

### images.py

Contiene el código para extraer las urls de las imágenes asociadas a un inmueble.

### map.py

Contiene el código para extraer la latitud y longitud a partir del mapa mostrado en la página de idealista. 

### vivienda.py

Contiene definida la clase vivienda. En dicha clase se almacenan los datos scrapeados del portal.
Entre sus atributos se encuentran:
* code
* link
* address
* barrio
* distrito
* ciudad
* lat
* lon
* price
* area
* has_elevator
* floor
* exterior
* rooms