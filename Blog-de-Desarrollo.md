![vispurple banner](https://github.com/Pokoi/Vispurple/blob/master/wiki_images/vispurple_banner.png)

Tiempo total de desarrollo: 7h
***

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