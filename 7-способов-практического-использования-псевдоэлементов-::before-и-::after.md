# Описание 
CSS псевдоэлементы ::before и ::after  позволяют вставлять косметические элементы до и после элемента, что позволяет показывать на веб-странице что-то, чего может не быть в содержимом HTML.

# Стилизация сломанных изображений
Когда пользователь посещает ваш веб-сайт, его подключение к Интернету (или фактор, не зависящий от вас) может помешать загрузке ваших изображений, и в результате браузер отображает значок поврежденного изображения и альтернативный текст изображения (если он действительно есть).

Как насчет того, чтобы вместо этого показать пользовательский placeholder с помощью ::before и ::after с небольшим позиционированием CSS?
Во-первых, нам нужно использовать относительное позиционирование элемента изображения. Мы собираемся немного использовать абсолютное позиционирование одного из псевдоэлементов, поэтому это относительное положение гарантирует, что псевдоэлемент расположен в содержимом элемента изображения, а не полностью выпадает из потока документов.

<pre><code>img {
  display: block; 
  position: relative;
  width: 100%
}</code></pre>

Далее давайте создадим область сломанного изображения, используя псевдоэлемент изображения ::before. Для начала мы сделаем это со светло-серым фоном и немного более темной рамкой.

<pre><code>img::before {
  background-color: hsl(0, 0%, 93.3%);
  border: 1px dashed hsl(0, 0%, 66.7%);
/**/
}</code></pre>

