### Resumen

El proyecto desarrollado consiste en un análisis y estudio de datos de educación superior chilena, la cual abarca tanto Universidades como Institutos Profesionales y Centros de Formación Técnica a lo largo del país.

El objetivo del proyecto consiste en primero, estudiar sesgos de género y colegios de procedencia respecto a las carreras. 
En segundo lugar se busca encontrar correlaciones entre distintas variables de las instituciones (así como el tipo de establecimiento, el área del mismo, costo del arancel, etc.) y el sueldo promedio que consiguen los estudiantes egresados de estas carreras.
Otro objetivo planteado es verificar si existen grandes desigualdades o diferencias entre los grupos de carreras en Chile, y para esto se pretende realizar un análisis de clustering en las carreras.

### Datos

Para esta entrega se optó por modificar las bases de datos planeadas para el hito 1, debido a que estas estaban incompletas y presentaban datos en los cuales ciertos intervalos de sueldos presentaban traslapes entre grupos y estaban confusas. Es por esto que para la presente entrega se utilizaron las bases de datos de "Carreras e instituciones 2017" y "Empleabilidad e ingresos 2017", ambas extraídas del sitio mifuturo.cl y adjuntas en https://github.com/diegobano/MineriaDeDatos/tree/master/superior/Bases%20de%20datos

La base de datos carrera e instituciones 2017 tiene aproximadamente 10000 filas y 36 columnas que presentan información de las distintas carreras dictadas en Chile, especificando la región en la cual se dictan las distintas carreras y las sedes de las Universidades, separadas entre si. Además, la base de datos presenta información relevante de las distintas instituciones, así como el área de la carrera que se imparte, el arancel anual de la carrera, la duración formal en semestres, la matrícula total femenina y masculina, junto a el porcentaje de alumnos provenientes de los distintos establecimientos. En las siguientes figuras se presentan ejemplos de los distintos items presentes en la base de datos de carreras e instituciones:





