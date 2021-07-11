Когда вы определяете свою сетку с помощью свойств `grid-template-rows` и `grid-template-columns`, вы можете присвоить имя некоторым или всем линиям в вашей сетке. 

При определении сетки зададим линиям имена, помещая их внутри квадратных скобок. Можно использовать любые имена, которые вам нравятся. В примере мы задаем имена `main-start` для начала и `main-end` для конца контейнера, причём как для строк, так и для столбцов. 

Затем определяем центральный блок сетки как `content-start` и `content-end`, опять же как для столбцов, так и для строк. Необязательно именовать все линии в сетке, можно именовать только опорные линии макета.

```
.wrapper {
  display: grid;
  grid-template-columns: [main-start] 1fr [content-start] 1fr [content-end] 1fr [main-end];
  grid-template-rows: [main-start] 100px [content-start] 100px [content-end] 100px [main-end];
}
```

Теперь, когда линии имеют свои имена, можем использовать эти имена для размещения элементов.

```
.box1 {
  grid-column-start: main-start;
  grid-row-start: main-start;
  grid-row-end: main-end;
}

.box2 {
  grid-column-start: content-end;
  grid-row-start: main-start;
  grid-row-end: content-end;
}

.box3 {
  grid-column-start: content-start;
  grid-row-start: main-start;
}

.box4 {
  grid-column-start: content-start;
  grid-column-end: main-end;
  grid-row-start: content-end;
}
```

```
<div class="wrapper">
	<div class="box1">One</div>
	<div class="box2">Two</div>
	<div class="box3">Three</div>
	<div class="box4">Four</div>
</div>
```

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/96f6e3a2-1e10-4724-8ed3-cf339a33f480/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210711%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210711T193334Z&X-Amz-Expires=86400&X-Amz-Signature=487ae16b3e792a91f083e4c47803f08bc02f89d1c4f8400a842ba0ceed151ce6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Теперь при линейном размещении можно смешивать номера строк или их имена. Именование строк полезно при создании адаптивного дизайна, в котором вы переопределяете саму сетку, а не положение содержимого внутри сетки.

### [Присвоение линиям нескольких имён](https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Grid_Layout/Layout_using_Named_Grid_Lines#%D0%BF%D1%80%D0%B8%D1%81%D0%B2%D0%BE%D0%B5%D0%BD%D0%B8%D0%B5_%D0%BB%D0%B8%D0%BD%D0%B8%D1%8F%D0%BC_%D0%BD%D0%B5%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%B8%D1%85_%D0%B8%D0%BC%D1%91%D0%BD)

При необходимости можно присвоить строке более одного имени. 

Например, `sidebar-end` для обозначении конца области `sidebar`, и `main-start` для начала области `main`. 

Укажите имена внутри квадратных скобок через пробел `[sidebar-end main-start]`. В дальнейшем вы можете обращаться к этой строке по любому из этих имён.

## **Правила именования линий:**

Имя может быть любым, кроме ключевого слова

```
span
```

 Хорошей практикой является именование с использованием суффикса

```
-start
```

для начальных линий (не важно, это линия строки или колонки), и

```
-end
```

для конечных. В итоге должно получиться

```
main-start
```

и

```
main-end
```

или

```
sidebar-start
```

и

```
sidebar-end
```

Довольно часто конечная линия одной части сетки и начальная линия другой части совпадают, но это не проблема, так как линии могут иметь несколько имён. Задать линии несколько имён можно, добавив их через пробел внутри квадратных скобок.


*Подробнее: [https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Grid_Layout/Layout_using_Named_Grid_Lines](https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Grid_Layout/Layout_using_Named_Grid_Lines)*

[*https://habr.com/ru/post/478850/*](https://habr.com/ru/post/478850/)


**Дополнительные материалы:** 

Полное визуальное руководство-шпаргалка по Flexbox и Grid + туториал

[https://habr.com/ru/post/528672/](https://habr.com/ru/post/528672/)