![ba3](https://i.pinimg.com/originals/9a/dd/16/9add168c2a8732ff0871b5de3fbe1386.jpg)

Стиль применяется к верхнему левому углу сломанного изображения. Теперь мы можем сделать его элементом блока (display: block)и придать ему высоту, которая заполняет все доступное пространство.

<pre><code>img::before {
/**/
  display: block;
  height: 100%;
/**/
}</code></pre>


Мы можем еще немного усовершенствовать стиль. Например, давайте сделаем закругление углов рамки. Мы также должны дать альтернативному тексту немного пространство, предоставив псевдоэлементу полную ширину и абсолютное позиционирование для лучшего контроля размещения вещей там, где мы хотим.

<pre><code>img::before {
/**/
  border-radius: 4px;
  content: "";
  position: absolute;
  width: 100%;
}</code></pre>

![ba4](https://i.pinimg.com/originals/d4/10/bc/d410bc9707f59924f1ed1756c8496a68.jpg)


Сейчас текст пропал, потому что в содержимом установлена пустая строка и она занимает все пространство, включая фактический альтернативный текст. Он там, мы просто не можем его видеть. Мы можем увидеть его, если отобразим альтернативный текст с помощью псевдоэлемента ::after. Свойство content фактически способно отображать текст атрибута alt изображения с помощью функции attr():

<pre><code>img::after {
  content: attr(alt);
  font-weight: bold;
  position: absolute;
  height: 100%;
  left: 0px;
  text-align: center;
  top: 1px;
  width: 100%;
}</code></pre>

![ba5](https://i.pinimg.com/originals/c0/1d/49/c01d49ed5e5d4854077cc3bb54fbc07a.jpg)

Из-за особенностей Firefox необходимо исправить наложение текста. 

<pre><code>img[alt] {
  text-align: center;
  font-weight: bold;
  color: hsl(0, 0%, 60%);
}</code></pre>

# Стилизация блок-цитаты
Блок-цитаты предоставляют действительно отличную возможность разбить стену текста чем-то визуально интересным. Как мы видели в последнем примере, мы можем использовать свойство content для отображения сгенерированного контента и применять другие свойства для его оформления. Давайте поставим большие кавычки в начале и конце блок-цитаты. Сначала немного изменим дизайн самой цитаты.

<pre><code>blockquote {
  padding: 50px 90px;
  width: 30em;  
  font-style: italic;
  line-height: 1.618;
  font-size: 1.2em;
  position: relative;
  border: 1px solid ;
  border-radius:40px;
}</code></pre>

Обратите внимание на положение: относительно там, потому что это важно для позиционирования цитат. Теперь поставим кавычки с помощью уже известных нам псевдоэлементов. 
<pre><code>blockquote::before {
  content: open-quote;
  top: 0;
  left: 0;
}

blockquote::after {
  content: close-quote;
  bottom: 0;
  right: 0;
}</code></pre>

И добавим немного стилизации

<pre><code>blockquote::before,
blockquote::after {
  margin: 10px;
  background-color: #7FFFD4;
  display: block;
  width: 60px;
  height: 60px;
  line-height: 1.618;
  font-size: 3em;
  border-radius: 100%;
  text-align: center;
  position: absolute;
}</code></pre>

![ba2](https://i.pinimg.com/originals/49/1b/10/491b1050ea76a9044c1ba44851a7e299.jpg)

# Стилизация иконок для списка
Списки `<ol>` и `<ul>` имеют стилизацию по умолчанию, но с помощью псевдоэлемента ::before его можно переписать. Например подставить эмодзи.
<pre><code>.name-list {
  list-style: none;
}

.name-list li {
  font-size: 2em;
}
.name-list li::before {
  content: "😊";
  margin-right: 15px;
  font-size: 20px;
}</code></pre>

![ba1](https://i.pinimg.com/564x/f0/b0/c2/f0b0c2803a63f9846a84244d0afff60c.jpg)

> Хотя это здорово и все такое, стоит отметить, что мы могли бы использовать псевдоэлемент ::marker, который разработан специально для стилизации маркеров списка и, вероятно, в долгосрочной перспективе это лучший способ.

# Стилизация анимированного переключателя
Один из самых изящных приемов стилизации форм - это создание переключателя из стандартного флажка HTML.
<pre><code>.container {
  background: #212221;
  background: linear-gradient(to right, #FA8072, #7FFFD4);
  border-radius: 50px;
  height: 40px;
  position: relative;
  width: 75px;    
}</code></pre>

![ba7](https://i.pinimg.com/originals/f4/17/dd/f417dd31cf65115fbdc97b5d4be89c4c.jpg)

Мы собираемся «скрыть» внешний вид флажка по умолчанию, чтобы он занимал все пространство. Мы делаем это следующим образом:
- меняем положение на абсолютное,
- установим видимость на none, 
- установим ширину и высоту на 100%.

<pre><code>input {
  -webkit-appearance: none; /* Safari */
  cursor: pointer; 
  height: 100%;
  position: absolute;
  width: 100%;
}</code></pre>

![ba8](https://i.pinimg.com/originals/1e/10/4f/1e104fd73f93f537855fcc3f35fb14dc.jpg)

Затем с помощью псевдоэлемента before приводим в нужный нам вид. 

<pre><code>input::before {
  background: #fff;
  border-radius: 50px;
  content: "";
  height: 70%;
  position: absolute;
  top: 50%;
  transform: translate(2px, -60%); /* Move styling to the center of the element */
  width: 85%;
}</code></pre>

Кнопку переключения мы делаем с помощью after. При этом она также имеет градиент и перемещается в центр input с помощью transform.

<pre><code>input::after {
  background: linear-gradient(to right, #7FFFD4, #6A5ACD);
  border-radius: 50px;
  content: "";
  height: 25px;
  opacity: 0.6;
  position: absolute;
  top: 50%;
  transform: translate(2px, -60%);
  transition: all .4s;
  width: 25px;
}</code></pre>

![ba9](https://i.pinimg.com/originals/28/b2/fc/28b2fc1e8aaf9a9c5a263138c33d16f9.jpg)

Оставить код в таком состоянии мы не можем, потому что кнопка не срабатывает. Поэтому для состояния checked добавим передвижение с помощью transform.

<pre><code>input:checked::after {
  opacity: 1;
  transform: translate(160%, -60%);
}</code></pre>

![ba10](https://i.pinimg.com/originals/39/cd/b0/39cdb09577bc944ab173d9a9947e77b3.jpg)

# Создание градиентных рамок
Мы можем украсить изображения рамками, чтобы они выделялись или лучше вписывались в дизайн с помощью градиента.

<pre><code>figure {
  margin: 0;
  padding: 10px;
}

img {
  width: 100%;
  display: block;
}

.gradient-border {
  width: 50%;
  position: relative;
  margin: 0 auto;
}

.gradient-border::before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  background-image: linear-gradient(#FA8072, #7FFFD4);
}</code></pre>

![ba11](https://i.pinimg.com/originals/9b/1a/b4/9b1ab4c00d757cc7f225ef784607f704.jpg)

Основная идея - создать градиент по изображению и использовать свойство CSS z-index с отрицательным значением. Отрицательное значение вытягивает градиент под изображением в порядке наложения. Это означает, что изображение всегда отображается сверху, если градиент имеет отрицательный z-индекс.

# Наложение градиента
Похожим способом можно сделать градиент поверх изображения, чтобы добавить изображению текстуры и глубины. Или, возможно, его можно использовать для осветления или затемнения изображения, если поверх него есть текст, который требует дополнительного контраста для удобства чтения.
Добавляем тегу figure, который содержит изображение, градиент с помощью псевдоэлемента before.
<pre><code>.container {
  margin: 0 auto;
  position: relative;
  width: 70%;
}

figure {
  width: 100%;
}

figure img {
  display: block;
  height: 100%;
  object-fit: cover;
  width: 100%;
}

figure::before {
  background-image: linear-gradient(to top right, #1a1a1a, transparent);
  content: "";
  height: 100%;
  position: absolute;
  width: 100%;
}
figcaption {
  margin: 0;
  font-weight: bold;
  font-size: 3em;
  position: absolute;
  bottom: 0.7em;
  color: #ffffff;
}</code></pre>

![ba12](https://i.pinimg.com/originals/a9/57/c9/a957c9c439f3c40ed272bdc89b700661.jpg)

Здесь нет z-index, потому что градиент можно накладывать поверх изображения. Мы также добавили прозрачность в фоновый градиент, чтобы изображение было видно сквозь градиент.

# Стилизация радиокнопок
Большинство, если не все, из нас пытаются настроить стили HTML-переключателей по умолчанию, и это обычно достигается с помощью :: before и :: after, как мы делали с флажком ранее.
Для начала надо задать базовые стили для того, чтобы поставить кнопки в примере в центр, стилизовать форму и две input кнопки.
<pre><code>.flex-center {
  align-items: center;
  display: flex;
  justify-content: center;
}

.form {
  background: #ccc;
  height: 100vh;
  width: 100%;
}

.form-row {
  background: #fff;
  border-radius: 50px;
  height: 40px;
  margin: 10px;
  overflow: hidden;
  position: relative;
  width: 150px;
}</code></pre>

Теперь убираем стандартную детализацию.

<pre><code>.form-input {
  -webkit-appearance: none; /* Safari */
  appearance: none;
}</code></pre>

Далее с помощью before регулируем цвет фона кнопки.

<pre><code>.form-input::before {
  content: '';
  cursor: pointer;
  height: 100%;
  left: 0;
  position: absolute;
  top: 0;
  width: 100%;
}

.form-input:checked::before {
  background: #FFD700;
}</code></pre>

Нам все еще нужно сгладить некоторые вещи, используя :: after. В частности, когда переключатель установлен, мы хотим изменить цвет круглого кольца на белый, потому что в его текущем состоянии кольца синие.

<pre><code>.form-input::after {
  content: '';
  cursor: pointer;
  height: 15px;
  border-radius: 50px;
  border: 4px solid #21209c;
  left: 10%;
  position: absolute;
  top: 50%;
  transform: translate(0, -50%);
  width: 15px;
}

.form-input:checked::after {
  border: 4px solid #ffffff;
}</code></pre>

Изменим метку формы напрямую, чтобы добавить цвет, и когда поле ввода формы отмечено, мы меняем этот цвет на что-то видимое.

<pre><code>.form-label {
  color: #21209c;
  font-size: 1.1rem;
  margin-left: 10px;
  z-index: 1;
  /*position: absolute; альтернативное решение*/
}

.form-input:checked ~ .form-label {
  color: #000000;
}</code></pre>

![ba13](https://i.pinimg.com/originals/39/aa/0e/39aa0e4a5468094dd2037f85d5ace9d4.jpg)

## Примечание
Использованные источники

[Статья css-tricks](https://css-tricks.com/7-practical-uses-for-the-before-and-after-pseudo-elements-in-css/)
