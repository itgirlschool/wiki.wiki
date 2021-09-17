В реакте поток данных — однонаправленный. Это значит что данные передаются сверху вниз, от родителя к ребенку, через props. Что такое props? Это неизменяемый объект, предназначенный только для чтения. Проще понять если думать о компонентах, как о функциях(а они по сути ими и являются), props — это просто аргумент функции, с которым мы можем работать внутри, но не изменять.

![](https://miro.medium.com/max/3964/1*5EEFfqlZSOLC_w-dEfgf_Q.png)

***

## Родитель ➡️ Ребенок — используй Props
Это самый простой способ передачи данных.
1. В родительском компоненте передаём данные из стейта в дочерний.
```jsx
<ChildComponent name={this.state.name} />
```
2. В дочернем принимаем и выводим.
```jsx
<p>Props: {this.props.name}</p>
```

### Пример:
```jsx
import React from 'react';
import { render } from 'react-dom';

class ChildComponent extends React.Component {
  render() {
    return (
    <div>
        <p>Props: {this.props.name}</p>
    </div>
    )
  }
}

class ParentComponent extends React.Component {
  state = {
    name: 'Yulia'
  };

  render() {
    return (
      <div>
        <p>State: {this.state.name}</p>
        <ChildComponent name={this.state.name} />
      </div>
    )
  }
}

render(<ParentComponent />, document.getElementById('root'));
```
Посмотреть результат: https://codesandbox.io/s/8k1k466288?from-embed

***

## Родитель ⬅️ Ребенок — используй Callback

Эта передача данных напоминает мне бумеранг, есть точка старта — это наш родительский компонент, есть точка максимального отдаления — это дочерний компонент. И есть наш инструмент —бумеранг, в реакте это будет функция, которая находится в родителе и передаётся через props в ребенка, где и вызывается.
1. Создаём в родителе функцию updateData. У неё есть входной параметр value, этот параметр мы присваиваем в стейт нашего компонента, с помощью функции setState. Бумеранг готов!
```jsx
updateData = (value) => {
   this.setState({ name: value })
}
```
2. Передаём в дочерний элемент через props функцию updateData. Мы запустили бумеранг :)
```jsx
<ChildComponent updateData={this.updateData} />
```
3. В дочернем элементе я создала кнопку, при клике на неё будет вызываться функция, которую мы передавали с помощью props. Ей передается новый параметр для текста, именно его мы хотим передать в родителя. Бумеранг возвращается назад.
```jsx
<button onClick={() => { this.props.updateData(this.state.name)}}>Запустить бумеранг</button>
```

Пример:
```jsx
import React from 'react';
import { render } from 'react-dom';

class ChildComponent extends React.Component {
  state = {
    name: 'Бумеранг вернулся назад'
  }

  render() {
    return (
    <div>
        <button onClick={() => { this.props.updateData(this.state.name)}}>Запустить бумеранг</button>
    </div>
    )
  }
}

class ParentComponent extends React.Component {
  state = {
    name: 'Бумеранг не запущен'
  };

  updateData = (value) => {
    this.setState({ name: value })
  }

  render() {
    return (
      <div>
        <p>State: {this.state.name}</p>
        <ChildComponent updateData={this.updateData} />
      </div>
    )
  }
}

render(<ParentComponent />, document.getElementById('root'));
```
Посмотреть результат: https://codesandbox.io/s/v83v2wpvyy?from-embed

***

## Ребенок ➡️ Ребенок — используй родителя.
Для того чтобы передать данные между соседними компонентами, нужно использовать посредника—их родителя. Сначала нужно передать данные от ребенка к родителю как аргумент коллбека. Потом присвоить эти данные в стейт родителя и передать через props другому компоненту.