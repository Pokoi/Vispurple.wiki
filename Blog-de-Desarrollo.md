# Blog de Desarrollo de Vispurple
***
Tiempo total de desarrollo: 5h
***

### Modificación de colores

_Fecha:_ 2019.09.01  
_Tiempo invertido:_ 1h  
_Task:_ https://gist.github.com/PurpleBooth/109311bb0361f32d87a2  

_Resumen:_  
Se ha añadido la funcionalidad de reconocimiento del color de cada píxel de la pantalla y poder modificarlo si así lo desea el usuario.

_Metodología:_  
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
Este método, recorre cada píxel del pixmap (convertido previamente a imagen) y extrae su color (`QImage.pixelColor(int x, int y)`), permitiendo compararlo y modificarlo (`QImage.setPixelColor(int x, int y, QColor color)`).