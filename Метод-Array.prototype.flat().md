# Метод Array.prototype.flat()
Метод Array.prototype.flat() позволяет работать с вложенными массивами. Он возвращает **новый массив**, в котором все элементы вложенных подмассивов были рекурсивно "подняты" на указанный уровень depth.
## Синтаксис
`let newArray = arr.flat(depth);`

_Прим._ Параметр depth необязательный, по умолчанию 1. Означает на сколько уровней вложенности уменьшается мерность исходного массива.

Если глубина вложенности неизвестна, достать вложенные массивы можно с помощью аргумента Infinity. В этом случае метод рекурсивно обходит массив и достает все вложенные элементы независимо от глубины.

## Пример кода
<pre><code>const numbers = [-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5]
 let result = []
 while (numbers.length > 6) {
 let num = numbers.splice(Math.random() * numbers.length, 1);
 result.push(num);
 }
 let result1 = result.flat();
console.log(result1);
</code></pre>
### Результат
<pre><code>console.log(result); // [Array(1), Array(1), Array(1), Array(1), Array(1)]
console.log(result1); // Массив из 5 случайных чисел, например  [-2, -4, 1, -3, -1, 4]
</code></pre>
## Возможности
Метод flat удаляет пустые слоты из массива:
<pre><code>let arr4 = [1, 2, , 4, 5];
arr4.flat(); // [1, 2, 4, 5]
</code></pre>
## Альтернативы
<pre><code>let arr1 = [1, 2, [3, 4]];
arr1.flat();
</code></pre>
* reduce
<pre><code>arr1.reduce((acc, val) => acc.concat(val), []);// [1, 2, 3, 4]
</code></pre>
* concat
<pre><code>const flatSingle = arr => [].concat(...arr);
</code></pre>
## Поддержка браузерами
![flat-browsers](https://i.pinimg.com/originals/10/c6/b2/10c6b29764c2d5c9b75e7ccebe079b57.jpg)
## Примечание
Использованные источники
* [MDN (flat)](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
* [Справочник hexlet](https://ru.hexlet.io/blog/posts/flat-i-flatmap-novye-metody-dlya-raboty-s-massivami-v-ecmascript)