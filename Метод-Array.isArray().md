##   Сводка

**_typeof_** не может отличить простой объект от массива:
```javascript
alert(typeof {}); // object
alert(typeof []); // тоже object
```

Метод **_Array.isArray()_** определяет является ли переданное значение массивом и возвращает _true_ или _false_.

## Синтаксис
```javascript
Array.isArray(объект для проверки)
```

## Возвращаемое значение

_true_ если объект является массивом; иначе, _false_.

## Примеры

**Все следующие вызовы вернут _true_**
```javascript
Array.isArray([]);
Array.isArray([1]);
Array.isArray(new Array());
```
**Все следующие вызовы вернут _false_**
```javascript
Array.isArray();
Array.isArray({});
Array.isArray(null);
Array.isArray(undefined);
Array.isArray(17);
Array.isArray("Array");
Array.isArray(true);
Array.isArray(false);
```
