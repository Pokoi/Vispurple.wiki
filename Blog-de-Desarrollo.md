![vispurple banner](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/vispurple_banner.png)

Tiempo total de desarrollo: 40h
***


### Refactorización clases y creación de componentes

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

### Branding Vispurple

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

### Modificación de colores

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