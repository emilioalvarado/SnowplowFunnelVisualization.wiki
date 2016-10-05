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

### 2.2.	Cuáles de esas tareas representan el mayor impacto para la organización?
Entre las tareas socializadas por el cliente, se enfatizó en la posibilidad de poder realizar comparaciones en el tiempo que ayuden a descubrir patrones y comportamientos de navegación de sus usuarios (insights), y como esto podría darle un valor agregado al poder enfocar sus esfuerzos sobre estrategias dirigidas a mejorar el funnel de ventas y la experiencia de usuario.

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
###3.4.	Confidencialidad
En una primera instancia y en consenso con el cliente, los datos de identificación de los usuarios serán objeto de tareas de ofuscación o enmascaramiento, sin afectar el insumo que se requiere para las tareas de análisis de los mismos. 
###4.	Análisis What, Why and How

###4.1.	Abstracción de los datos (WHAT)
**Tipo de Dataset: **Tabla, donde cada ítem representa un registro de visita, y cada atributo representa los diferentes datos que se almacenan de dicha visita.

**Tipos de datos:**
* Identificador del usuario: cuantitativo, secuencial
* Página visitada: categórico
* Fecha-hora de la visita: cuantitativo, secuencial
* Identificador de la sesión: cuantitativo, secuencial
Se trata de una tabla de datos con atributos cuantitativos ordenados como es el caso de la fecha y hora de la visita de cada usuario, así como el tipo de evento,  y no ordenados como la identificación de las páginas web.

###4.2.	Abstracción de las tareas (WHY)

**Tarea1:** **Presentar** la **distribución** de las visitas de los usuarios en el sitio web de la compañía a través del tiempo.

**Tarea 2:** **Identificar** la tasa de conversión (_feature_) de los visitantes al sitio web de la compañía (el % de aquellos usuarios que llegan a efectuar la adquisición de uno de los productos).

**Tarea3:** **Derivar** un conjunto de datos a partir del filtro realizado, generando un dataset de tipo árbol donde cobra importancia el path de navegación del usuario.

**Tarea4:** **Comparar** el comportamiento del funnel de ventas (_feature_) de los visitantes del sitio web entre dos períodos de tiempo definidos por el usuario.

**Tarea5:** **Navegar** (_browse_) a través de los datos de visitas al sitio web para **descubrir** la **correlación** y el impacto (_feature_) en la tasa de conversión de  los visitantes a partir de un cambio aplicado en el sitio web de la compañía. 

**Tarea6:** **Identificar** en qué página (_feature_) del funnel de venta los usuarios abandonan la búsqueda con mayor frecuencia.


###4.3.	Modismo  (HOW)
Tarea1: Agregar los datos sobre cada uno de los eventos de los visitantes a la página con el fin de determinar la tasa de conversión.
Tarea2: Filtrar  dos períodos de tiempo diferentes definidos por el analista de la información, con el fin de analizar el comportamiento de los visitantes de su página WEB en el rango seleccionado, que puedan verse en la misma visualización para realizar la  comparación.
Tarea3: Partición de los datos con le fin de identificar el punto en el cual se hace un cambio en la búsqueda y su impacto en la tasa de conversión.
Tarea4: Separar los datos de aquellos visitantes dependiendo del punto en el cual abandonan la página con el fin de poder identificar el punto en el cual se presentan más abandonos.
Tarea5: Seleccionar aquellos clientes que visitan la página antes de hacer una compra.

Canales a emplear: Saturación de color teniendo en cuenta que se está analizando el cambio de una variable categórica a través del tiempo, posición que normalmente es definida para éste tipo de análisis asi: la parte superior el total de visitantes y en la parte más baja los clientes fidelizados.

###5.	Mockup propuesto

![SnowPlowmockup](https://drive.google.com/file/d/0B4YkS5NdSeRHTkVrTExpVFBjOFU/view?usp=sharing)
![uniandeslogo](http://www.uniandes.edu.co/templates/tmpl_uniandes/images/logo.png)

###6.	Referencias y Bibliografía

* https://es.voicebunny.com/
* https://es.wikipedia.org/wiki/Embudo_de_ventas
* http://snowplowanalytics.com/
* https://github.com/snowplow/snowplow
* https://github.com/snowplow/snowplow/wiki/canonical-event-model 
* https://www.crcpress.com/Visualization-Analysis-and-Design/Munzner/p/book/9781466508910



