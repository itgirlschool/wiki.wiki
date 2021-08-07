##  Сводка

**typeof** не может отличить простой объект от массива:

`alert(typeof {}); // object`<br>
`alert(typeof []); // тоже object`<br>

Метод **Array.isArray()** определяет является ли переданное значение массивом и возвращает _true_ или _false_.

## Синтаксис

**Array.isArray(объект для проверки)**

## Возвращаемое значение

_true_ если объект является массивом; иначе, _false_.

## Примеры

**Все следующие вызовы вернут _true_**<br>
`Array.isArray([]);`<br>
`Array.isArray([1]);`<br>
`Array.isArray(new Array());`<br>

**Все следующие вызовы вернут _false_**<br>
`Array.isArray();`<br>
`Array.isArray({});`<br>
`Array.isArray(null);`<br>
`Array.isArray(undefined);`<br>
`Array.isArray(17);`<br>
`Array.isArray("Array");`<br>
`Array.isArray(true);`<br>
`Array.isArray(false);`<br>

