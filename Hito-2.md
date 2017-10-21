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

### Limpieza y preprocesamiento de los datos

Debido a que información faltantes dentro de las bases de datos, columnas que no aportan información para nuestros propósitos, columnas redundantes y debido a que hay que unir ambas bases de datos a través de un merge, se hizo necesario el realizar una limpieza y un preprocesamiento a los datos.

En primer lugar, se eliminaron todas las columnas que fueran redundantes a través de los dos sets de datos, dejando así las siguientes columnas en el set de datos final:

||||
|:--------:|:--------:|:--------:|
| Tipo de institución | Área | Acreditación de la institución (datos al 5 de diciembre de 2016) | 
| Porcentaje de alumnos de establecimientos subvencionados | Retención 1er ano | Duración real (semestres) |
| Empleabilidad al 1er año | Ingreso promedio al 4° año de titulación | Nombre carrera genérica | 
| Ingreso promedio al 4° año | Arancel anual 2017 | Costo de titulación |
| Duración formal  | Nivel carrera | Matricula 1er año femenina 2016 |
| Matricula 1er año masculina 2016 | Matricula 1er año 2016 | Municipal |
| Particular subvencionado | Particular pagado | Titulación femenina 2015 |
| Titulación masculina 2015 | Titulación total 2015 | Promedio PSU 2016 de matricula 1er año 2016 |
| Promedio NEM 2016 de matrícula 2016 | | |

Aquellas columnas que no se repetían entre los dos conjuntos de datos pero que fueron eliminadas de todas maneras se consideró que no entregaban información útil para el análisis que se quería realizar (como el código de la carrera) o que entregaban información redundante o innecesaria (como los matriculados totales en vez de solo los de primer año).

Una vez que se eliminaron las columnas que no iban a ser utilizadas se procedió a hacer una limpieza de los datos. Para esto, primero se transformaron todos los valores del tipo "s/i" o "N/A" a el valor numérico 0, ya que en las columnas que poseían este tipo de valores, como Matriculados, Municipal, Particular pagado y Particular Subvencionado, hacía sentido tener valores 0 para las observaciones sin información.

Con los valores inválidos ya transformados, se borraron todas las observaciones de carreras cuya cantidad de matriculados total fuera de 0 personas, debido a que estas representaban carreras "fantasma" o que no tenían ningún alumno en ellas y se consideró que su información podía inducir errores al clasificar u obtener información más compleja en el futuro. Posterior a esto, también se eliminaron las observaciones que no tuvieran información acerca del ingreso al cuarto año de titulación, ya que esta era la variable objetivo que se quería analizar y los elementos que no tuvieran este dato no se podían clasificar ni analizar correctamente.

Por último, se transformaron las columnas de valores no numéricos a clases numéricas con valores entre 0 y la cantidad de posibilidades menos 1 a excepción de la columna acreditación, la cual simplemente se dejó con sus años de acreditación como la clase. Junto con lo anterior, se dividió la columna de ingresos al cuarto año en 8 rangos equidistantes entre $350000 y $2600000 para así poder clasificar en clases un poco más grandes y evitar tener pocos datos para cada uno de los valores que habían anteriormente.

Lo anterior, entonces, daba por terminada la limpieza y preprocesamiento de datos, sin embargo, aun hacía falta unir ambos conjuntos de información. Con esto en mente, se observó que la tabla de datos de empleabilidad era mucho más reducida que la de carreras -1600 vs 10000 observaciones aproximadamente-, ya que los datos de empleabilidad consideraban una sola observación por cada par nombre carrera/institución, mientras que en la tabla de carreras, estas podían estar además divididos entre distintas sedes y jornadas de estudio. 

Para solucionar este problema, se agruparon los datos del conjunto de datos de carreras según nombre de la carrera y nombre de la institución y se calculó el valor de cada una de las columnas restantes con las operaciones descritas a continuación:

| Variable | Función aplicada |
|:--------:|:--------:|
|'arancel_anual_2017' | np.mean |
|'costo_de_titulacion' | np.mean |
|'duracion_formal' | np.mean |
|'matricula_1er_ano__femenina_2016' | np.sum |
|'matricula_1er_ano_masculina_2016' | np.sum |
|'matricula_1er_ano_2016' | np.sum |
|'titulacion_femenina_2015' | np.sum |
|'titulacion_masculina_2015' | np.sum |
|'titulacion_total_2015' | np.sum |
|'municipal' | np.mean |
|'particular_subvencionado' | np.mean |
|'particular_pagado' | np.mean |
|'promedio_psu_2016_de_matricula_1er_ano_2016' | np.mean |
|'promedio_nem_2016_de_matricula_2016' | np.mean |
|'nivel_carrera' | np.mean |

