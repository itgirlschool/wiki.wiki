# Введение
Свойство `clip-path` создает область обрезки, в которой содержимое внутри нее видно, а содержимое за ее пределами невидимо. Вот простой пример `clip-path` по кругу.

<pre><code>.card {
  background-color: #77cce9;
  clip-path: circle(80px at 50% 50%);
}</code></pre>

![cp1](https://ishadeed.com/assets/clip-path/intro.png)

При применении контура обрезки видимой областью будет только синий круг. Все, что находится за пределами круга, невидимо.

# Система координат

Стоит упомянуть, как работает система координат. Начало координат находится в верхнем левом углу, ось x направлена вправо, а ось y направлена вниз.

![cp2](https://ishadeed.com/assets/clip-path/intro-2.png)

Имея это в виду, давайте рассмотрим простой пример, чтобы увидеть, как обрезается элемент. В приведенном примере обрезанная область представляет собой круг размером 100 пикселей, а ее центр расположен на отметке 0,0 (вверху слева).

![cp3](https://ishadeed.com/assets/clip-path/intro-3.png)

Обратите внимание, что пользователю видна только выделенная темно-голубым цветом область. Остальная часть круга обрезана. Вопрос в том, как мы можем сделать полный круг видимым? Что ж, нам нужно изменить точки на осях x и y.

![cp4](https://ishadeed.com/assets/clip-path/intro-4.png)

Центр круга расположен на расстоянии 100 пикселей слева и 100 пикселей сверху. 

Теперь, когда вы понимаете, как работает система координат, я объясню возможные значения свойства clip-path.

# Значения `clip-path`
## Inset
Значение inset определяет прямоугольник вставки. Мы можем управлять четырьмя краями точно так же, как мы имеем дело с полями или отступами. В следующем примере карта имеет inset размером 20 пикселей со всех краев (сверху, справа, снизу и слева).

<pre><code>.card {
  clip-path: inset(20px);
}</code></pre>

![cp5](https://ishadeed.com/assets/clip-path/inset-1.png)

Если вам нужно подправить вставку с одного из краев, вы можете это сделать. Вот еще один пример:

<pre><code>.card {
  clip-path: inset(20px 20px 50px 20px);
}</code></pre>

![cp6](https://ishadeed.com/assets/clip-path/inset-2.png)

Вопрос в том, можем ли мы сделать закругленную вставку? Да! Это возможно благодаря ключевому слову round. Добавление ключевого слова `round` <"радиус границы"> может привести к округлению углов.

<pre><code>.card {
  clip-path: inset(20px 20px 50px round 15px);
}</code></pre>

![cp7](https://ishadeed.com/assets/clip-path/inset-3.png)

Не только это, но мы можем настроить радиус для каждой стороны отдельно. Вот пример с нулевым радиусом для верхнего правого и нижнего левого углов.

<pre><code>.card {
  clip-path: inset(20px 20px 50px round 15px 0);
}</code></pre>

![cp8](https://ishadeed.com/assets/clip-path/inset-4.png)

## Circle
Чтобы использовать значение `circle()`, нам нужен радиус и его положение. Вот пример:

<pre><code>.card {
  clip-path: circle(80px at 50% 50%);
}</code></pre>

Радиус окружности составляет 80 пикселей, и она расположена на 50% по оси x и на 50% по оси y.

## Ellipse
С помощью ellipse() мы можем задать ширину и высоту для создания обрезки овальной формы.

<pre><code>.card {
  clip-path: ellipse(100px 80px at center);
}</code></pre>

![cp8](https://ishadeed.com/assets/clip-path/ellipse-1.png)

## Polygon
Для меня значение polygon() является наиболее интересным. У нас есть возможность управлять несколькими различными наборами значений по осям x и y.

<pre><code>.card {
  clip-path: polygon(x y, x y, x y, x y);
}</code></pre>

Вот пример, в котором используется функция polygon() для обрезки прямоугольника. Обратите внимание, как я сопоставил каждый набор точек с его координатами на осях.

<pre><code>.card {
  clip-path: polygon(5% 5%, 95% 5%, 95% 95%, 5% 95%);
}</code></pre>

![cp9](https://ishadeed.com/assets/clip-path/polygon-1.png)

Мы также можем рисовать сложные фигуры с несколькими точками, используя значение polygon().

## Path
Значение path() позволяет нам использовать путь SVG для обрезки определенной области. На данный момент поддержка браузера является непоследовательной. Чтобы заставить его работать в разных браузерах, нам нужно использовать встроенный SVG, а затем использовать url() в качестве значения для пути к клипу.
В CSS нам нужно добавить путь, используя значение url().

<pre><code>.card {
  clip-path: url("#triangle");
}</code></pre>

![cp10](https://ishadeed.com/assets/clip-path/path-1.png)


# Примеры использования
## Эффект наклона
Часто применяется на сайтах для создания интересного дизайна.

![cp11](https://ishadeed.com/assets/clip-path/use-case-1.png)

Такого эффекта можно достичь с помощью значения polygon().

<pre><code>.section {
  clip-path: polygon(0 0, 100% 0, 100% 80%, 0 100%);
}</code></pre>

В некоторых случаях может быть неудобно настраивать 8 чисел для значения полигона. По этой причине у меня есть для вас небольшая хитрость, которая заключается в том, чтобы при создании нужной нам фигуры использовать возможности браузера. Во-первых, нам нужно добавить следующее: 

<pre><code>.section {
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
}</code></pre>

Далее в консоли разработчика с помощью маленького элемента полигона можно настроить наклон прямо в браузере. 

![cp12](https://ishadeed.com/assets/clip-path/use-case-1-1.png)

## Появление элемента при прокрутке
Это можно настроить с помощью значения inset().

![cp13](https://ishadeed.com/assets/clip-path/how-inset-works.png)

Обратите внимание, как голубой прямоугольник может быть полностью невидимым, если применить inset(50%). Да, значение, которое делает его невидимым, составляет 50%, потому что мы применяем вставку с четырех сторон. Другими словами, вставка наносится от края к центру прямоугольника

На рисунке ниже inset используется для отображения изображений во время прокрутки пользователем.

![cp14](https://ishadeed.com/assets/clip-path/use-case-2.png)

Приведенный ниже код javascript добавляет класс is-visible к каждому изображению, находящемуся в окне просмотра. При этом мы можем показать изображение с помощью прокрутки.

<pre><code>const images = document.querySelectorAll("img");

function check(entries) {
  entries.map((entry) => {
    if (entry.isIntersecting) {
      entry.target.classList.add("is-visible");
      observer.unobserve(entry.target);
    }
  });
}

const observer = new IntersectionObserver(check);
images.forEach((image) => observer.observe(image));</code></pre>

<pre><code>img {
  clip-path: inset(50%);
  transition: 1.2s ease-in;
}

img.is-visible {
  clip-path: inset(0);
}</code></pre>

[Demo](https://codepen.io/shadeed/pen/mdrvKEz)

Также мы можем контролировать направление перехода раскрытия. Для этого нам нужно использовать только одно значение с четырех сторон. Например, если мы хотим перейти сверху вниз, нижнее значение должно быть изменено со 100% на 0. Вот наглядное изображение, которое объясняет это.

![cp15](https://ishadeed.com/assets/clip-path/inset-directions-1.png)

[Demo](https://codepen.io/shadeed/pen/WNGPKPM)

## Hover и анимации
Возможности создания эффектов наведения и анимации с помощью clip-path безграничны. Рассмотрим следующий пример. На элементы нужно добавить эффект наведения, который расплывается с заданной позиции. В этом случае давайте использовать значение circle().

![cp16](https://ishadeed.com/assets/clip-path/use-case-3.png)

Чтобы сделать его проще и удобнее в обслуживании, давайте использовать переменные CSS. Таким образом, мы не будем дублировать весь путь клипа. Мы изменим только необходимые переменные CSS.

 <pre><code>:root {
  --pos: left center;
  --size: 0;
}

.stats__item:before {
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: #7777e9;
  clip-path: circle(var(--size) at var(--pos));
  transition: 0.4s linear;
}

.stats__item:hover:before {
  --size: 300px;
}</code></pre>

[Demo](https://codepen.io/shadeed/pen/WNGPKPM)

Также можно сделать эффект ряби. 

![cp17](https://ishadeed.com/assets/clip-path/use-case-4.png)

<pre><code>.button {
  position: relative;
}

.button span {
  position: relative;
  z-index: 1;
}

.button:before {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: #fff;
  opacity: 0.1;
  clip-path: circle(0 at center);
  transition: 0.3s ease-out;
}

.button:hover:before {
  clip-path: circle(100px at center);
}</code></pre>

[Demo](https://codepen.io/shadeed/pen/LYRaNwg)

## Примечание
Использованные источники

[Статья ishadeed](https://ishadeed.com/article/clip-path/)