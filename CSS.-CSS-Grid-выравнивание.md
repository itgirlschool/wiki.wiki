# CSS. CSS Grid выравнивание

Свойство `align-items` указывает стандартное значение `align-self` для всех грид элементов, участвующих в грид контейнере в контексте форматирования оного.

`align-items: center;`

![https://miro.medium.com/max/591/1*ujdbcwxoPm8GPMJ_BP3UEA.jpeg](https://miro.medium.com/max/591/1*ujdbcwxoPm8GPMJ_BP3UEA.jpeg)

На примере выше мы применяем `align-items: center` для грид контейнера, следовательно все грид элементы будут выровнены по центру блочной оси.

Но так как это дефолтно, любой из грид элементов может переписать его с помощью `align-self` свойства.

**`Align-self` свойство**

Это свойство выравнивает элемент внутри блока контейнера вдоль блочной/колоночной/поперечной осей.

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 100vh;
  grid-gap: 10px;
  align-items: center;
  background-color: beige;
}#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
.red {
  background: orangered;
  height: 40%;
  align-self: baseline;
}
.green {
  background: yellowgreen;
  height: 60%;
}
.blue {
  background: steelblue;
  height: auto;
  align-self: stretch;
}
body {
  margin: 0;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

![https://miro.medium.com/max/587/1*d-oq0AhBuPc3nlQvsss2Ig.jpeg](https://miro.medium.com/max/587/1*d-oq0AhBuPc3nlQvsss2Ig.jpeg)

В данном примере красному элементу выставлено значение `baseline`, а синий элемент имеет значение `stretch`. Высота синего элемента равна `auto`, таким образом он растягивается на всю высоту области грида.

Тем не менее, мы не выставляли свойств для зеленого элемента. Он использует дефолтное значение, которое в нашем случае равняется center в `align-items` грид контейнера.

Значения `align-items` и `align-self` :

- `auto`
- `normal`
- `start`
- `end`
- `center`
- `stretch`
- `baseline`
- `first baseline`
- `last baseline`

**Свойство `justify-items`**

Это свойство указывает стандартное значение для `justify-self` значения всех грид элементов в грид контейнере.

![https://miro.medium.com/max/600/1*tBuaBsVGtfNmLwXOG4VlWw.jpeg](https://miro.medium.com/max/600/1*tBuaBsVGtfNmLwXOG4VlWw.jpeg)

`justify-items: center;`

**Свойство `justify-self`**

Это свойство может использоваться для выравнивания индивидуальных грид элементов вдоль строчной/линейной/главной осей.

![https://miro.medium.com/max/591/1*1Cl9_CKcZ77ZbTfCHaHFyQ.jpeg](https://miro.medium.com/max/591/1*1Cl9_CKcZ77ZbTfCHaHFyQ.jpeg)

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  grid-gap: 10px;
  justify-items: center;
  background-color: beige;
}#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
  width: 20%;
}
.red {
  background: orangered;
  justify-self: end;
}
.green {
  background: yellowgreen;
}
.blue {
  background: steelblue;
  justify-self: start;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

Значения`justify-items` и `justify-self` :

- `auto`
- `normal`
- `start`
- `end`
- `center`
- `stretch`
- `baseline`
- `first baseline`
- `last baseline`

**`justify-content` свойство**

Свойство `justify-content` выравнивает контент грид контейнера полностью вдоль главной оси.

Его можно применять для выравнивания всего грида в грид контейнере, в том случае, если грид трек забирает меньше места, чем его грид контейнер. Это может случиться, если вы выставили размер трека в абсолютной величине, например в пикселях, в то время как грид контейнер берет больше места, чем все треки вместе.

![https://miro.medium.com/max/590/1*TFxeTgaHQ8094Q9LEVfb5Q.jpeg](https://miro.medium.com/max/590/1*TFxeTgaHQ8094Q9LEVfb5Q.jpeg)

`justify-content: center;`

**Свойство `align-content`**

Это свойство схоже с `justify-content`, кроме того, что это свойство выравнивает вдоль поперечной/блочной осей.

![https://miro.medium.com/max/587/1*LQAJqCEkCNjwQFOJHthhbQ.jpeg](https://miro.medium.com/max/587/1*LQAJqCEkCNjwQFOJHthhbQ.jpeg)

`align-content: center;`

Значения для `[align-content](https://developer.mozilla.org/ru/docs/Web/CSS/align-content)` и `[justify-content]:

- `normal`
- `start`
- `end`
- `center`
- `stretch`
- `space-around`
- `space-between`
- `space-evenly`
- `baseline`
- `first baseline`
- `last baseline`

**Свойство `place-content`**

Это свойство является сокращением для `justify-content` и `align-content.`

`place-content: center end;` 

![https://miro.medium.com/max/589/1*qYbL3WL37dzgtw_ERpQfqQ.jpeg](https://miro.medium.com/max/589/1*qYbL3WL37dzgtw_ERpQfqQ.jpeg)

**Свойство `place-items`**

Это свойство является сокращением для `justify-items` и `align-items`.

`place-items: end center;` 

![https://miro.medium.com/max/590/1*vHI_nw835UwKgc1vjQKrhw.jpeg](https://miro.medium.com/max/590/1*vHI_nw835UwKgc1vjQKrhw.jpeg)

**Свойство `place-self`**

Это свойство является сокращением для `justify-self` и `align-self`

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 100vh;
  grid-gap: 10px;
  background-color: beige;
}#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
.red {
  background: orangered;
  height: 40%;
  place-self: end;
}
.green {
  background: yellowgreen;
  height: 60%;
  place-self: start center;
}
.blue {
  background: steelblue;
  height: auto;
  place-self: center start;
}
body {
  margin: 0;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

![https://miro.medium.com/max/587/1*iT4NYCcHgVcW_GnvLjTtBA.jpeg](https://miro.medium.com/max/587/1*iT4NYCcHgVcW_GnvLjTtBA.jpeg)