Luego de hacer la unión de ambos conjuntos de datos como un inner join entre nombre de carrera y nombre de institución (columnas en común entre las dos tablas), dejando al rededor de 800 observaciones finales, se pudo seguir con la exploración de los datos de una manera más profunda a lo realizado anteriormente y a los primeros intentos de clasificación y agrupamiento de los mismos.

El código utilizado para realizar todo esto se puede ver en [el siguiente link](https://github.com/diegobano/MineriaDeDatos/blob/master/MD.ipynb)

### Exploración de datos

La exploración de los datos se hizo utilizando el software Tableau para observar diversas relaciones interesantes que podrían existir entre las variables estudiadas. En primer lugar se realizó un histograma de la cantidad de matriculados de cada género por cada área y otro de los años de acreditación promedio, separada entre los tres tipos de instituciones, para poder identificar sesgos que podrían haber existido previo a la limpieza y pre procesamiento o producto de esta.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Matricula%20v%20Area.png)

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Acreditacion%20v%20Tipo%20Institucion.png)

Tal como se puede observar, es claro que se generaron diferencias entre las distintas áreas, ya sea debido a que existía un sesgo inicial en los datos, o porque se eliminaron muchos representantes de alguna de estas. Esto se observa en la increíble diferencia entre la cantidad de matriculados en carreras del área de tecnología y el área de humanidades y en el hecho de que esta última solo posee observaciones de universidades, siendo inexistente en IPs y CFT. Del gráfico de la cantidad de matrículados por área, se observa que en general en las distintas áreas la cantidad de matriculados femeninos supera o iguala a la cantidad de matriculados masculina; esto se hace muy evidente en el área de la salud, sin embargo, en el área de la tecnología, que es aquella área con la mayor cantidad de matriculados, se observa que la proporción entre matriculados masculinos y femeninos es de 6:1; es decir, existe una cantidad de hombres mucho mayor a la cantidad de mujeres en este tipo de carreras.

Posterior a esto, se generaron gráficos de dispersión entre las distintas variables existentes (como arancel anual promedio, acreditación promedio, duración real promedio o ingreso promedio), agrupando los datos por área de la educación para poder analizar correlaciones entre estas y usarlas como futuras referencias durante el desarrollo del trabajo. Estos gráficos son de gran utilidad para el fin del proyecto, ya que nos permiten visualizar de manera más clara el como se relacionan las distintas variables en el contexto de la educación superior. Del gráfico se extraen ciertas correlaciones, como que el arancel anual de las carreras aumenta a medida aumenta a duración real de la carrera, o como que la proporción de alumnos de establecimientos subvencionados tiende a bajar a medida aumenta el arancel de la carrera.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Scatter-matrix.png)

Dentro de estos, se pueden rescatar algunas como una correlación positiva entre el monto de arancel y los ingresos al cuarto año de titulación, el cuál se puede observar de manera más detallada en la figura a continuación. De la figura se extrae que existe una relación directamente proporcional entre el arancel anual de la carrera y el ingreso promedio al cuarto año de titulación, la cual es más marcada en carreras profesionales, sin embargo, en carreras técnicas esta tendencia es más dispersa, es decir, ya no se observa una correlación clara entre ambas variables.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Arancel%20v%20Ingreso.png)

### Experimentación

Como un primer acercamiento a aplicar técnicas de minería de datos, se decidió crear un clasificador simple que tomara todas las variables en consideración para así obtener resultados preliminares de su desempeño, recordando que uno de los objetivos del proyecto es verificar el como depende el ingreso promedio al cuarto año de titulación con respecto a las otras variables de la institución. Para esto, se creó un Decision Tree Classiffier, debido a que su interpretación es más sencilla a la de otros clasificadores, y se le entregaron los datos preprocesados como features del clasificador y los datos de ingreso al cuarto año como las clases que se querían clasificar.

