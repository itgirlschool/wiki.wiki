## Описание
По умолчанию элементы отображаются плоскими и в той же плоскости, что и блок, содержащий их. Двумерные функции преобразования могут изменять внешний вид элемента, но этот элемент по-прежнему отображается в той же плоскости, что и содержащий его блок.

Свойство `perspective` определяет расстояние от плоскости экрана до точки сходимости линий и тем самым задаёт, насколько выражен эффект перспективы. Делая элементы выше по оси Z (ближе к зрителю) и кажущимися большими, а те, которые находятся дальше — меньшими. 

_Прим. Точка сходимости по умолчанию располагается в центре элемента и может быть изменена с помощью свойства perspective-origin._

_Прим. Свойство  не наследуется._

## Синтаксис
Свойство `perspective` принимает следующие значения:
1.  none - значение по умолчанию, указывает, что не применять перспективу к элементу.
2.  число - расстояние от плоскости монитора до точки сходимости линий. Нулевое или отрицательное значение отменяет действие перспективы. Чем меньше значение, тем более выраженной выглядит перспектива и наоборот.

![perspective-ex](https://i.pinimg.com/originals/ba/09/07/ba09070cc6daf0460f633d53d9ac3945.jpg)

3.  initial - устанавливает свойство в значение по умолчанию.
4.  inherit - указывает, что значение наследуется от родительского элемента.

## Пример
Применяем `perspective `для контейнера и используем свойство transform: rotateX/rotateY для элемента, чтобы увидеть наклон.

<pre><code>.h2{
  padding-bottom:40px;
}
.container {
  width: 500px;
  margin: 0 40px;
  background: rgba(195,209,212, .7);
  border-radius: 5px;
  perspective: 500px;
}

.perspective {
  height: 160px;
   border-radius: 5px;
  background: rgba(69, 65, 181, 1);
   transform: rotateX(45deg);	
}

</code></pre>

### Результат в браузере

![perspectiveX](https://i.pinimg.com/originals/e0/02/4c/e0024c70631a02be2b8173eb44ee131f.jpg)

## Пример

<pre><code>.h2{
  padding-bottom:40px;
}
.container {
  width: 500px;
  margin: 0 40px;
  background: rgba(195,209,212, .7);
  border-radius: 5px;
  perspective: 500px;
}

.perspective {
  height: 160px;
   border-radius: 5px;
  background: rgba(69, 65, 181, 1);
   transform: rotateY(45deg);	
}

</code></pre>

### Результат в браузере

![perspectiveY](https://i.pinimg.com/originals/96/31/19/963119b504c6d3d7a4875c4269402747.jpg)



## Поддержка браузерами
![browser-support](https://i.pinimg.com/originals/2a/e9/4e/2ae94eed44516058090c8c79587c5b3b.jpg)

## Примечание
Использованные источники
* [Справочник html5book](https://html5book.ru/3d-transform/#perspective)
* [Справочник webref](https://webref.ru/css/perspective)