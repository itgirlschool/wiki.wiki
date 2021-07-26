 # Flex позиционирования

# **Понимание Flex позиционирования**

Для понимания Flex позиционирования будем использовать простейшую разметку.

Создадим div, который будет являться контейнером. Внутри него будут еще 4 div, каждый разного цвета. Зададим минимальные стили. Ширину и высоту для контейнера, а также высоту, ширину и цвет для внутренних элементов, чтобы их было видно.

```
<div class="container">
  <div class="red"></div>
  <div class="green"></div>
  <div class="blue"></div>
  <div class="purple"></div>
</div>
----------------------------------------------------------------------------------
.container {
    height: 200px;
    width: 100%;
}

.red {
    background-color: red;
    width: 100px;
    height: 100px;
}

.green {
    background-color: green;
    width: 100px;
    height: 100px;
}

.blue {
    background-color: blue;
    width: 100px;
    height: 100px;
}

.purple {
    background-color: purple;
    width: 100px;
    height: 100px;
}
```

Результат:

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled.png?raw=true)

Расставим элементы горизонтально, для этого достаточно div с классом container прописать свойство display: flex.

```
.container {
    height: 200px;
    width: 100%;
    display: flex;
}
```

Результат:

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%201.png?raw=true)

# Расстояние между flex элементами

## Свойство justify-content.

Для управления расстоянием между элементами используется css свойство justify-content.

Это свойство также применяется к блоку-контейнеру и может принимать следующие значения:

- flex-start — элементы расположены друг за другом начиная с начала контейнера (оно применяется по умолчанию);

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%201.png?raw=true)

- flex-end — элементы расположены друг за другом и смещены к концу контейнера;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%202.png?raw=true)

- center — элементы расположены друг за другом и центрированы;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%203.png?raw=true)

- space-between — элементы равномерно распределены от начала до конца контейнера с отступами между друг-другом;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%204.png?raw=true)

- space- around — элементы равномерно расположены от начала до конца контейнера с отступами между друг-другом, а также от краев контейнера.

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%205.png?raw=true)

## Свойство align-items

FlexBox технология также дает возможность выравнивать их и по вертикали, для этого зададим нашему контейнеру рамку.

```
.container {
    height: 200px;
    width: 600px;
    display: flex;
    justify-content: space-around;
    border: 2px solid #ccc;
}
```

Для выравнивания flex элементов по вертикали используется свойство align-items, которое применяется к контейнеру.

Здесь мы можем задать следующие значения:

- flex-start — значение по умолчанию, элементы выравниваются по верхней границе контейнера;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%206.png?raw=true)

- flex-end — элементы выравниваются по нижней границе контейнера;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%207.png?raw=true)

- center — элементы выравниваются по середине контейнера.

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%208.png?raw=true)

## Направление flex-элементов

Мы можем задать направление для flex-элементов при помощи **flex-direction.**

Свойство может принимать следующие значения:

- **row** – слева направо (по умолчанию);
- **row-reverse** – справа налево;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%209.png?raw=true)

- **column** – сверху вниз;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2010.png?raw=true)

- **column-reverse** – снизу вверх.

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2011.png?raw=true)

# Многострочность flex-контейнера

Сейчас у нас всего 4 элемента в контейнере, но их может быть и больше. FlexBox дает нам возможность определять, как следует поступать с элементами: ужимать их и размещать в одной строке или переносить на следующие строки.

## Свойство контейнера **flex-wrap.**

Оно может принимать следующие значения:

- **nowrap** – элементы в одной строке, если не помещаются в контейнер, то выходят за его границы (стоит по умолчанию);

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2012.png?raw=true)

- **wrap** – элементы переносятся на следующие строки, если не помещаются в одну;

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2013.png?raw=true)

- **wrap-reverse** – похоже на **wrap**, только в обратном направлении.

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2014.png?raw=true)

Чтобы посмотреть, как это работает, добавим в нашу верстку ещё 8 элементов. В итоге получим 12.

```
.container {
    height: 200px;
    width: 600px;
    display: flex;
    justify-content: space-around;
    border: 2px solid #ccc;
    flex-wrap: nowrap;
}
```

Результат:

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2012.png?raw=true)

# Выравнивание многострочного контента внутри контейнера

Мы можем определять положение многострочного контента внутри контейнера по вертикальной оси (если элементы расположены горизонтально).

Например, можно позиционировать его вверху, внизу, в середине, по всему контейнеру (первая и последняя строки прижаты к краям), по всему контейнеру (с равным расстоянием между строками и краями), а также растягивая элементы по всей возможной области (если элементам не задана высота).

## Свойство **align-content.**

Принимает следующие значения:

- **flex-start** (по умолчанию);

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2015.png?raw=true)

- **flex-end**

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2016.png?raw=true)

- **center**

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2017.png?raw=true)

- **space-between**

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2018.png?raw=true)

- **space-around**

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2019.png?raw=true)

- **stretch** (если элементам задана высота, то будет проигнорировано).

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Untitled%2020.png?raw=true)

Для большей наглядности увеличим высоту нашего контейнера, а в верстке оставлю 8 элементов. У контейнера в итоге будут следующие стили:

```
.container {
    height: 400px;
    width: 600px;
    display: flex;
    border: 2px solid #ccc;
    flex-wrap: wrap;
    align-content:flex-start;
}
```