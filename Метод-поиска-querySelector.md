**querySelector** - это метод поиска элементов, который вернет первый элемент (Element) документа, который соответствует указанному селектору CSS. Если совпадений не найдено, вернет null.
### Поиск по id элемента
Например, мы хотим вывести в консоль элемент с id=”age-table”
Мы бы написали:

`console.log (document.getElementById ("age-table"))`

С помощью querySelector мы это сделаем так:

`console.log (document.querySelector ('#age-table'))`

### Поиск по тегу

Из предыдущей таблицы с id = age-table  мы хотим найти все элементы с тегом label

`console.log (ageTable.getElementsByTagName ('label'))`

С помощью querySelector мы это сделаем так:

`console.log (document.querySelectorAll ("#age-table label"))`

Так как элементов несколько, то мы используем querySelectorAll, то есть ищем все элементы с таким тегом.
Если нам нужен только первый элемент из этой группы, то мы можем указать номер этого элемента.

`console.log (document.querySelectorAll ("#age-table label")[0])` 

### Поиск по  классу

`console.log (document.getElementsByClassName ('add'))`

С помощью querySelector мы это сделаем так:

`console.log (document.querySelectorAll ('.add'))`


