# CSS. Наложение Grid элементов

Используя шаблоны CSS на гридах, представляется возможным накладывать грид элементы друг на друга посредством пересечения грид областей, отрицательных внешних отступов и других техник позиционирования. Когда происходит наложение, элементы накладываются друг на друга в заданном порядке или в соответствии с `z-index`.

**Простой порядок**

Если вы намеренно не использовали `z-index` для какого-либо грид элемента, то любые накладывающиеся друг на друга элементы будут расположены, основываясь на простой расстановке элементов в документе. Да, именно так. Они будут располагаться в том порядке, в котором они располагаются в разметке.

![https://miro.medium.com/max/590/1*OaLdkWx6l5wjHC4GnBUceA.jpeg](https://miro.medium.com/max/590/1*OaLdkWx6l5wjHC4GnBUceA.jpeg)

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  height: 90vh;
  background-color: beige;
}
.red {
  background: orangered;
}
.green {
  background: yellowgreen;
  position: relative;
  left: -20vw;
  top: 20vh;
}
.blue {
  background: steelblue;
  position: relative;
  left: -40vw;
  top: 5vh;
}
#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

**Измененный порядок в документе**

Этот термин применим тогда, когда порядок каждого грид элемента изменяется после назначения своих значений элементам. По факту, это будет обычный исходный код, если вы специально ничего не меняли в порядке расположения элементов.

Тем не менее, вы можете использовать свойство `order`, для того, чтобы расставить элементы так как вам нужно.

Используя эту технику, грид элементы накладываются в возрастающем порядке от низшего.

![https://miro.medium.com/max/584/1*SA1a331FYhNu131Q4JaBSA.jpeg](https://miro.medium.com/max/584/1*SA1a331FYhNu131Q4JaBSA.jpeg)

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  height: 90vh;
  background-color: beige;
}
.red {
  background: orangered;
  position: relative;
  left: -20vw;
  top: 20vh;
  order: 2;
}
.green {
  background: yellowgreen;
  position: relative;
  left: -40vw;
  top: 5vh;
  order: 3;
}
.blue {
  background: steelblue;
  top: 5vh;
  order: 1;
}
#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

**Используем `z-index` свойство**

Так же можно использовать свойство `z-index` чтобы раскладывать элементы. Это свойство позволяет вам контролировать порядок элементов вдоль z-оси.

![https://miro.medium.com/max/587/1*UNl-p6erlRIM5mP4AxPPTw.jpeg](https://miro.medium.com/max/587/1*UNl-p6erlRIM5mP4AxPPTw.jpeg)

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  height: 90vh;
  background-color: beige;
}
.red {
  background: orangered;
  z-index: 3;
}
.green {
  background: yellowgreen;
  position: relative;
  left: -20vw;
  top: 20vh;
  z-index: 1;
}
.blue {
  background: steelblue;
  position: relative;
  left: -40vw;
  top: 5vh;
  z-index: 2;
}
#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```

**Комбинируем `z-index` и `order`**

Если у грид элементов был сменен порядок как на `z-index`, так и на `order`, то в порядке наложения `z-index` играет решающую роль. Это позволяет вам менять порядок элементов без потери контроля над наложением.

![https://miro.medium.com/max/588/1*6Ue1vMPbPkROqZ3ppGhnhg.jpeg](https://miro.medium.com/max/588/1*6Ue1vMPbPkROqZ3ppGhnhg.jpeg)

```
<!doctype html>
<title>Example</title>
<style>
#grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: 1fr 1fr 1fr;
  height: 90vh;
  background-color: beige;
}
.red {
  background: orangered;
  position: relative;
  left: -20vw;
  top: 20vh;
  order: 2;
  z-index: 1;
}
.green {
  background: yellowgreen;
  position: relative;
  left: -40vw;
  top: 5vh;
  order: 3;
  z-index: 2;
}
.blue {
  background: steelblue;
  top: 5vh;
  order: 1;
  z-index: 3;
}
#grid > div {
  padding: 20px;
  font-size: 4vw;
  color: white;
}
</style><div id="grid">
  <div class="red">1</div>
  <div class="green">2</div>
  <div class="blue">3</div>
</div>
```