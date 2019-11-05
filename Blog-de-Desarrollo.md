![vispurple banner](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/vispurple_banner.png)

Tiempo total de desarrollo: 53.5h  
Desarrolladores del proyecto: [Jesús Villar ](https://github.com/Pokoi)

***
## Cronología de entradas:  

· [1 de septiembre de 2019 | Modificación de colores](#_1)  
|  
· [4 de septiembre de 2019 | Branding Vispurple](#_2)  
|  
· [1 de octubre de 2019 | Refactorización clases y creación de componentes](#_3)  
|  
· [7 de octubre de 2019 | Análisis de requisitos funcionales](#_4)  
|  
· [22 de octubre de 2019 | Revisión de los requisitos funcionales](#_5)  
|  
· [23 de octubre de 2019 | Modificación de diseño de aplicación](#_6)   
|  
· [4 de noviembre de 2019 | Análisis funcionales centrados en usuarios](#_7)   
|  
· [5 de noviembre de 2019 | Rediseño de la aplicación centrado en usuarios](#_8)     


***

### Rediseño de la aplicación centrado en usuarios <a name="_8"></a>

_Fecha:_ 2019.11.05  
_Tiempo invertido:_ 4h = 4h documentación    
_Task:_ https://github.com/Pokoi/Vispurple/issues/8 

**_Resumen:_**   
Rediseño de la aplicación, orientándolo en los requisitos centrados en los usuarios según la configuración actual de los requisitos funcionales.

**_Metodología:_**  

Tras modificar los requisitos funcionales, era necesario re-diseñar algunos conceptos de la interfaz de la aplicación.  

**_Resultados:_**  

En estas imágenes se muestran los cambios realizados:  
    
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%208%402x.png)   
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%209%402x.png)  
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%2010%402x.png)  


**_Fuentes consultadas:_**   

`None`



***


### Modificación diseño de aplicación <a name="_7"></a>

_Fecha:_ 2019.11.04  
_Tiempo invertido:_ 2.5h = 2.5h documentación    
_Task:_ https://github.com/Pokoi/Vispurple/issues/7 

**_Resumen:_**   
Modificación de los requisitos funcionales centrándolos en los posibles usuarios.

**_Metodología:_**  

Tras presentar el documento de requisitos funcionales, se ha procedido a revisar los requisitos centrándolos en los posibles usuarios a los que va dirigida la aplicación.     

**_Resultados:_**  

Se han actualizado los requisitos resultando:  
  
1 Generación y modificación de filtros visuales  
* El usuario puede seleccionar todas las ventanas y el escritorio de un monitor (pantalla completa) o una ventana individual que vaya a ser renderizada en la región de previsualización.
* El usuario visualiza una lista con los filtros preexistentes entre los cuales puede elegir cuál quiere editar. Un filtro está compuesto por una o por la unión de varias Unidades de Modificación. Cada Unidad de Modificación está compuesta por una Operación y un Parámetro. Las operaciones son las que dan nombre a las modificaciones y son acciones concretas de edición. Por ejemplo: saturación de la imagen. Los parámetros permiten personalizar el grado de afectación de dicha operación. Por ejemplo: un parámetro del “5%” en la operación “saturación de la imagen” baja la saturación al 5%. 
* Los filtros predeterminados son: 
* * Alto contraste
* * Simulación bajo contraste
* * Escala de grises
* * Colores invertidos
* * Desenfoque
* * Simulación protanopia
* * Contrarresto protanopia
* * Simulación deuteranopia
* * Contrarresto deuteranopia
* * Simulación tritanopia
* * Contrarresto tritanopia
* * Simulación monocromatismo rojo
* * Contrarresto monocromatismo rojo
* * Simulación monocromatismo verde
* * Contrarresto monocromatismo verde
* * Simulación monocromatismo azul
* * Contrarresto monocromatismo azul
* Al seleccionar un filtro, se muestran las Unidades de Modificación de ese filtro y dicho filtro se aplica a la región de previsualización para observar su efecto.
* En la lista de las Unidades de Modificación, el usuario puede modificar el orden de aplicación de las mismas arrastrandolas creando un orden descendente. 
* El usuario también puede modificar los parámetros de las operaciones. Esta modificación se realiza arrastrando un slider y/o escribiendo el número deseado en su casilla correspondiente. 
* La cantidad de Unidades de Modificación es fija. Para añadir nuevas unidades de modificación se debe modificar el código base del proyecto.
* El usuario puede crear nuevos filtros guardando las alteraciones que ha realizado sobre las Unidades de Modificación. Al guardarlos deberá dotar al filtro resultante de un nuevo nombre, siendo por defecto “[Nombre del filtro del que procede]_modification”. 
* El guardado de los filtros se realiza como un archivo de texto plano o xml en una carpeta de archivos locales
* El usuario puede cargar filtros creados por otros usuarios cargando los archivos de texto plano o xml. 
* La lista de filtros preexistentes se actualiza al cargar un nuevo filtro o guardar un filtro nuevo.
* El usuario puede guardar una captura de la región de previsualización como imagen. Al guardar la captura, el usuario deberá darle un nombre a la captura (por defecto tendrá el nombre “untitled”), su formato (por defecto será “.jpeg”) y su ruta de destino (por defecto será la carpeta donde esté el ejecutable de la aplicación). 
* Al elegir el formato de imagen se abrirá un desplegable con los formatos de imagen. 
* Al elegir su ruta de destino se abrirá un nuevo explorador de archivos donde el usuario puede navegar hasta situarse donde se quiera guardar la captura.    
  
2 Análisis de accesibilidad visual 
* El usuario puede seleccionar todas las ventanas y el escritorio de un monitor (pantalla completa) o una ventana individual que vaya a ser renderizada en la región de previsualización.
* El usuario puede trazar una selección en la región de previsualización. El trazo de selección sigue la posición del ratón, dentro de los márgenes de la región de previsualización, al mantener pulsado el botón izquierdo del ratón. 
* Una vez terminada la selección, el usuario puede visualizar los índices de accesibilidad con los colores contiguos, mostrándose en una tabla, así como un check indicando si es o no accesible según las diferentes patologías expuestas. 
* Las patologías expuestas son:  
* * Daltonismo ( protanopia, deuteranopia, tritanopia y monocromismo)
* * Visión de bajo contraste    

3 Corrección visual de videojuegos para jugadores con patologías visuales
* El usuario puede seleccionar todas las ventanas y el escritorio de un monitor (pantalla completa) o una ventana individual.
* La lista de ventanas activas y monitores se actualizan al elegirlas.
* El usuario selecciona la tasa de refresco en frames por segundo de la ventana de adaptación  (30 fps - 60 fps - 90 fps - 120 fps - sin límite). El valor por defecto está por decidir. Se muestra al usuario un aviso de que la tasa de refresco puede afectar al rendimiento del juego.
* El usuario puede elegir qué filtro aplicar entre los existentes. Los filtros existentes están definidos por aquellos predeterminados de la aplicación (véase la lista expuesta en el punto 1 de este mismo apartado).
* El usuario elige cuándo comenzar la corrección visual mediante un botón de activación.
* Al comenzar la corrección visual se crea una nueva ventana con la imagen corregida. Esta ventana es arrastrable y escalable, modificando su posición y tamaño.
* Una vez comenzada la adaptación el usuario puede cambiar el filtro y la ventana a la que se le aplica, actualizándose automáticamente en la ventana de la adaptación. 
* Al cerrarse la ventana sobre la que se está haciendo la modificación se cierra automáticamente la ventana de adaptación. 
 

**_Fuentes consultadas:_**   

`None`



***

### Modificación diseño de aplicación <a name="_6"></a>

_Fecha:_ 2019.10.23  
_Tiempo invertido:_ 1h = 1h documentación    
_Task:_ https://github.com/Pokoi/Vispurple/issues/3 

**_Resumen:_**   
Modificación del diseño de la aplicación en relación a la configuración actual de los requisitos funcionales.

**_Metodología:_**  

Tras modificar los requisitos funcionales, era necesario re-diseñar algunos conceptos de la interfaz de la aplicación. La vista afectada era la relativa a los ajustes de filtro. 

**_Resultados:_**  

En estas dos imágenes se muestran los cambios realizados:  
  
Antes:  
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%205%402x.png) 
Después:    
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%207%402x.png) 


El nuevo diseño incorpora la nueva nomenclatura, la elección de un único filtro activable y la posibilidad de ordenar las unidades de modificación.  

**_Fuentes consultadas:_**   

`None`



***


### Revisión de los requisitos funcionales <a name="_5"></a>

_Fecha:_ 2019.10.22  
_Tiempo invertido:_ 2h = 2h documentación    
_Task:_ https://github.com/Pokoi/Vispurple/issues/2 

**_Resumen:_**   
Revisión del documento de requisitos funcionales.

**_Metodología:_**  

Tras presentar el documento de requisitos funcionales, se ha procedido a revisar algunos conceptos que no quedaban los suficientemente claros o bien explicados.   

**_Resultados:_**  

Se ha detallado en un documento los siguientes requisitos:  

_Filtros parametrizables_  
* Las modificaciones de la área de previsualización se realizan mediante la aplicación de un filtro cada vez
* Un filtro está compuesto por una o por la unión de varias Unidades de Modificación.
* El orden de aplicación de las Unidades de Modificación que componen un filtro se realizará de manera descendente.
* La cantidad de Unidades de Modificación es fija. Para añadir nuevas unidades de modificación se debe modificar el código base del proyecto.
* Cada Unidad de Modificación está compuesta por una Operación y un Parámetro.
* Las operaciones son las que dan nombre a las modificaciones y son acciones concretas de edición. Por ejemplo: saturación de la imagen.
* Los parámetros permiten personalizar el grado de afectación de dicha operación. Por ejemplo: un parámetro del “5%” en la operación “saturación de la imagen” baja la saturación al 5%.  
* Existen unos filtros predeterminados
* * Alto contraste
* * Simulación bajo contraste
* * Escala de grises
* * Colores invertidos
* * Desenfoque
* * Simulación protanopia
* * Contrarresto protanopia
* * Simulación deuteranopia
* * Contrarresto deuteranopia
* * Simulación tritanopia
* * Contrarresto tritanopia
* * Simulación monocromatismo rojo
* * Contrarresto monocromatismo rojo
* * Simulación monocromatismo verde
* * Contrarresto monocromatismo verde
* * Simulación monocromatismo azul
* * Contrarresto monocromatismo azul
* Que se pueden personalizar por el usuario alterando sus Unidades de Modificación.
* Se permite guardar la personalización de los filtros predeterminados como filtros nuevos.
* Se permite la creación de filtros propios mediante la combinación de Unidades de Modificación y guardar dicha combinación como un filtro nuevo.
* El guardado de los filtros se realiza como un archivo de texto plano o xml en una carpeta de archivos locales
* Se pueden cargar filtros creados por otros usuarios cargando los archivos de texto plano o xml


**_Fuentes consultadas:_**   

`None`


***
### Análisis de requisitos funcionales <a name="_4"></a>

_Fecha:_ 2019.10.07  
_Tiempo invertido:_ 4h = 4h documentación    
_Task:_ https://github.com/Pokoi/Vispurple/issues/1#issue-504722013  

**_Resumen:_**   
Elaboración de documento de requisitos funcionales.

**_Metodología:_**  

Tras una tutoría con el tutor del proyecto, Ángel Rodríguez Ballesteros, se ha procedido a elaborar un documento explicativo con los requisitos funcionales de la aplicación así como unos mock-ups explicativos de la interfaz.  

**_Resultados:_**  

Se ha detallado en un documento los siguientes requisitos:  
    
_Visualización en tiempo real del escritorio_
* Opciones de selección entre los monitores activos del ordenador del usuario
* Opciones de selección entre las ventanas activas en ese monitor (incluyendo una opción fullscreen para el monitor entero)
* Opciones de selección de tasa de refresco en frames por segundo de la previsualización (30 fps - 60 fps - 90 fps - 120 fps - sin límite)
* Visualización de un área de previsualización del área seleccionada
* Opciones de ​desanclar y ​anclar el área de previsualización a la ventana principal, permitiendo extender esa nueva ventana desanclada a pantalla completa

_Filtros parametrizables_  
* Presentación de filtros predeterminados
* * Alto contraste
* * Simulación bajo contraste
* * Escala de grises
* * Colores invertidos
* * Desenfoque
* * Simulación protanopia
* * Contrarresto protanopia
* * Simulación deuteranopia
* * Contrarresto deuteranopia
* * Simulación tritanopia
* * Contrarresto tritanopia
* * Simulación monocromatismo rojo
* * Contrarresto monocromatismo rojo
* * Simulación monocromatismo verde
* * Contrarresto monocromatismo verde
* * Simulación monocromatismo azul
* * Contrarresto monocromatismo azul
* Modificación de los parámetros de los filtros predeterminados
* Creación de nuevos filtros en base a los predeterminados
* Guardado automático de los filtros como un archivo de texto plano o xml en una carpeta de archivos locales  
* Carga de filtros creados por otros usuarios cargando archivos de texto plano o xml
* Combinación de varios filtros como filtros activos
* Aplicación de los filtros activos al área de previsualización

_Screenshot modificada_  
* Guardar una screenshot de la previsualización con los filtros activos como imagen
* Determinar nombre de la imagen
* Determinar ruta de la imagen
* Determinar formato de la imagen


Las simulaciones de la interfaz de la aplicación resultarían: 
   
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%204%402x.png) 
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%205%402x.png)
![Screenshot](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/Recurso%206%402x.png)

**_Fuentes consultadas:_**   

`None`


***
### Refactorización clases y creación de componentes <a name="_3"></a>

_Fecha:_ 2019.10.01  
_Tiempo invertido:_ 24h = 24h desarrollo    
_Task:_ https://github.com/users/Pokoi/projects/1#card-26513607  

**_Resumen:_**   
Modificar la clase LiveScreen creando nuevos componentes auxiliares: screenpreview, recolor e interface

**_Metodología:_**  

Se han modificado la estructura del proyecto a una estructura basada en programación estructurada, generando una lista de punteros a aquellas funciones subscritas por medio de la interacción del usuario con la interfaz de la aplicación.  

**_Resultados:_**  

Se plantea usar un Modelo Vista Controlador ([Model View Controller [Wikipedia]](https://en.wikipedia.org/wiki/Model–view–controller)) en la siguiente actualización del proyecto, ya que el modelo actual no es óptimo. 

**_Fuentes consultadas:_**   

`None`


***
### Branding Vispurple <a name="_2"></a>

_Fecha:_ 2019.09.04  
_Tiempo invertido:_ 9h = 8h desarrollo + 1h documentación     
_Task:_ https://github.com/users/Pokoi/projects/1#card-25899212  

**_Resumen:_**   
Generación del branding de la aplicación.  

**_Metodología:_**  

El proceso de creación del nombre "Vispurple" proviene de un proceso de investigación en la fisiología visual.  
"Vispurple" proviene de _visual purple_, nombre común que recibe la _rhodopsin_ (o _rodopsina_ en castellano), la proteína sensible a la luz que se encuentra en los bastones de la retina y cuya degradación posibilita la percepción de la luz.  

Los colores corporativos también proceden de dicho nombre, siendo el principal color el morado aplicado sobre fondo negro para facilitar la accesibilidad. En todas las aplicaciones sobre fondo blanco se usarán las versiones en negro en vez de en morado.  

**_Resultados:_**  

`Pendiente de actualizar las imágenes` 

**_Fuentes consultadas:_**   

Guyton, A.C.& Hall, J.E. (2011). "Tratado de Fisiología médica". 12ª Edición. Interamericana-McGraw-Hill. Madrid.


***
### Modificación de colores <a name="_1"></a>

_Fecha:_ 2019.09.01  
_Tiempo invertido:_ 3h = 1h desarrollo + 2h documentación   
_Task:_ https://github.com/users/Pokoi/projects/1#card-25443658   

**_Resumen:_**   
Se ha añadido la funcionalidad de reconocimiento del color de cada píxel de la pantalla y poder modificarlo si así lo desea el usuario.

**_Metodología:_**  
Se han añadido los métodos: 
```c++ 
private:
  void LiveScreen::recolor_image();

private slots:
  void LiveScreen::toggle_recolor();
```
Y se ha incorporado un nuevo elemento de UI y un boolean, 
```c++ 
private:
  void QCheckBox* recolor_button;
  void bool need_to_recolor = false;
```

Este checkbox, cuya estado de activación está ligada al booleano, posibilita activar la funcionalidad del método `void recolor_image()`.
Este [método](https://github.com/Pokoi/Vispurple/wiki/%5BC%5D-LiveScreen#void-livescreenrecolor_image), recorre cada píxel del pixmap (convertido previamente a imagen) y extrae su color (`QImage.pixelColor(int x, int y)`), permitiendo compararlo y modificarlo (`QImage.setPixelColor(int x, int y, QColor color)`).  

**_Resultados:_**  

![Opción de recoloreado desactivada.](https://github.com/Pokoi/Qt_ScreenLiveTest/blob/master/wiki_images/20190901_recolor_false.jp2)
*Imagen con la opción de recoloreado desactivada*

![Opción de recoloreado activada. Los colores blancos pasan a pintarse rojos.](https://github.com/Pokoi/Qt_ScreenLiveTest/blob/master/wiki_images/20190901_recolor_true.jp2)
*Imagen con la opción de recoloreado activada*

Se aprecia un problema con la tolerancia del color, de manera que en algunos lugares en los que se añade una sombra de superposición de ventanas o gradientes no se aplica correctamente la modificación de color. Para corregirlo se propone realizar interpolaciones o añadir un margen de tolerancia. 
Se ha añadido una nueva card en el dashboard sobre ello (https://github.com/users/Pokoi/projects/1#card-25881554).

**_Fuentes consultadas:_**   
https://doc.qt.io/qt-5/qimage.html -> Documentación oficial de Qt QImage Class
https://www.qtcentre.org/threads/48211-How-to-change-QPixmap-color-from-black-to-red?p=300215#post300215 -> Foro de Qt. 