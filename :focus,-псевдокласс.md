# :focus

CSS _псевдокласс :focus_ применяется, когда элемент (такой как input формы) получает фокус. Обычно он активируется при клике мышью пользователем или при выборе элемента с использованием клавиши "tab" на клавиатуре.

```jsx
/* Selects any <input> when focused */
input:focus {
  color: red;
}
```

**!Примечание: Этот псевдокласс применяется только тогда, когда в фокусе находится сам элемент. Используйте [:focus-within](https://developer.mozilla.org/ru/docs/Web/CSS/:focus-within), если вы хотите выбрать элемент, в котором находится сфокусированный элемент.!**
***

HTML
```jsx
<input class="red-input" value="Я буду красным, если на меня попадёт фокус">
<input class="lime-input" value="Я буду лаймовым при фокусе">
```

CSS
```jsx
.red-input:focus {
  color: red;
}

.lime-input:focus {
  color: lime;
} 
``` 
[Результат](https://developer.mozilla.org/ru/docs/Web/CSS/:focus#%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82)
***

[Источник](https://developer.mozilla.org/ru/docs/Web/CSS/:focus)