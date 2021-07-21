## Описание
Определяет, как дочерние элементы должны отображаться в 3D-пространстве. Это свойство должно использоваться совместно с transform.

_Прим. Свойство устанавливается для родительского элемента и не наследуется._

## Синтаксис
Свойство `transform-style` принимает следующие значения:
1. _flat_ - значение по умолчанию. Все дочерние элементы отображаются плоскими в двумерной плоскости блока-контейнера.
2. _preserve-3d_ - располагает элементы в трехмерном пространстве.
3. _initial_ - устанавливает значение свойства в значение по умолчанию.
4. _inherit_ - наследует значение свойства от родительского элемента.


## Пример
Создаем два контейнера `div class="container style-flat"` и  `div class="container style-3d" `, в каждый из которых вкладываем элемент `div class="flip"`, который хотим повернуть. Используем контейнер другого цвета и задаем свойство perspective, чтобы наглядно отследить разницу поведения свойств flat и preserve-3d.

**Код CSS выглядит следующим образом:**
<pre><code>.container {
  width: 500px;
  perspective: 500px;
  margin: 0 40px;
  background: rgba(195,209,212, .7);
  border-radius: 5px;
}
.style-flat {
  transform-style: flat;
}
.style-3d {
  transform-style: preserve-3d;
}
.flip {
  height: 160px;
  transform: rotateX(45deg);
  border-radius: 5px;
  background: rgba(69, 65, 181, 1);
}
</code></pre>

### Результат в браузере

![transform-style-result](https://i.pinimg.com/originals/fc/03/a9/fc03a90cb5a88f9584f6f78290996bb8.jpg)

Таким образом видим, что используя свойство flat объект наклоняется визуально перед контейнером, в то время как свойство preserve-3d поворачивается внутри контейнера, разрезается им.

## Поддержка браузерами
![browser-support](https://i.pinimg.com/originals/00/9c/77/009c77be2c01c071defa783e02bf7c90.jpg)

## Примечание
Использованные источники
* [Справочник html5book](https://html5book.ru/3d-transform/)
* [Справочник basicweb](https://basicweb.ru/css/css_pr_transform-style.php)