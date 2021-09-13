Для простых объектов доступны следующие методы:
```javascript
Object.keys(obj); // возвращает массив ключей.
Object.values(obj); // возвращает массив значений.
Object.entries(obj); // возвращает массив пар [ключ, значение].
```
**Обратите внимание!** Мы должны вызвать `Object.keys(obj)`, а не `obj.keys()`.

Например:
```javascript
let user = {
  name: "John",
  age: 30
};

Object.keys(user); // ["name", "age"]
Object.values(user); // ["John", 30]
Object.entries(user); // [ ["name","John"], ["age",30] ]
```
Вот пример использования `Object.values(obj)` ​​для перебора значений свойств в цикле:
```javascript
let user = {
  name: "John",
  age: 30
};

// перебор значений
for (let value of Object.values(user)) {
  alert(value); // John, затем 30
}
```
### Трансформации объекта
У объектов нет множества методов, которые есть в массивах, например `map`, `filter` и других. Если мы хотели бы их применить, то можно использовать `Object.entries(obj)` с последующим вызовом `Object.fromEntries`.
Например, у нас есть объект с ценами, и мы хотели бы их удвоить:
```javascript
let prices = {
  banana: 1,
  orange: 2,
  meat: 4,
};

let doublePrices = Object.fromEntries(Object.entries(prices).map(([key, value]) => [key, value * 2])); 
// преобразовать в массив, затем map, затем fromEntries обратно объект

alert(doublePrices.meat); // 8
```
1. Вызов `Object.entries(obj)` возвращает массив пар ключ/значение для `obj`.

2. На нём вызываем методы массива, например, `map`.

3. Используем `Object.fromEntries(array)` на результате, чтобы преобразовать его обратно в объект.

Это может выглядеть сложным на первый взгляд, но становится лёгким для понимания после нескольких раз использования.
