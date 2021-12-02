# Анимация в React
React обеспечивает высокоуровневые инструменты для работы с анимацией на пример ReactCSSTransitionGroup (часть модуля дополнения). ReactCSSTransitionGroup это далеко не полный стек библиотеки анимации. Это функция интерполяции значений, управление временной шкалой или формирование цепочек. Все это работает при помощи CSS переходов (transitions) и анимации доступной в обычном браузере. Далее мы рассмотрим как использовать ReactCSSTransitionGroup для анимации компонентов.

## React CSSTransitionGroup
ReactCSSTransitionGroup простой элемент, который оборачивает все интересующие компоненты и добавляет к ним CSS анимацию и переходы в определенные моменты связанные с жизненным циклом компонента. ReactCSSTransitionGroup поставляется в качестве дополнения, так что не забудьте установить его с помощью npm install —save react-addons-css-transition-group.

### Пример анимация в React: Список покупок
В качестве примера давайте создадим базовый список покупок с анимацией.

### Основные настройки приложения
Для начала, создадим новый проект (можно воспользоваться шаблоном от сюда https://github.com/pro-react/react-app-boilerplate) и создадим новый главный файл AnimatedShoppingList.

```html
import React, {Component} from 'react';
import {render} from 'react-dom';
import ReactCSSTransitionGroup from 'react-addons-css-transition-group';

class AnimatedShoppingList extends Component {
    constructor() {
        super(...arguments);
        // Create an "items" state pre-populated with some shopping items
        this.state = {
            items: [
                {id: 1, name: 'Milk'},
                {id: 2, name: 'Yogurt'},
                {id: 3, name: 'Orange Juice'}
            ]
        }
    }

    // Called when the user changes the input field
    handleChange(evt) {
        if (evt.key === 'Enter') {
            // Create a new item and set the current time as it's id
            let newItem = {id: Date.now(), name: evt.target.value};
            // Create a new array with the previous items plus the value the user typed
            let newItems = this.state.items.concat(newItem);
            // Clear the text field
            evt.target.value = '';
            // Set the new state
            this.setState({items: newItems});
        }
    }

    // Called when the user Clicks on a shopping item
    handleRemove(i) {
        // Create a new array without the clicked item
        var newItems = this.state.items;
        newItems.splice(i, 1);
        // Set the new state
        this.setState({items: newItems});
    }

    render() {
        let shoppingItems = this.state.items.map((item, i) => (
            <div key={item.id}
                 className="item"
                 onClick={this.handleRemove.bind(this, i)}>
                {item.name}
            </div>
        ));
        return (
            <div>
                {shoppingItems}
                < input type="text" value={this.state.newItem} onKeyDown={this.handleChange.bind(this)}/>
            </div>
        );
    }
}

render(<AnimatedShoppingList />, document.getElementById('root'));
```

Вот что он умеет:
* при нажатии удаляет элемент из списка
* добавление при помощи ввода в текстовое поле
* так же для каждого элемента задан key.

Давайте добавим некоторые правила CSS, пока без анимации:

```html
input {
  padding: 5px;
  width: 120px;
  margin-top:10px;
}
.item {
  background-color: #efefef;
  cursor: pointer;
  display: block;
  margin-bottom: 1px;
  padding: 8px 12px;
  width: 120px;
}
```

### Добавление элемента ReactCSSTransitionGroup
Компонент уже работает, можно добавлять и удалять пункты. Теперь давайте добавим анимацию добавления и удаления пунктов.

Элементы ReactCSSTransitionGroup должны быть родительскими по отношению к элементам к которым вы хотите применить анимацию. Он будет принимает три реквизита: transitionName (название класса CSS, содержащее определение анимации), transitionEnterTimeout длительность анимации появления и transitionLeaveTimeout длительность анимации удаления в миллисекундах. В нашем примере вставлять в ReactCSSTransitionGroup будет обернут shoppingItems:

```html
...
render() {
        let shoppingItems = this.state.items.map((item, i) => (
            <div key={item.id}
                 className="item"
                 onClick={this.handleRemove.bind(this, i)}>
                {item.name}
            </div>
        ));
        return (
            <div>
                <ReactCSSTransitionGroup transitionName="example"
                                         transitionEnterTimeout={300}
                                         transitionLeaveTimeout={300}>
                    {shoppingItems}
                </ReactCSSTransitionGroup>
                <input type="text" value={this.state.newItem} onKeyDown={this.handleChange.bind(this)}/>
            </div>
        );
    }
...
```
С этого момента, каждый раз, когда новый элемент добавляется в состояние, React будет добавлять к нему дополнительный CSS класс example-enter и example-enter-active на 300 миллисекунд, а затем удалит. Так же будет работать и удаление, только классы будут example-leave и example-leave-active соответственно. Давайте из добавим их:

```html
.example-enter {
  opacity: 0;
  transform: translateX(-250px);
}
.example-enter.example-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: 0.3s;
}

.example-leave {
  opacity: 1;
  transform: translateX(0);
}

.example-leave.example-leave-active {
  opacity: 0;
  transform: translateX(250px);
  transition: 0.3s;
}
```
Теперь если запустить приложение мы увидим симпатичную анимации удаления и добавления элемента.

### Анимация появления
Уже имеющиеся в списке элементы появляются без анимации, давайте это исправим с помощью свойства transitionAppear компонента ReactCSSTransitionGroup:

```html
...
<ReactCSSTransitionGroup transitionName="example"
                                         transitionEnterTimeout={300}
                                         transitionLeaveTimeout={300}
                                         transitionAppear={true}
                                         transitionAppearTimeout={300}>
   {shoppingItems}
</ReactCSSTransitionGroup>
...
```
И в CSS на надо добавить соответствующие классы:

```html
...
.example-appear {
    opacity: 0;
    transform: translateX(-250px);
}
.example-appear.example-appear-active {
    opacity: 1;
    transform: translateX(0);
    transition: .5s;
}
....
```

Больше примеров анимации: https://codedzen.ru/react-urok-4-slozhnyye-vzaimodeystviya/