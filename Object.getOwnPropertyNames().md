Метод **Object.getOwnPropertyNames()** возвращает массив со всеми свойствами (независимо от того, перечисляемые они или нет), найденными непосредственно в переданном объекте.

    const object1 = {
      a: 1,
      b: 2,
      c: 3
    };
    
    console.log(Object.getOwnPropertyNames(object1));
    // Вывод в консаоль: Array ["a", "b", "c"]

## Описание

Метод Object.getOwnPropertyNames возвращает массив строк, соответствующих перечисляемым и неперечисляемым свойствам, найденным непосредственно в объекте `obj`. Порядок перечисляемых свойств в массиве соответствует порядку при обходе объекта циклом `for...in` (или при возврате методом `Object.keys[Object.keys()](https://github.com/itgirlschool/wiki/wiki/%D0%9A%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D0%B0-Object.keys())`). Порядок неперечисляемых свойств в массиве, а также их местоположение среди перечисляемых свойств не определены.

## Пример использования

    var arr = ['a', 'b', 'c'];
    console.log(Object.getOwnPropertyNames(arr).sort()); // выведет '0,1,2,length'

    // Массивоподобный объект
    var obj = { 0: 'a', 1: 'b', 2: 'c' };
    console.log(Object.getOwnPropertyNames(obj).sort()); // выведет '0,1,2'
    
    // Печать имён и значений свойств с помощью Array.forEach
    Object.getOwnPropertyNames(obj).forEach(function(val, idx, array) {
      console.log(val + ' -> ' + obj[val]);
    });
    // выведет 
    // 0 -> a
    // 1 -> b
    // 2 -> c

    // Не перечисляемое свойство
    var my_obj = Object.create({}, {
      getFoo: {
        value: function() { return this.foo; },
        enumerable: false
      }
    });
    my_obj.foo = 1;
    
    console.log(Object.getOwnPropertyNames(my_obj).sort()); // выведет 'foo,getFoo'