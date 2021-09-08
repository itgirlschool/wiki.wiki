# Проверки matches, closest, contains 

## matches – проверка на соответствие элемента CSS селектору
matches – это метод, который проверяет соответствует элемент, для которого он вызывается указанному CSS селектору. Если соответствует, то возвращает true. В противном случае false.

Синтаксис:

`let result = element.matches(selector);`

Ранее, в «старых» браузерах данный метод имел название matchesSelector, а также поддерживался с префиксами.

Чтобы обеспечить поддержку данного метода большим количеством браузеров можно использовать следующее:

`if (!Element.prototype.matches) {`

   `Element.prototype.matches = Element.prototype.matchesSelector || Element.prototype.webkitMatchesSelector || Element.prototype.mozMatchesSelector || `
   `Element.prototype.msMatchesSelector;`

`}`

Например, выберем все элементы <li> расположенные внутри элемента с id="questions", а затем удалим из них те, которые соответствуют селектору .answered:

`// выберем все элементы <li> находящиеся в #questions`

`let questions = document.querySelectorAll('#questions > li');`

`// переберём выбранные элементы с помощью цикла for`

`for (let i = 0, len = questions.length; i < len; i++) {`

  `// если элемент можно получить с помощью селектора .answered, то...`

  `if (questions[i].matches('.answered')) {`

    `// удаляем его`

    `questions[i].remove();`

  `}`

`}`

## closest – поиск ближайшего предка по CSS селектору
closest – это метод, который позволяет найти ближайшего предка для элемента в соответствии с указанным селектором. При этом поиск предков начинается с самого элемента, для которого данный метод вызывается и если он будет ему соответствовать, то closest вернёт сам этот элемент.

Синтаксис:

`let parent = someElement.closest(selector);`
В приведённом коде selector – это строка, содержащая селектор, в соответствии с которым необходимо найти ближайшего предка для someElement.

В качестве результата метод closest возвращает найденный DOM-элемент или null (если соответствующий элемент найден не был).

Например, найдем для некоторого элемента ближайшего предка по селектору .parent:

`<div class="parent">`
  
  `<div class="wrapper">`

    `<div id="child">...</div>`

  `</div>`

`</div>`


`<script>`

  `let child = document.querySelector('#child');`

  `let parent = child.closest('.parent'); // closest вернёт <div class="parent">`

`</script>`

## contains – проверка наличия одного элемента внутри другого
contains – это метод, посредством которого можно проверить существование одного элемента внутри другого.

Синтаксис:

`let result = element1.contains(element2);`

В приведённом коде result – это переменная, в которую поместится значение true или false в зависимости от того имеется ли element2 внутри element1.

Например:

`<div id="parent">`

  `<div id="child">...</div>`

`</div>`

`<script>`

  `let parent = document.querySelector('#parent');`

  `let child = document.querySelector('#child');`

  `let result = parent.contains(child); // true`

`</script>`
