## Secciones
* [Introducción y motivación](#introducci%C3%B3n-y-motivaci%C3%B3n)
* [Descripción y exploración inicial de los datos](#descripci%C3%B3n-y-exploraci%C3%B3n-inicial-de-los-datos)
* [Temática a abordar](#tem%C3%A1tica-a-abordar)

## Introducción y motivación

Cada año, decenas de miles de personas postulan y entran a estudiar a las cerca de 200 distintas universidades, centros de formación técnica e institutos a lo largo de nuestro país, generando una gran cantidad de datos en el proceso. 

Motivados por la inmenso número de estudiantes que entran cada año a estos centros de educación superior y por la importancia que adquiere la educación superior en una sociedad en la que cada día se necesitan más profesionales, es que se hace necesario un análisis exhaustivo de los datos de quienes ingresan y egresan de estos establecimientos, para servir como guía y orientar a quienes estén interesados en el tema, además de extraer información que permita deducir sesgos y correlaciones en estos datos.

Nuestro objetivo principal en el desarrollo de este proyecto es poder encontrar relaciones claras a partir de los datos obtenidos, analizando la información de los estudiantes al momento de postular a una carrera y los resultados al egresar (medidos en el ingreso) y ojalá poder crear un predictor que reciba los datos de una persona y la universidad/carrera a la que quiere entrar y calcule su ingreso promedio una vez que salga a trabajar.

## Descripción y exploración inicial de los datos

El conjunto de datos que se utilizará de aquí en adelante fue obtenido de *Insertar lugar del que se sacó* y corresponde a información acerca de académicos, estudiantes tanto matriculados como titulados, ofertas académicas entre otros datos acerca de la educación superior en el país.

En particular, el *Data Set* completo consiste en los siguientes conjuntos:

### 1. Matriculados
Corresponde a la información de los estudiantes matriculados desde el año 2008 al 2011 en las distintas instituciones del país. Por ejemplo, para el año 2011 se tienen 12493 observaciones (filas) y 58 columnas, indicando distintos atributos. Entre los atributos más importantes destacan:

| Variable | Descripción|
|:--------:|:-------------------------:|
| Total matriculados | Corresponde al número total de matriculados en la institución y carrera determinada, además se dividen por género|
| Clasificación institución | Corresponde al tipo de institución: instituto profesional, centro de formación técnica y Universidad |
| Nombre institución | Nombre de la institución de educación superior. Ej: Universidad de Chile |
| Ciudad | Ciudad donde se dicta la respectiva carrera e institución |
| Región | Región donde se dicta la respectiva carrera e institución |
| Nombre carrera | Nombre de la respectiva carrera |
| Área | Área de la carrera. Ej: Artes, humanidades, ciencias físicas |
| Duración estudio carrera | Duración en semestres de la carrera |
| Colegio de procedencia | Recuento de personas que viene de colegio particular subvencionado, particular pagado y municipal |

### 2. Carrera e instituciones

Contiene información de las carreras e instituciones de educación superior para el año 2011, conteniendo los siguientes campos:

| Variable | Descripción|
|:--------:|:-------------------------:|
| Acreditación de la institución | Cantidad de años de acreditación de la institución |
| Tipo de Institución | Centro de formación técnica, institutos profesionales o universidades |
| Nombre institución | Nombre de la institución |
| Área | Área de la carrera. Ej: Salud, economía, tecnología, educación, etc |
| Carrera genérica | Nombre genérico de la carrera |
| Nombre específico carrera | Nombre de la carrera de acuerdo a la institución |
| % de alumnos provenientes de colegio subvencionado | Porcentaje de alumnos de la institución que provienen de colegios subvencionados (tanto municipales como particulares) |
| Deserción al primer año | Porcentajes de alumnos que desertan la carrera al primer año de estudios |
| Duración real de la carrera | Duración de la carrera en semestres |
| Ingreso promedio al 4° año de titulación | Sueldo promedio de los egresados al 4° año de titularse |
| Arancel anual 2011 | Arancel de la carrera el año 2011 |

### 3. Académicos

Esta corresponde a toda la información disponible acerca de los distintos académicos distribuidos en todas las instituciones de educación superior del país, con información desde el año 2008 al año 2011.

En total, existen 695 entidades o observaciones distintas, cada una correspondiendo a una institución de educación superior y el año en que fue observado y las variables observadas corresponden a:


| Variable | Descripción|
|:--------:|:-------------------------:|
| Nro de académicos por institución | Corresponde al total de académicos inscritos en cada institución educacional, como un total y separados entre hombres y mujeres |
| Promedio de Edad de los Académicos | Promedio de edad de los académicos, se entrega el promedio entre todos y separado entre hombres y mujeres. |
| Rangos de Edad de Académicos | Corresponde a la cantidad de académicos en los rangos de menos de 35, entre 35 y 44, entre 45 y 54, entre 55 y 64, 65 y más o sin informar, separado entre hombres y mujeres |
| Número de instituciones en que trabajan los académicos | Indica la cantidad de académicos que trabajan en 1, 2 o 3 o más instituciones a la vez en el periodo observado |
| Número de académicos por nivel de formación | Muestra la cantidad de académicos en la institución cuyo nivel de formación corresponde a las categorías doctor, magíster, especialista médico/odontólogo, título profesional, técnico de nivel superior, técnico de nivel medio, sin título ni grado o sin información. |
| Número de académicos por región en la que se desempeña | Es la cantidad de académicos por cada una de las 13 regiones y aquellos sin información disponible |
| Número de académicos por nacionalidad | Esta variable simplemente indica la cantidad de chilenos, la cantidad de extranjeros y la cantidad sin información disponible |
| Promedio de horas académicas contratadas a la semana por académico | Señala el promedio de horas general total, de mujeres y de hombres |
| Número de académicos por rango de horas contratadas | Indica la cantidad de académicos por institución ordenados en rangos de menos de 11 horas, entre 11 y 22 horas, entre 23 y 38 horas, 39 horas o más y no informado. |



### 4. Oferta académica

Contiene información de las carreras e instituciones de educación superior para los años 2010 y 2011, conteniendo los siguientes campos:

| Variable | Descripción|
|:--------:|:-------------------------:|
| Tipo de institución | Universidad estatal, Universidad particular con aporte, Universidad privada, Instituto profesional, Centro de formación técnica o de Fuerzas armadas. |
| Institución | Nombre de la institución |
| Sede | Campus donde se ofrece la carrera |
| Región | Región donde se ubica el campus |
| Carrera | Nombre de la carrera |
| Horario | Formato en que se imparten las clases, puede ser diurno, vespertino, a distancia, semipresencial y otros. |
| Notas EM | Porcentaje de ponderación de las notas de enseñanza media para calcular puntaje de ingreso |
| Prueba lenguaje | Porcentaje de ponderación de la prueba PSU de lenguaje para calcular puntaje de ingreso |
| Prueba matemáticas| Porcentaje de ponderación de la prueba PSU de matemáticas para calcular puntaje de ingreso |
| Prueba ciencias| Porcentaje de ponderación de la prueba PSU de ciencias para calcular puntaje de ingreso |
| Otros | Otras pruebas o requisitos de la carrera |
| Vacantes primer semestre | Número de cupos disponible para ingreso a la carrera |
| Vacantes segundo semestre | Número de cupos disponibles para ingreso a la carrera en el segundo semestre |
| Valor matrícula | Valor en pesos de la matrícula |
| Valor arancel | Valor total de la carrera al año |
| Duración semestres | Duración de la carrera en semestres |
| Área | Área de la carrera |
| Acreditación carrera | Estado de acreditación de la carrera a una determinada fecha (acreditada o no acreditada). |

### Análisis preliminar

Debido a la incertidumbre que aun tiene el grupo con respecto a cuáles datos serán o no útiles para el proyecto a realizar, se realizaron mientras algunos gráficos con los datos de matrícula, como se puede observar en las imágenes a continuación:

![Proveniencia de estudiantes a Universidades](https://github.com/diegobano/MineriaDeDatos/blob/master/superior/Bases%20de%20datos/uni.png?raw=true)

![Proveniencia de estudiantes a CFT](https://github.com/diegobano/MineriaDeDatos/blob/master/superior/Bases%20de%20datos/CFT.png?raw=true)

![Proveniencia de estudiantes a IP](https://github.com/diegobano/MineriaDeDatos/blob/master/superior/Bases%20de%20datos/ip.png?raw=true)

Los gráficos anteriores fueron realizando la siguiente cadena de comandos, y teniendo la base de datos de matriculados el año 2011 cargada en el data frame Matriculados2011Proceso2011:

> muni <- aggregate(Municipal ~ `CLASIFICACION INSTITUCION NIVEL 0`, Matricula2010Proceso2010, FUN = sum)

> part <- aggregate(`Particular Pagado` ~ `CLASIFICACION INSTITUCION NIVEL 0`, Matricula2010Proceso2010, FUN = sum)

> sub <- aggregate(`Particular Subvencionado` ~ `CLASIFICACION INSTITUCION NIVEL 0`, Matricula2010Proceso2010, FUN = sum)

> everyone <- data.frame(Clasificacion=muni$`CLASIFICACION INSTITUCION NIVEL 0`, Municipal=muni$Municipal, Particular=part$`Particular Pagado`,  Subvencionado=sub$`Particular Subvencionado`)

>#Graficos de torta, varia solo el tipo de clasificacion entre "CFT", "Universidad" e "IP"

> slices <- t(everyone[everyone$Clasificacion == "CFT",-1])

> lbls <- colnames(everyone[,-1])

> pie(slices, labels = lbls, main="Proveniencia de estudiantes a CFT")


## Temática a abordar

La problemática a tratar en este proyecto se basa en el análisis y minería de datos de instituciones de educación superior. Debido a la gran cantidad de datos disponibles en torno al tema se hace necesario un análisis exhaustivo, que nos permita inferir información de los datos que no es notoria a simple vista. 

Se pretenden abordar dos temáticas en torno a estos datos; la primera de ellas es buscar una correlación entre el tipo de colegio desde donde ingresan los alumnos (ya sea municipal, particular subvencionado o particular pagado) o bien el género de los alumnos; y el sueldo promedio que se espera que reciban los alumnos, en base a las carreras que estudian. Esto permitiría encontrar sesgos que marquen diferencia entre el tipo de educación recibida por los alumnos y la expectativa salarial de los mismos. Esta problemática se abordará mediante los datasets de matriculados y de carreras e instituciones, ya que el primer datasets nos entrega datos de la cantidad de matriculados en las carreras y hace distinciones por género y edad de los matriculados, presentando además el porcentaje de los mismos que viene de distintos establecimientos educacionales, mientras que el segundo nos entrega información de las carreras en sí y de sus expectativas salariales..

Un segundo tema a tratar es el verificar si se puede entrenar un clasificador, que nos entregue la expectativa salarial de los alumnos (clase) en base a un vector de características de entrada, que contenga información del tipo de institución, el área de la carrera de estudio, el arancel de la carrera, la duración de la carrera y la deserción de la carrera. De poder construirse ese clasificador el ideal es estudiar la sensibilidad de la salida ante distintas entradas, esto es, ver el desempeño del clasificador cuando ya no se utilizan todas las características mencionadas anteriormente, sino solo algunas, para determinar correlaciones entre el vector de entradas y la salida. Esto se puede lograr mediante el dataset carrera e instituciones y un clasificador tal como knn y en caso de obtener buenos resultados utilizar un clasificador más sofisticado, como redes neuronales.