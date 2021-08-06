# isFinite()

Глобальная isFinite() функция определяет, является ли переданное значение конечным числом. Если необходимо, параметр сначала преобразуется в число.

     function div(x) {
       if (isFinite(1000 / x)) {
         return 'Number is NOT Infinity.';
       }
       return 'Number is Infinity!';
     }
     
     console.log(div(0));
     // expected output: "Number is Infinity!""
     
     console.log(div(1));
     // expected output: "Number is NOT Infinity."

## Синтаксис

`isFinite(testValue)`

### Параметры
`testValue`
Аргумент для проверки, является ли он конечным числом.

## Описание
`isFinite` это функция верхнего уровня и она не связана ни с одним объектом.

Вы можете использовать эту функцию там, где требуется определить, является ли аргумент конечным числом. Функция `isFinite` исследует число в своём параметре. Если аргумент является `NaN`, положительной или отрицательной бесконечностью, метод вернёт `false`; иначе возвращается `true`.

## Примеры

     isFinite(Infinity);  // false
     isFinite(NaN);       // false
     isFinite(-Infinity); // false
     
     isFinite(0);         // true
     isFinite(2e64);      // true
     
     
     isFinite("0");       // true, но было бы false если использовать
                          // более надёжный вариант Number.isFinite("0")

### Пример кода, использующего эту функцию:

     function sumInput() {
       let numbers = [];
       while (true) {
         let value = prompt("Введите число", 0);
              // Прекращаем ввод?
         if (value === "" || value === null || !isFinite(value)) break;
         numbers.push(+value);
       }
       let sum = 0;
       for (let number of numbers) {
         sum += number;
       }
       return sum;
     }
     alert( sumInput() );

