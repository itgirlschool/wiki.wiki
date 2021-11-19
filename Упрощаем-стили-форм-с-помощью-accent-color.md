# Введение
Свойство CSS `accent-color` позволяет быстро и легко отобразить цвета нашего бренда для определенных входных данных формы. В этой статье мы рассмотрим, что он делает и как использовать его вместе с цветовой схемой для простых и доступных флажков и переключателей, и представим, как мы могли бы использовать его в будущем.

![ar1](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_2000/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/670a7ef5-7695-42fb-b7dd-eca523c5020b/1-simplifying-form-styles-accent-color.jpg)

## Стилизация форм
В каждом браузере списки с переключателями оформлены по-разному из-за таблиц стилей браузера по умолчанию. Ниже в качестве примера приведены Chrome и Safari.

![ar2](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_2000/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/a25eeddc-f485-44e4-b4db-fa0d259915f3/2-simplifying-form-styles-accent-color.jpg)

Исторически не существовало никакого реального способа стилизовать эти входные данные. Вместо этого многие веб-разработчики прибегают к хорошо известному способу, который включает в себя визуальное (но доступное) скрытие, а затем стилизацию псевдоэлемента на этикетке. (Все это относится и к переключателям.)

<pre><code>input[type="checkbox"] {
  opacity: 0;
  width: 0;
  height: 0;
}

label {
  display: flex;
  align-items: center;
}

label::before {
  content: '';
  width: 1em;
  height: 1em;
  padding: 0.2em;
  border: 2px solid;
  margin-right: 0.5em;
  display: flex;
  justify-content: center;
  align-items: center;
}

input:checked + label::before {
  content: '✓';
  background-color: lime;
  border: 2px solid lime;
}</code></pre>

![ar3](https://i.pinimg.com/originals/6b/9b/5f/6b9b5f68d44d943b353c2bd585f4d8ad.jpg)

В ModernCSS есть подробное руководство по реализации пользовательских флажков и переключателей с использованием такой техники.

Этот метод работает в кроссбраузерном режиме и все равно будет необходим, если флажки должны быть полностью настраиваемыми (с анимацией и т.д.). Но во многих случаях нам не нужен никакой причудливый стиль — нам просто нужно уметь наносить фирменный цвет и двигаться дальше. Разве не было бы здорово избавиться от всего этого неуклюжего CSS?

## Простота использования
Для простейшего варианта использования мы можем установить свойство accent-color в корневом элементе и применить его везде на нашей веб-странице:

<pre><code>:root {
  accent-color: rgba(250, 15, 117);
}</code></pre>

Это применяет выбранный цвет к флажкам, переключателям, радиокнопкам и прогресс барам.

![ar4](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/a05ed1bd-3b32-47b6-bc18-2496172f807e/3-simplifying-form-styles-accent-color.jpg)

## Доступность
Довольно интересная функция заключается в том, что браузер автоматически определит лучший цвет для галочки, чтобы обеспечить достаточный цветовой контраст, используя свои собственные внутренние алгоритмы. Это означает, что не требуется никакого дополнительного оформления кода, чтобы наши флажки были максимально доступны.

В следующей демонстрации мы применяем два разных акцентных цвета. Если вы посмотрите это в Chrome, вы увидите, что галочка слева белая, а справа черная. Браузеры используют для этого разные алгоритмы, поэтому в Chrome и Firefox вы можете получить разные результаты.

<pre><code>body {
	font-family: "Open Sans", sans-serif;
	accent-color: lime;
	min-height: 100vh;
	display: grid;
	place-items: center;
}

form:nth-child(2n) {
	accent-color: blue;
}</code></pre>

![ar5](https://i.pinimg.com/originals/73/65/d8/7365d85d09c7946e16b05060f9460aa5.jpg)

## Пользовательские значения
Если мы хотим применить тот же цвет к другим элементам пользовательского интерфейса, мы можем использовать собственное значение. Мы можем установить наш цвет в качестве настраиваемого свойства для корневого элемента, а затем применить его (например) к заголовкам или другим элементам формы:

<pre><code>:root {
  --brand: rgba(250, 15, 117);
  accent-color: var(--brand);
}</code></pre>

![ar6](https://i.pinimg.com/originals/8e/d5/dd/8ed5dda5d0afd3ba3de8a5dfc4486f26.jpg)

Мы даже можем создать несколько забавных эффектов. Ниже мы назначаем каждой группе флажков настраиваемое свойство, соответствующее индексу элемента (--i), используя атрибут style в HTML(, например `<div class="form__group" style="--i: 2">`). Затем мы используем его в нашем CSS для вычисления значения оттенка в цветовой функции HSL для определения цвета акцента. Радужные флажки!

<pre><code>.form__group {
  --hue: calc(var(--i) * 30deg + 150deg);
  
  display: flex;
  align-items: center;
  accent-color: hsl(var(--hue, 0), 80%, 50%);
/*  color: hsl(var(--hue, 0), 70%, 50%); */
}</code></pre>

![ar7](https://i.pinimg.com/originals/9f/c7/fa/9fc7fa9b4f551b8e9b82b2b6414fd9bb.jpg)

## Другие элементы форм
К сожалению, `accent-color` не применяется к другим элементам, которые мы могли бы ожидать, например, к выпадающим спискам. Возможно, мы захотим применить выбранный нами цвет к уже стилизуемым элементам формы, таким как кнопки и текстовые вводы. Пользовательское значение здесь полезно, так как мы можем применить его к границе наших текстовых вводов и к фону кнопок, например:

![ar8](https://i.pinimg.com/originals/8e/d5/dd/8ed5dda5d0afd3ba3de8a5dfc4486f26.jpg)

Документация Web.dev по акцентному цвету включает этот удобный фрагмент от Адама Аргайла для стилизации других элементов, не относящихся исключительно к формам, включая маркеры списка, выделение текста и фокусу:

<pre><code>html { 
  --brand: hotpink;
  scrollbar-color: hotpink Canvas;
}

:root { accent-color: var(--brand); }
:focus-visible { outline-color: var(--brand); }
::selection { background-color: var(--brand); }
::marker { color: var(--brand); }

:is(
  ::-webkit-calendar-picker-indicator,
  ::-webkit-clear-button,
  ::-webkit-inner-spin-button, 
  ::-webkit-outer-spin-button
) {
  color: var(--brand);
}</code></pre>

> Будет дополнено...
> <pre><code></code></pre>
> ![]()

## Примечание
Использованные источники

[Статья smashingmagazine](https://www.smashingmagazine.com/2021/09/simplifying-form-styles-accent-color/)