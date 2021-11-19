Объект NodeList — это коллекция узлов, возвращаемая такими методами, как Node.childNodes и document.querySelectorAll.

### Свойства

_length_ - количество элементов в NodeList.

**Методы**

_item ( idx )_

Возвращает элемент из списка по его индексу или null, если индекс выходит за границы допустимого диапазона. Может быть использован как альтернатива nodeList[idx], возвращающему undefined при недопустимом idx.

_entries()_

Возвращает iterator, позволяя перебрать все пары ключ/значение, содержащиеся в объекте.

_forEach()_

Выполняет указанную функцию один раз для каждого элемента NodeList

_keys()_

Возвращает iterator, позволяя перебрать все ключи каждой пары ключ/значение, содержащейся в объекте.

_values()_

Возвращает iterator, позволяя перебрать все значения каждой пары ключ/значение, содержащейся в объекте.

###  Описание

**Динамическая коллекция**

В определённых случаях NodeList может являться динамической коллекцией. Это означает, что любые изменения в DOM тут же отражаются на коллекции. Примером подобной коллекции является Node.childNodes:

     let parent = document.getElementById('parent');
     let child_nodes = parent.childNodes;
     console.log(child_nodes.length); // пусть равно "2"
     parent.appendChild(document.createElement('div'));
     console.log(child_nodes.length); // выведет "3"

В других случаях NodeList является статической коллекцией. Это означает, что любые изменения в DOM не отражаются на его содержании. К примеру, document.querySelectorAll возвращает статический NodeList.

Данное деление необходимо иметь в виду при выборе способа обхода элементов NodeList, а также сохранении длины списка в переменную.

### Отличия NodeList от Array

NodeList используется подобно массивам, и потому может возникнуть закономерное желание использовать в нём методы, предоставляемые Array.prototype. Однако NodeList не реализует методы, подобные таковым у Array. NodeList.prototype содержит метод item, но никак не остальные методы Array.prototype, поэтому они и не могут быть использованы с NodeLists.

### Пример

Элементы в NodeList, можно обработать следующим образом:

     for (let i = 0; i < myNodeList.length; ++i) {
       let item = myNodeList[i];  // Вызов myNodeList.item(i) необязателен в JavaScript
     }

Не следует использовать конструкции for...in или for each...in для перечисления элементов списка. Эти способы также перечислят и свойства length и item, что приведёт к логическим ошибкам в случае, если скрипт ожидает  только объекты node. Также for..in может перечислять свойства в любом порядке.

Циклы for...of корректно перечисляют все объекты внутри NodeList в браузерах, в которых поддерживается for...of (например, Firefox 13 или выше):

     let list = document.querySelectorAll( 'input[type=checkbox]' );
     for (let item of list) {
       item.checked = true;
     }

### Конвертирование NodeList в Array

Иногда удобнее работать с содержимым NodeList, используя методы Array. Ниже приведена техника преобразования NodeList к Array:

     let div_list = document.querySelectorAll('div'); // returns NodeList
     let div_array = Array.prototype.slice.call(div_list); // преобразует NodeList в Array


