### Resumen

El proyecto desarrollado consiste en un análisis y estudio de datos de educación superior chilena, la cual abarca tanto Universidades como Institutos Profesionales y Centros de Formación Técnica a lo largo del país.

El objetivo del proyecto consiste en primero, estudiar sesgos de género y colegios de procedencia respecto a las carreras. 

En segundo lugar se busca encontrar correlaciones entre distintas variables de las instituciones (así como el tipo de establecimiento, el área del mismo, costo del arancel, etc.) y el sueldo promedio que consiguen los estudiantes egresados de estas carreras; es de gran utilidad conocer estas correlaciones, debido a que nos dan un indicio de que elementos de una institución de educación superior pueden implicar mayores o menores sueldos, sin embargo, se debe ser cuidadoso con este punto, ya que correlación no implica causalidad, por lo que este estudio solo serviría para plantear la hipótesis de que factores influyen en el sueldo.

Otro objetivo planteado es verificar si existen grandes desigualdades o diferencias entre los grupos de carreras en Chile, y para esto se pretende realizar un análisis de clustering en las carreras.

### Bases de Datos

Para esta entrega se optó por modificar las bases de datos planeadas para el hito 1, debido a que estas estaban incompletas y presentaban datos en los cuales ciertos intervalos de sueldos presentaban traslapes entre grupos y estaban confusas. Es por esto que para la presente entrega se utilizaron las bases de datos de "Carreras e instituciones 2017" y "Empleabilidad e ingresos 2017", ambas extraídas del sitio mifuturo.cl y adjuntas en https://github.com/diegobano/MineriaDeDatos/tree/master/superior/Bases%20de%20datos

La base de datos carrera e instituciones 2017 tiene aproximadamente 10000 filas y 36 columnas que presentan información de las distintas carreras dictadas en Chile, especificando la región en la cual se dictan las distintas carreras y las sedes de las Universidades, separadas entre si. Además, la base de datos presenta información relevante de las distintas instituciones, así como el área de la carrera que se imparte, el arancel anual de la carrera, la duración formal en semestres, la matrícula total femenina y masculina, junto a el porcentaje de alumnos provenientes de los distintos establecimientos. En las siguientes figuras se presentan ejemplos de los distintos items presentes en la base de datos de carreras e instituciones:

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/carreras1.png)

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/carreras2.png)

Por otro lado, la base de datos de empleabilidad e ingresos 2017 presenta información de las carreras dictadas en Chile por las distintas instituciones, sin embargo no hace distinción entre las regiones en las cuales se dicta la carrera o la sede en la cual es dictada, es decir, agrupa las carreras por nombre de la institución y nombre de la carrera. Además, presenta información como la cantidad de años de acreditación de las carreras, la duración real de las carreras (en semestres), la empleabilidad al primer año, el arancel anual al año 2016 y más importante para nuestros objetivos, el ingreso promedio al cuarto año de titulación. Es por esto que estos datos nos serán útiles para tener información del ingreso promedio de las carreras y así poder ver que factores están fuertemente correlacionados con este ingreso.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/empleabilidadingresos1.png)

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/empleabilidadingresos2.png)

### Limpieza y preprocesamiento
Debido a que existen datos faltantes dentro de las bases de datos, columnas que no aportan información para nuestros propósitos, columnas redundantes y debido a que hay que unir ambas bases de datos a través de un merge, es necesario realizar una limpieza y un preprocesamiento a los datos.

