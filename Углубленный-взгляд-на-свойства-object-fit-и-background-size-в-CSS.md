# Введение
Мы не всегда можем загружать изображения подходящего размера для элемента HTML. Если мы используем `width `и `height`, которые не пропорциональны соотношению сторон изображения, изображение может быть либо сжатым, либо растянутым. Это выглядит некрасиво, что можно решить либо с помощью `object-fit` для элемента img, либо с помощью background-size.

Во-первых, давайте определим проблему. Рассмотрим следующий рисунок:
![ob1](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/fb4530e2-8132-4b2c-8571-5c17403b691c/1-object-fit-vs-css-background-size.jpg)

В данном случае красивая фотография сжимается при использовании в карточке.

**Почему это происходит?**

Изображение имеет определенное соотношение сторон, а браузер заполняет поле, содержащее это изображение. Если соотношение сторон изображения отличается от указанных для него ширины и высоты, то результатом будет либо сжатое, либо растянутое изображение

![ob2](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/ce9612f8-1aaf-48a1-ab7e-8602cffa254f/2-object-fit-vs-css-background-size.jpg)

Как мы видим фотография растягивается.

# Решение
Нам не всегда нужно добавлять изображение разного размера, если соотношение сторон изображения не совпадает с шириной и высотой содержащего элемента. Прежде чем погрузиться в CSS-решения, я хочу показать вам, как мы делали это в приложениях для редактирования фотографий:

![ob3](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/2592a2fd-4af4-463c-a923-36c7400d016a/3-object-fit-vs-css-background-size.jpg)

Сначала мы центрируем изображение по вертикали, а затем закрепляем маску, которая обрезает лишнюю часть изображения, при этом сохраняя соотношение сторон изображения и предотвращает его сжатие.

# CSS `object-fit`
Свойство `object-fit` определяет, как содержимое заменяемого элемента, такого как img или видео, должно быть изменено в соответствии с его контейнером. Значение по умолчанию fill, что может привести к сжатию или растягиванию изображения.

## Возможные значения `object-fit`
* object-fit: contain
В этом случае размер изображения будет изменен в соответствии с соотношением сторон его контейнера. Если соотношение сторон изображения не соответствует формату контейнера, оно будет вложено в контейнер, так что часть его будет не заполнена.

![ob4](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/b89f31a5-2331-4e8b-83b6-1e4236ab9c3f/4-object-fit-vs-css-background-size.jpg)

* object-fit: cover
Здесь размер изображения также будет изменен в соответствии с соотношением сторон его контейнера, и если соотношение сторон изображения не совпадает с соотношением сторон контейнера, то оно будет обрезано по размеру.

![ob5](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/2014cca8-1d63-4ba4-972a-8df125d95ff1/5-object-fit-vs-css-background-size.jpg)

* object-fit: fill
Размер изображения будет изменен в соответствии с соотношением сторон его контейнера, и если соотношение сторон изображения не совпадает с соотношением сторон контейнера, оно будет либо сжато, либо растянуто. Это нам не подходит обычно.

![ob6](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/25952e19-9887-4c23-a82e-c99526abbc99/6-object-fit-vs-css-background-size.jpg)

* object-fit: none
В этом случае размер изображения вообще не будет изменен, ни растянут, ни сжат. Он работает так же, как cover, но не учитывает соотношение сторон контейнера.

![ob7](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/26496e78-d65c-4adb-a181-9f018552f3e9/7-object-fit-vs-css-background-size.jpg)

Помимо `object-fit`, у нас также есть `object-position`, которое отвечает за позиционирование изображения в его контейнере.

## Возможные значения `object-position`
Свойство object-position работает аналогично свойству background-position CSS:

![ob8](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/c59111ec-674f-40b0-9291-e33a51b5c595/8-object-fit-vs-css-background-size.jpg)

В большинстве случаев используется значение по умолчанию (т. е. "center" или "50% 50%").

Ключевые слова top и bottom также работают, когда соотношение сторон содержащего поля по вертикали больше:

![ob9](https://res.cloudinary.com/indysigner/image/fetch/f_auto,q_80/w_1600/https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/46e538d2-7f9e-464f-9859-3e8b9da4b8e7/9-object-fit-vs-css-background-size.jpg)

> background size в CSS
> Когда лучше не использовать
> Примеры использования
> <pre><code></code></pre>

## Примечание
Использованные источники

[Статья smashingmagazine](https://www.smashingmagazine.com/2021/10/object-fit-background-size-css/)