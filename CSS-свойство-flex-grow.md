# *flex-grow*

CSS-свойство **flex-grow** определяет как много свободного пространства во flex-контейнере должно быть назначено текущему элементу (flex grow factor — «коэффициент увеличения flex»). Свободное пространство — разница между размером flex-контейнера и размером всех его flex-элементов вместе. Если все sibling-элементы (sibling items — элементы одного уровня вложенности, состоящие по отношению друг к другу в родственной связи как брат или сестра), имеют одинаковый коэффициент flex-grow, то все они получат одинаковую долю свободного пространства, в противном случае оно распределяется в соответствии с соотношением, определённым различными коэффициентами flex-grow.

На практике flex-grow используется вместе с другими flex-свойствами [flex-shrink](https://developer.mozilla.org/ru/docs/Web/CSS/flex-shrink) и [flex-basis](https://developer.mozilla.org/ru/docs/Web/CSS/flex-basis), и обычно определяется с помощью сокращения (shorthand) [flex](https://developer.mozilla.org/ru/docs/Web/CSS/flex), чтобы убедиться, что все значения заданы.

## **[Синтаксис](https://developer.mozilla.org/ru/docs/Web/CSS/flex-grow#%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81)**

/* Значения типа <number>*/

flex-grow: 3;

flex-grow: 0.6;

/* Глобальные значения */

flex-grow: inherit;

flex-grow: initial;

flex-grow: unset;

Свойство flex-grow указывается одним числом — значением типа [<number>](https://developer.mozilla.org/ru/docs/Web/CSS/flex-grow$edit#%3Cnumber%3E).

Отрицательные значения недопустимы. По умолчанию 0.

## **[Пример](https://developer.mozilla.org/ru/docs/Web/CSS/flex-grow#%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80)**

### [HTML](https://developer.mozilla.org/ru/docs/Web/CSS/flex-grow#html)

```jsx
<div class="container">
<div class="item item-1">1</div>
<div class="item item-2">2</div>
<div class="item item-3">3</div>
</div>
```

Класс .container будет нашим flex-контейнером (для него определено display: flex;), а элементы .item будут flex-элементами:

```jsx
.container {
background-color: cadetblue;
padding: 1rem;
display: flex;
flex-direction: row;
}
```

```jsx
item {
  font-size: 2rem;
  line-height: 1;
  text-align: center;
  width: 3rem;
  padding: 2rem 1rem;
  background: #e2f0ef;
  border: 3px solid #51aaa3;
  color: #51aaa3;
  margin: 0.375rem; 
}
```

Если мы не укажем браузеру, что делать с оставшимся пространством, вот как flex-элементы будут размещаться на экране:

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Example1.PNG?raw=true)

Браузер использовал значение по умолчанию flex-grow, которое равно 0. Такое расположение может быть хорошим решением для некоторых макетов, однако, вы можете также сделать так, чтобы элементы занимали все пространство, установив для flex-grow —1.

Как вы можете видеть ниже, flex-элементы растянулись и заполнили все доступное пространство:

![](https://github.com/itgirlschool/wiki/blob/main/pictures/Example2.PNG) 

В приведенном выше примере все flex-элементы имеют одинаковое значение flex-grow, поэтому они растягиваются одинаково. Тем не менее, вы также можете заставить их растягиваться в различных соотношениях. Например, .item-1 может занимать вдвое больше доступного пространства, чем другие элементы. Мы зададим это следующим образом:

```jsx
.item-1 {
flex-grow: 2;
}
```
![](https://github.com/itgirlschool/wiki/blob/main/pictures/Example3.PNG) 