Работа со страницей так или иначе связана с манипулированием DOM элементами. Но перед тем, как это делать их сначала нужно получить.

Выполняется это в JavaScript посредством специальных методов. Наиболее популярные из них – это **querySelectorAll и querySelector**. Данные методы осуществляют поиск элементов по CSS селектору.

Их отличие сводится в различии количества возвращаемых DOM элементов. Первый (querySelectorAll) возвращает все найденные элементы, а второй (querySelector) – только первый из них.

Кроме них, в DOM API существуют ещё getElementById, getElementsByClassName, getElementsByTagName и getElementsByName. Сейчас они применяются крайне редко, в основном все выполняется через querySelectorAll и querySelector.

querySelectorAll – поиск элементов по CSS селектору

querySelectorAll – применяется, когда нужно найти все элементы по CSS селектору внутри страницы или определённого элемента.

Синтаксис:

// elements1, elements2 – переменные, в которые будут помещены коллекции найденных элементов

// поиск внутри всего документа

const elements1 = document.querySelectorAll('css_selector');

// поиск внутри элемента (elem)

const elements2 = elem.querySelectorAll('css_selector');

В приведённом коде css_selector – это строка, содержащая CSS селектор, в соответствии с которым необходимо осуществить поиск элементов.
querySelectorAll возвращает все найденные элементы в виде статической коллекции типа NodeList.

Статическая коллекция — это такая, которая не изменяется, если после вызова этого метода на странице появились новые элементы, подходящие под указанный CSS селектор. В этом случае, чтобы в сформированную коллекцию попали новые элементы их выбор нужно выполнить заново.
Узнать количество элементов в коллекции можно с помощью свойства length:

// выберем все элементы с type="submit" на странице

const submitList = document.querySelectorAll('[type="submit"]');

// узнаем количество найденных элементов

const submitLength = submitList.length;

Обратиться к определённому элементу в коллекции можно по его индексу. Индексы начинаются с 0.

// получим первый элемент из submitList

const submit1 = submitList[0];

// получим второй элемент из submitList

const submit2 = submitList[1];

В этом случае возвращается DOM элемент находящийся под указанным индексом в коллекции или undefined, если элемента с таким индексом нет.
Перебрать коллекцию выбранных элементов можно с помощью цикла for:

// получим все элементы p на странице

const paragraphList = document.querySelectorAll('p');

// переберём полученную коллекцию элементов с помощью цикла for

for (let i=0, length = paragraphList.length; i < length; i++) {

  // paragraphList[i] - i-ый элемент

}

Перебор элементов посредством цикла for...of:

// например, переберём все элементы html страницы (в CSS для выбора всех элементов используется символ *)

// выберем все изображения на странице

const all = document.querySelectorAll('*');

// выведем все найденные DOM элементы в консоль

for (let elem of all) {

  console.log(elem);

}

Примеры

1. Выполним проверку существование элементов с атрибутом data-toggle="modal":

if (document.querySelectorAll('[data-toggle="modal"]').length) {

  // на странице данные элементы есть в наличии

}

2. Найти все элементы <a> внутри элемента <ul> с классом nav:

const anchors = document.querySelectorAll('ul.nav a');

querySelector – выбор элемента по CSS селектору

querySelector – это метод, который также как querySelectorAll осуществляет поиск по CSS селектору, но в отличие от него возвращает не все найденные элементы, а только первый из них.

Синтаксис:

// поиск внутри всего документа

var element = document.querySelector('selector');

// поиск внутри конкретного элемента (elem)

var element = elem.querySelector('selector');

В приведённом коде selector – это строка, содержащая CSS селектор, в соответствии с которым необходимо найти элемент.

Результат метода querySelector аналогичен elem.querySelectorAll('selector')[0], но в отличие от него он выполняет это намного быстрее. Это происходит потому, что querySelector сразу же останавливает процесс поиска, как только находит соответствующий элемент. В то время как elem.querySelectorAll('selector')[0] сначала находит все элементы, и только после того как он все их нашёл мы уже можем обратиться к этим элементам и с помощью оператора доступа (квадратные скобки) взять первый из них.

В качестве результата метод querySelector возвращает ссылку на объект типа Element или null (если элемент не найден). 

Примеры

1. Обратиться к элементу по id, значение которого равно pagetitle:

var pagetitle = document.querySelector('#pagetitle');

2. Выполнить поиск элемента по классу nav:

var el = document.querySelector('.nav');

3. Обратиться к элементу h3, находящемуся в теге <div> с классом comments, который в свою очередь расположен в <main>:

var header = document.querySelector('main div.comments h3');

4. Проверить наличие элемента с классом modal на странице:

if (document.querySelector('.modal')) {

// элемент .modal существует

}

Итого

В JavaScript можно выделить 6 основных методов для выбора элементов на странице.
Некоторые из них можно использовать для поиска одних элементов внутри других. Среди них: querySelector, querySelectorAll, getElementsByTagName, getElementsByClassName. Другие (getElementById и getElementsByName) можно применять только для выбора элементов в пределах всей страницы (document).

Кроме этого, их можно ещё дополнительно разделить на 2 группы. К первой группе можно отнести методы, которые возвращают статическую коллекцию элементов. Это querySelector, querySelectorAll и getElementById. Ко второй те методы, которые возвращаю живую коллекцию. Это getElementsByTagName, getElementsByClassName и getElementsByName.