Utilizando la función *cross_val_score* de la librería *sklearn* se entrenó el clasificador con un 5-fold cross validation, obteniendo buenos resultados, tal como se muestra a continuación:

```python
clf = tree.DecisionTreeClassifier()
print(cross_val_score(clf, X, y, cv=5))

>>> array([ 0.96052632,  0.96688742,  0.98      ,  0.98630137,  0.95862069])
```

Se concluye que el clasificador logró un accuracy de 0.971, lo cual es bastante alto, y nos indica que es posible encontrar el sueldo promedio al cuarto año de titulación a partir del resto de las variables. Además se presenta en la siguiente figura un esquema del árbol de decisión implementado, sin embargo, falta realizar un análisis más exhaustivo del mismo. Para visualizar mejor la figura se debe acercar la página.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Decision%20Tree.png)

Por otro lado, como parte de la aplicación de técnicas de minería de datos se aplicó la técnica de clustering "k-means" al conjunto de features anteriormente mencionados, para comprobar si se pueden agrupar las carreras en ciertos grupos más grandes o característicos; para determinar el número de clusters se utilizó el método del codo, concluyendo que el número de clusters a implementar es de 3, como se ve en la figura a continuación.

![](https://github.com/diegobano/MineriaDeDatos/blob/master/images/Elbow%20Method.png)

Esto nos dice que dentro de la educación superior existen tres grupos claramente marcados, como hipótesis iniciales se señalan que estos grupos pueden corresponder a Universidades-CFT-IP o bien a Universidades privadas-Universidades del CRUSH-CFT's e IP's, sin embargo se debe hacer una exploración más en detalle de cada cluster.

### Conclusiones y planificación futura

Como conclusiones respecto a los avances del trabajo se establece que el trabajo va encaminado en una buena dirección, debido a que en general la base de datos utilizada es bastante completa y los métodos de minería de datos utilizados hasta el momento, ya sea de clasificación como de clustering han presentado en general buenos resultados, pudiendo predecir el sueldo promedio de las carreras al cuarto año de titulación a partir de otros datos como arancel anual, acreditación de las carreras, área de la carrera, etc. con un accuracy de 0.971, lo cual es considerablemente alto.

Como trabajo futuro se recalca la necesidad de explorar e interpretar nuestros resultados con un nivel de detalle mayor, para relacionar los resultados de los distintos métodos y darles un nivel de significancia relacionado con el contexto con el cual se trabaja, es decir, con los datos de la educación superior.

Para analizar como afectan los distintos features utilizados en nuestra función objetivo, que es el sueldo al cuarto año de titulación, se pretende entrenar varios clasificadores de las mismas características del clasificador utilizado, pero en cada uno de los clasificadores eliminar uno de los features, de modo de ver como afecta la eliminación de este feature a la determinación de la función objetivo, así, si al eliminar un feature el accuracy de clasificación baja drásticamente entonces se puede concluir que esa característica tiene una gran significancia en la determinación del sueldo promedio al cuarto año. 

Por último se pretenden utilizar otras técnicas de clustering para poder analizar de mejor manera las divisiones formadas en los clusters, así como cluster jerárquico aglomerativo o self organizative maps. Esto con el fin de poder entender mejor el comportamiento de los datos en la educación superior.

### Comentarios generales y comentarios de otros grupos

Respecto al feedback recibido del resto de los grupos se menciona a continuación el como se tomaron en cuenta en el desarrollo de esta parte del proyecto:

* Existían algunas dificultades en la comprensión del objetivo del proyecto y en como se pretende abordar este objetivo, por lo que para este hito se deja expresado de mejor manera el objetivo del proyecto y la metodología propuesta para abordarlo.

* Faltó explicar mucho más en detalle la exploración de datos realizada, fue por esto que para la presente entrega se dio un énfasis mayor en este punto, mostrando histogramas de la distribución de los datos y gráficos de dispersión para mostrar ciertos fenómenos.

* Con respecto a la calidad general de la presentación se recalcó la falta de trabajo en equipo, fue por esto que para esta presentación se realizó una distribución de la presentación para presentar los tres y mostrar de mejor manera el compromiso con el proyecto.

* En general los comentarios expuestos por nuestros compañeros respecto a la presentación radicaban más que nada en la forma de presentar los datos, por lo cual se dio un énfasis mayor en este punto.

