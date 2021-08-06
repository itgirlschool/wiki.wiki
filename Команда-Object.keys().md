Предположим, что вы хотите узнать, какие вообще ключи есть у объекта. Для этого в JavaScript есть удобное средство — команда Object.keys():

`let dog = {` <br>
`name: "Оладушек",`<br>
`age: 6, `<br>
`color: "белый", `<br>
`bark: "Гав тяф тяф!" `<br>
`};`<br>

`let cat = { `<br>
`name: "Гармония", `<br>
`age: 8, `<br>
`color: "черепаховый" `<br>
`};`<br>

`Object.keys(dog); // ["name", "age", "color", "bark"]`

`Object.keys(cat); // ["name", "age", "color"]`

`Object.keys(anyObject)` возвращает массив, содержащий все ключи объекта anyObject.