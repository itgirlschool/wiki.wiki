# CSS форма - Круг
## Описание
CSS Shapes позволяет создавать интересные и уникальные макеты, определяя геометрические фигуры, изображения и градиенты, вокруг которых может обтекать текстовое содержимое.

## Синтаксис
Применив к свойству shape-outside значения функции circle(), мы можем продемонстрировать, как текст может обтекать по кругу. 

_Примечание_. Чтобы применить свойство shape-outside к элементу, этот элемент должен быть плавающим и иметь определенные высоту и ширину. 

## Пример
Пропишем в HTML div с классом circle и несколько абзацев с текстом. В CSS класс circle смещаем с помощью float влево, присваиваем ему значение height и width и устанавливаем для shape-outside значение circle().
<pre><code>.circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle();
}</code> </pre>
### Результат в браузере
![css-shape-circle-1](https://i.pinimg.com/originals/b6/c7/29/b6c7293797a186cb297581f09dfbf9b3.jpg)

Сейчас текст обтекает фигуру круга, но мы не видим никакой фигуры. Если навести курсор на элемент в инструментах разработчика, то тогда мы увидим саму фигуру.

![css-shape-circle-2](https://i.pinimg.com/originals/7b/f0/d2/7bf0d230193e6ff27d1c22f2d92f9f7c.jpg)

Если мы хотим отобразить фигуру, нам нужно использовать свойство clip-path. 

_Примечание._ clip-path принимает большинство значений, которые принимаются свойством shape-outside, поэтому мы можем задать для него circle().

<pre><code>  .circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle();
  clip-path: circle();
  background: linear-gradient(to top right, #6a5acd, #7fffd4);
}
</code></pre>

### Результат в браузере
![css-shape-circle-3](https://i.pinimg.com/originals/b7/17/73/b717735b3ecbade5dad34fee772d992c.jpg)

Сейчас радиус circle() по умолчанию это 50% или 100px. Кроме того, сейчас форма прилипает к тексту. Это можно изменить, задав другое значение радиуса (например, 25%) и добавить свойство shape-margin, чтобы добавить отступ от фигуры.
<pre><code>.circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle(25%);
  clip-path: circle(25%); 
  shape-margin:20px;
  background: linear-gradient(to top right, #6a5acd, #7fffd4);
}
</code></pre>

### Результат в браузере
![css-shape-circle-4](https://i.pinimg.com/originals/82/19/94/8219942c04dce8461d12bb092de5315f.jpg)

Кроме того, можно изменить положение фигуры.

Сейчас положение по умолчанию — центр круга, поэтому circle() можно явно определить, как circle(50% at 50% 50%) или circle(100px at 100px 100px), где два значения являются позициями по горизонтали и по вертикали.

Отобразим положение по горизонтали:

<pre><code>.circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle(50% at 0 50%);
  clip-path: circle(50% at 0 50%);
  shape-margin:20px;
  background: linear-gradient(to top right, #6a5acd, #7fffd4);
}
</code></pre>

### Результат в браузере
![css-shape-circle-5](https://i.pinimg.com/originals/e2/9f/1e/e29f1e0468da87e49a1928db70a20ff3.jpg)

А теперь по вертикали:

<pre><code>.circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle(50% at 50% 0);
  clip-path: circle(50% at 50% 0);
  shape-margin:20px;
  background: linear-gradient(to top right, #6a5acd, #7fffd4);
}
</code></pre>

### Результат в браузере
![css-shape-circle-6](https://i.pinimg.com/originals/29/4d/2d/294d2d403ff64e9deba852bd9e78b4d8.jpg)

## Особенность использования
Нельзя просто задать фоновый цвет элементу следующим образом:
<pre><code>  .circle {
  float: left;
  height: 200px;
  width: 200px;
  shape-outside: circle();
  background: linear-gradient(to top right, #6a5acd, #7fffd4);
}</code></pre>

### Результат в браузере
![css-shape-circle-ex](https://i.pinimg.com/originals/32/34/62/3234622c56ec475d42fbae5c0317f8e9.jpg)

При таком написании мы видим, что форма круга не отображается правильно. Мы можем ясно видеть текст, обтекающий элемент, но сам элемент не имеет формы.

## Поддержка браузерами
![browser-support](https://i.pinimg.com/originals/4f/05/bf/4f05bffc12645eefbd9bbc6a7a576df2.jpg)

## Примечание
Использованные источники

[Справочник webformyself](https://webformyself.com/vvedenie-v-css-shapes/)

[Документация о формах w3.org](https://www.w3.org/TR/css-shapes-1/#shapes-from-box-values)