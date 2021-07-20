CSS псевдоэлемент `::placeholder` представляет собой текст в `<input>` или `<textarea>` элементах.

`<input type="text" placeholder="Введите Ваше Имя">`

**Note** : В большинстве браузеров по умолчанию `::placeholder` выглядит как полупрозрачный или светло-серый текст. Для изменения стиля можно использовать только те CSS свойства, которые разрешены в псевдоэлементе `::first-line`.

* Все свойства, связанные с шрифтами: font-style, font-variant, font-weight, font-size и font-family.

* Все свойства, связанные с фоном: background-color, background-image, background-position, background-size,  background-attachment.

* Свойство color.

* word-spacing, letter-spacing, text-decoration, text-transform и line-height, text-shadow.



![styling placeholder](https://samanthaming.gumlet.io/tidbits/57-styling-css-placeholder.jpg.gz)



Важно обеспечить достаточный цветовой контраст между `placeholder` и фоном, чтобы люди со слабым зрением могли его прочитать, но при этом должна быть достаточная разница между введённым текстом и текстом `placeholder`, чтобы пользователь не путал их.