## Secciones
* [Introducción y motivación](#introducci%C3%B3n-y-motivaci%C3%B3n)
* [Descripción y exploración inicial de los datos](#descripci%C3%B3n-y-exploraci%C3%B3n-inicial-de-los-datos)
* [Temática a abordar](#tem%C3%A1tica-a-abordar)

## Introducción y motivación

Cada año, decenas de miles de personas postulan y entran a estudiar a distintas universidades, centros de formación técnica e institutos a lo largo de nuestro país, motivados por la gran cantidad de estudiantes que entran cada año a estos centros de educación superior y por la importancia que adquiere la educación superior en una sociedad en la que cada día se necesitan más profesionales, es que se hace necesario un análisis exhaustivo de los datos de quienes ingresan y quienes egresan de estos establecimientos, para servir como guía y orientar a quienes estén interesados en el tema, además de extraer información que permita deducir sesgos y correlaciones en estos datos.

## Descripción y exploración inicial de los datos

El conjunto de datos que se utilizará de aquí en adelante fue obtenido de *Insertar lugar del que se sacó* y corresponde a información acerca de académicos, estudiantes tanto matriculados como titulados, ofertas académicas entre otros datos acerca de la educación superior en el país.

En particular, el *Data Set* completo consiste en los siguientes conjuntos:

### 1. Académicos

Esta corresponde a toda la información disponible acerca de los distintos académicos distribuidos en todas las instituciones de educación superior del país, con información desde el año 2008 al año 2011.

En total, existen 695 entidades o observaciones distintas, cada una correspondiendo a una institución de educación superior y el año en que fue observado y las variables observadas corresponden a:


| Variable | Descripción|
|:------------:|:---------------------:|
| Número de académicos por institución | Corresponde al total de académicos inscritos en cada institución educacional, como un total y separados entre hombres y mujeres |
| Promedio de Edad de los Académicos | Promedio de edad de los académicos, se entrega el promedio entre todos y separado entre hombres y mujeres. |
| Rangos de Edad de Académicos | Corresponde a la cantidad de académicos en los rangos de menos de 35, entre 35 y 44, entre 45 y 54, entre 55 y 64, 65 y más o sin informar, separado entre hombres y mujeres |
| Número de instituciones en que trabajan los académicos | Indica la cantidad de académicos que trabajan en 1, 2 o 3 o más instituciones a la vez en el periodo observado |
| Número de académicos por nivel de formación | Muestra la cantidad de académicos en la institución cuyo nivel de formación corresponde a las categorías doctor, magíster, especialista médico/odontólogo, título profesional, técnico de nivel superior, técnico de nivel medio, sin título ni grado o sin información. |
| Número de académicos por región en la que se desempeña | Es la cantidad de académicos por cada una de las 13 regiones y aquellos sin información disponible |
| Número de académicos por nacionalidad | Esta variable simplemente indica la cantidad de chilenos, la cantidad de extranjeros y la cantidad sin información disponible |
| Promedio de horas académicas contratadas a la semana por académico | Señala el promedio de horas general total, de mujeres y de hombres |
| Número de académicos por rango de horas contratadas | Indica la cantidad de académicos por institución ordenados en rangos de menos de 11 horas, entre 11 y 22 horas, entre 23 y 38 horas, 39 horas o más y no informado. |

### 2. Matriculados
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

### 3. Oferta académica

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

### 4. Carrera e instituciones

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


## Temática a abordar

La temática a abordar en esta instancia corresponde al análisis de datos en educación superior para obtener ...