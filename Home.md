Esta práctica ha sido realizada por Marta Rodríguez y Pedro Félez.

En este proyecto se extrae información de las estaciones meteorológicas de AEMET desde el año 2015 hasta la actualidad. Para la obtención de esta información, se hace uso de la API que dispone AEMET.

El primer paso para obtener la información deseada, es la obtención de una API key que nos permita obtener la información deseada a través de la API de AEMET. 

El primer paso es obtener el listado de las distintas estaciones de AEMET. Para ello, se realiza web scrapping en la página web de AEMET con el objetivo de obtener la ciudad y el código de estación de cada una de las estaciones meteorológicas. Disponer del código de estación, nos permitirá obtener información meteorológica a través de la API de Aemet.

Cuando ya se dispone del listado de las estaciones, lo que se realiza a continuación es un bucle recorriendo cada una de ellas. Como la información que nos interesa corresponde a distintos años, iremos recorriendo los años desde 2015 hasta 2020. De este modo, obtendremos la información para todos los años que nos interesa.

Una vez sabemos la estación y el año en el que deseamos obtener la información, construimos la dirección que nos devolverá la información deseada. Si el código de la estación no esta vacío, realizamos una query que nos devolverá la información deseada. Al hacerlo, es posible que el servidor nos devuelva un error, si así es lo mostraremos por pantalla y se volverá a realizar la consulta. 

Si la consulta devuelve un error 404, indicando que la página no existe, pasaremos a realizar la consulta al siguiente año. Por otro lado, la API tiene limitado el número de consultas por minuto. Por lo tanto, si devuelve un error 429, le incluimos un tiempo de espera para evitar saturar el servidor. Por el contrario, si la consulta es correcta, recorremos la información de los distintos meses que hemos obtenido y almacenamos la información.

Al recopilar la información, no almacenamos todos los parámetros que devuelve la consulta. Únicamente guardamos los parámetros que nos resultan interesantes, que son los siguientes:

•	temperaturaMediaMensual: La temperatura media que hizo en la ciudad en el mes correspondiente.

•	temperaturaMediaMensual_maximas: La temperatura media de las máximas del mes.

•	temperaturaMediaMensual_minimas: Temperatura media de las mínimas del mes.

•	numDiasLLuvia: Número de días que ha llovido en el mes correspondiente.

•	PrecipitaciónTotalMensual: Precipitación total en el mes correspondiente, medida en mm.

Los valores que no vienen informados, se completan en el dataset con un guion, que indica su valor nulo. Por último, una vez se ha recopilada la información deseada, se escribe en un fichero con el nombre dataset-climatologia.csv.
