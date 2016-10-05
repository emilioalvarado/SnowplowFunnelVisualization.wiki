![uniandeslogo](http://www.uniandes.edu.co/templates/tmpl_uniandes/images/logo.png)
### Ingeniería de Sistemas y Computación
### Curso: ISIS 4822-VISUAL ANALYTICS 
### Proyecto Final
* Adriana López  	a.lopezs@uniandes.edu.co
* William Rojas  	w.rojas@uniandes.edu.co
* Emilio Alvarado	ea.alvarado67@uniandes.edu.co   

## Contenido

### 1.	Conociendo al cliente
#### 1.1.	Quién es?	
#### 1.2.	Cuál es su trabajo?
#### 1.3.	Qué herramientas utiliza?
### 2.	Identificando la necesidad
#### 2.1.	Cuáles son las tareas que le gustaría resolver?
#### 2.2.	Cuáles de esas tareas representan el mayor impacto para la organización?
#### 2.3.	Qué tipo de tareas no puede realizar con las herramientas actuales?
### 3.	Entendiendo los datos
#### 3.1.	Naturaleza de los datos
#### 3.2.	Origen
#### 3.3.	Estructura
#### 3.4.	Confidencialidad
### 4.	Análisis What, Why and How
#### 4.1.	Abstracción de los datos (WHAT)
#### 4.2.	Abstracción de las tareas (WHY)
#### 4.3.	Modismo  (HOW)
### 5.	Mockup propuesto
### 6.	Referencias y Bibliografía
### 7. Bitácora de Eventos


 
## 1.	Conociendo al cliente
 
### 1.1.	Quién es?
Voicebunny.com es una compañía de generación de contenidos digitales enmarcada en el segmento de grabaciones de audio de locutores profesionales. Su objetivo es conectar a los clientes que requieren voces de alta calidad profesional con los dueños de dichas voces. Dentro de sus servicios se encuentran: la búsqueda y contratación de locutores, la solicitud de audición y selección de locutores, la postulación de proyectos de corta duración y la postulación de proyectos de grabación de gran escala.

Este negocio se desarrolla a través del sitio web https://es.voicebunny.com/, del cual el cliente obtiene gran cantidad de información de visitas a través de herramientas de analítica web, y representan la oportunidad de análisis para este proyecto.

Tuvimos la oportunidad de entrevistarnos con Carlos Rodríguez (Chief Data Scientist) y Abelardo Duarte (Chief of Bunny Fulfillment). Abelardo es el implementador de la solución de analítica de la compañía, y uno de los principales interesados en obtener insights a partir del volumen de datos con que cuenta la compañía en este momento. Carlos es el jefe de científicos de datos, un actor fundamental a la hora de comprender las tareas, los datos y los retos de procesamiento que éstos representan.
### 1.2.	Cuál es su trabajo?
Nuestro cliente está a cargo de la analítica del sitio web de la organización, con el propósito de identificar oportunidades de mejora a través del análisis de los datos de navegación de sus usuarios.
### 1.3.	Qué herramientas utiliza?
Las herramientas utilizadas son: Google Analytics y Snowplow. Con Google Analytics obtienen información de tráfico del sitio e información estándar; con Snowplow adicionalmente pueden almacenar los datos de navegación para análisis posterior, teniendo en cuenta análisis de datos históricos.

## 2.	Identificando la necesidad

### 2.1.	Cuáles son las tareas que le gustaría resolver?
* Navegación de los usuarios, pasos dados entre un punto y otro.
* Respuesta de los usuarios a los diferentes cambios realizados sobre la plataforma, que cambios son mejor aceptados. 
* Cuantas personas pasaron de un paso al siguiente, cuantas se devolvieron, cuantas se salieron en un punto específico y en que punto salen con mas frecuencia (tasas de avance y de salida).
* Mapeo de la información del punto anterior y visualización del tráfico en general.
* Puntos de mayor afluencia de usuarios y puntos de poca concurrencia.
* Clasificación de la información dado el tipo de usuario: anónimo o registrado.
* Cantidad de visitas antes de una compra.
* Comportamiento del funnel de venta en diferentes periodos de tiempo.

### 2.2.	Cuáles de esas tareas representan el mayor impacto para la organización?
Entre las tareas socializadas por el cliente, se enfatizó en la posibilidad de poder realizar comparaciones en el tiempo que ayuden a descubrir patrones y comportamientos de navegación de sus usuarios (insights), y cómo esto podría darle un valor agregado al poder enfocar sus esfuerzos sobre estrategias dirigidas a mejorar el funnel de ventas y la experiencia de usuario.

###2.3.	Qué tipo de tareas no puede realizar con las herramientas actuales?
Con las herramientas que posee actualmente el cliente no le ha sido posible realizar comparaciones a través del tiempo de la información que posee, ha tenido limitaciones para poder trabajar con esa información histórica que guarda, dado que cada vez que realiza una nueva configuración en la herramienta (google analytics), su análisis empieza a ejecutarse en ese instante.

##3.	Entendiendo los datos

###3.1.	Naturaleza de los datos
Los datos con los cuales trabajaremos y para los cuales propondremos una visualización son básicamente registros de tráfico de navegación sobre una página web específica (https://es.voicebunny.com ) con información detallada de ésta, tal como páginas vistas por un usuario, tiempos de conexión, url de origen, sesión, id, hora, fecha, tipo de evento, etc.
###3.2.	Origen
La información proviene de una base de datos relacional, cuyos datos son generados por SnowPlow, una librería de código abierto para la captura y almacenamiento de datos de tráfico en un sitio web. Dicha base de datos contiene registros históricos de aproximadamente 8 meses de navegación sobre el sitio web de es.voicebunny.com.
###3.3.	Estructura
Los datos almacenados siguen el modelo canónico de eventos de SnowPlow, cuyo detalle se encuentra publicado en https://github.com/snowplow/snowplow/wiki/canonical-event-model. 
En general y dada la naturaleza de la información tendremos datos con diferentes tipos de formatos: timestamp como la hora de conexión, varchar como la url, enteros como el id del usuario, entre otros. 
En próximas comunicaciones con el cliente se nos dará acceso a las bases de datos que contienen la información, esto con el fin de iniciar una primera fase de conocimiento y análisis de los datos.
Un punto importante manifestado por el cliente tiene que ver con la normalización de la información en relación al tiempo, es decir, los eventos se almancenan en el uso horario de cada cliente, por tanto es necesario posicionarlos todos en la misma codificación (GMT, por ejemplo).
###3.4.	Confidencialidad
En una primera instancia y en consenso con el cliente, los datos de identificación de los usuarios serán objeto de tareas de ofuscación o enmascaramiento, sin afectar el insumo que se requiere para las tareas de análisis de los mismos. 
###4.	Análisis What, Why and How
###4.1.	Abstracción de los datos (WHAT)
**Tipo de Dataset:** Tabla, donde cada ítem (fila) representa un registro de visita, y cada atributo (columna) representa los diferentes datos que se almacenan de dicha visita.

**Tipos de datos:**
* Identificador del usuario: cuantitativo, secuencial
* Página visitada: categórico
* Fecha-hora de la visita: cuantitativo, secuencial
* Identificador de la sesión: cuantitativo, secuencial
Se trata de una tabla de datos con atributos cuantitativos ordenados como es el caso de la fecha y hora de la visita de cada usuario, el identificador del usuario, el identificador de la sesión y el tipo de evento; y con atributos categóricos no ordenados como la identificación de las páginas web. La disposición de los datos es estática, teniendo en cuenta que se tomarán de una base de datos a una fecha de corte establecida.

###4.2.	Abstracción de las tareas (WHY)

**Tarea1:** **Presentar** la **distribución** de las visitas de los usuarios en el sitio web de la compañía a través del tiempo.

**Tarea 2:** **Identificar** la tasa de conversión (_feature_) de los visitantes al sitio web de la compañía (el % de aquellos usuarios que llegan a efectuar la adquisición de uno de los productos).

**Tarea3:** **Derivar** un conjunto de datos a partir del filtro realizado, generando un dataset de tipo árbol donde cobra importancia el path de navegación del usuario.

**Tarea4:** **Comparar** el comportamiento del funnel de ventas (_feature_) de los visitantes del sitio web entre dos períodos de tiempo definidos por el usuario.

**Tarea5:** **Navegar** (_browse_) a través de los datos de visitas al sitio web para **descubrir** la **correlación** y el impacto (_feature_) en la tasa de conversión de  los visitantes a partir de un cambio aplicado en el sitio web de la compañía. 

**Tarea6:** **Identificar** en qué páginas (_feature_) del funnel de venta los usuarios abandonan la búsqueda con mayor frecuencia.


###4.3.	Modismo  (HOW)

La visualización sugerida está compuesta por varios modismos, los cuales se describen a continuación:

En primera instancia se presenta una visualización general del tráfico del sitio web que utiliza el concepto de _overview_, en ésta se usa como marca el punto y como canales la posición horizontal (que representa el tiempo en el eje X, de izquierda a derecha) la posición vertical (que representa el número de visitas en un día-hora dado), el color (que identifica la página web analizada). Adicionalmente estos puntos están agrupados a través de la conexión por medio de líneas, indicando que los puntos conectados corresponden al número de visitas de la misma página en diferentes momentos en el tiempo. En esta visualización (**visualización # 1**) se expresan (_express_) los datos cuantitativos (tiempo y número de visitas) y se ordenan temporalmente en el eje horizontal; y los datos categóricos se separan (_separate_) diferenciándolos con líneas (puntos conectados) que emplean tonos de color diferente. De esta manera se soporta la **Tarea 1**.

Este primer modismo está encadenado con los demás elementos de la visualización, de tal manera que el resultado de la interacción produce cambios en las demás visualizaciones.

La siguiente parte está conformada por la visualización de dos funnel de ventas (**visualización # 2**), los cuales representan el ‘_embudo_’ que relaciona el comportamiento del número de visitas recibidas a través del sitio web y cómo éstas se van dirigiendo por medio de diferentes páginas web hacia el sitio de compra final por parte del usuario, incluyendo el conteo de visitas en cada punto del proceso. 

Antes de describir la visualización del funnel debemos mencionar que viene acompañada por una tabla con el detalle del comportamiento del mismo, que contiene la página visitada (‘tipo de visita’), la cantidad de visitas y el porcentaje de cada una sobre el total. Esta tabla soporta la **Tarea 2**.

La visualización del _funnel _intenta representar el embudo de ventas, esta es la razón por la que las barras en el diagrama aparecen centradas, para aprovechar una característica preatentiva asociada al entendimiento que el usuario tiene de un embudo (en esta visualización vamos a enmarcar las barras en un marco que ilustra un embudo). Aquí se usa como marca la línea y como canal la posición vertical (indicando las páginas visitadas en la ruta del proceso de compra), en sentido descendente de arriba hacia abajo; y la longitud (indicando el % de visitas por página). También se usa el canal de saturación de color para representar el avance en las páginas hacia el punto de compra. En esta visualización se expresan los datos cuantitativos de porcentaje de visitas, y se ordenan de acuerdo a las páginas que representan el proceso de navegación y compra.

Como se indicó anteriormente, la interacción en la primera visualización genera modificaciones en las demás. Es así como la primera soporta el filtro por rangos de tiempo, de tal manera que los datos de tráfico pertenecientes al filtro conforman (_derivan_) un nuevo dataset en donde prima la secuencia de visitas hacia las páginas que conforman el proceso de compra, por tal razón el dataset generado tiene características de árbol, dada la jerarquía y orden de páginas  que llevan al punto de compra final (hojas del árbol). Estos elementos soportan la **Tarea 3**.

A partir de la selección de dos periodos de tiempo utilizando el filtro de la visualización # 1, es posible obtener dos set de datos para generar la visualización de doble funnel de la segunda parte (visualización # 2). En ésta es posible comparar la tasa de conversión de cada período de tiempo, así como el comportamiento de cada funnel en cada una de las páginas del proceso de venta (barras del diagrama). Estos elementos soportan la **Tarea 4**.

En la parte inferior izquierda aparece la **visualización # 3**, que corresponde al comportamiento de las visitas en las páginas web que participan del proceso de venta (únicamente las que pertenecen al funnel). Esta gráfica se actualiza a partir de los filtros anteriormente descritos, y permite al usuario realizar la navegación sobre estos datos específicos para descubrir insights asociados al comportamiento del funnel y las visitas de las páginas, en relación con ajustes que se le hicieron al sitio web en un periodo de tiempo determinado y que el cliente conoce (estos cambios no aparecen reflejados en los datos). Estos elementos soportan la **Tarea 5**. Esta visualización utiliza el modismo descrito en la visualización # 1, salvo que contiene únicamente las páginas que participan en el proceso de venta.

Por último, en la parte inferior derecha se presenta la **visualización # 4**, que contiene aquellas páginas que representan las hojas del árbol, es decir, la página final en la que terminó el proceso de navegación del usuario. Esta visualización utiliza el modismo de barchart, donde la marca es la línea, y los canales la longitud (que indica el número de visitas) y el tono de color (que indica el atributo categórico de la página visitada por última vez en el proceso de compra). Los datos están expresados y ordenados de menor a mayor número de visitas. El propósito es identificar la página o páginas diferentes a la página de compra en la que el usuario finaliza su búsqueda y navegación por el sitio, sin finiquitar una compra efectiva. Estos elementos soportan la **Tarea 6**.


###5.	Mockup propuesto

El mockup de la visualización propuesta se encuentra publicado en la siguiente ruta: https://drive.google.com/file/d/0B4YkS5NdSeRHUVhuTENSTTc4bmc/view

###6.	Referencias y Bibliografía

* https://es.voicebunny.com/
* https://es.wikipedia.org/wiki/Embudo_de_ventas
* http://snowplowanalytics.com/
* https://github.com/snowplow/snowplow
* https://github.com/snowplow/snowplow/wiki/canonical-event-model 
* https://www.crcpress.com/Visualization-Analysis-and-Design/Munzner/p/book/9781466508910

### 7. Bitácora de Eventos

FECHA EVENTO 
**2016-09-18 **
Identificación de temas asociados al proyecto: 

1. Salesfunnelmanagement( ofunnelde ventas )
2. GoogleAnalytics 
3.Snowplow 
4.Kissmetrics 

**2016-09-19** 
Revisión preliminar de literatura sobre los temas identificados 

**2016-09-23 **
Revisión de temas adicionales: la compañía del cliente y el modelo que utilizan 
https://es.voicebunny.com/ 
https://github.com/snowplow/snowplow/wiki/canonical-event-model 

**2016-09-28** 
Creación preguntas para entrevista al cliente 
Envío de citación al cliente para entrevistainicial 
**2016-09-29**
El clientes contesta la citación, dando como opción para la entrevista la fecha 2016-10-03, en horas de la noche, via Google Hangouts.

**2016-10-03 **
Entrevista ProyectoVisualAnalyticsUniandes-SnowplowfunnelVis, en la cual se propusieron y lograron los siguiente objetivos:  
·                 obtener el contexto del negocio 
·                 identificar las principales necesidades del cliente 
·                 tener un primer entendimiento de los datos 
 
Duraciónaproximada: una hora. 
Participantes:  
·                 Adriana López (Mine) 
·                 William Rojas (Mine) 
·                 Emilio Alvarado (Mine) 
·                 Carlos Rodríguez (ChiefDataScientist) 
·                 Abelardo Duarte (ChiefofBunnyFulfillment)  
 
**2016-10-03**
Realización primer informe:  
·                 Caracterización de los datos 
·                 What& Why 
·                 Planteamiento de solución - how 

**2016-10-04**
Entrega de primer informe.
