# :focus-within 
***
CSS Псевдо-класс _:focus-within_ соответствует элементу, который _либо сам находится в фокусе, либо содержит элемент, который находится в фокусе_. Другими словами, он представляет элементу, который соответствует псевдоклассу :focus либо имеет потомка, который соответствует :focus. (Включая потомков в shadow trees.)

```jsx
/* Выделяет <div> когда один из его потомков находится в фокусе */
div:focus-within {
  background: cyan;
}
```

***
Этот селектор может оказаться полезным, например, для _подсвечивания_ всего контейнера `<form>`,когда пользователь устанавливает фокус на одном из его полей ввода <input>.

***

Синтаксис

`:focus-within`

***

**Пример**

В этом примере форма раскрашивается при помощи специального правила стилей, когда один из её дочерних полей для ввода находится в фокусе.

**HTML**
```jsx
<p>Try typing into this form.</p>

<form>
  <label for="given_name">Given Name:</label>
  <input id="given_name" type="text">
  <br>
  <label for="family_name">Family Name:</label>
  <input id="family_name" type="text">
</form>
```

**CSS**
```jsx
form {
  border: 1px solid;
  color: gray;
  padding: 4px;
}

form:focus-within {
  background: #ff8;
  color: black;
}

input {
  margin: 4px;
}
```
[Результат](https://developer.mozilla.org/ru/docs/Web/CSS/:focus-within#%D0%B8%D1%82%D0%BE%D0%B3)
***
[Источник](https://developer.mozilla.org/ru/docs/Web/CSS/:focus-within)