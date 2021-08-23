## Способы передачи данных между компонентами в React

Один из самых простых способов передачи данных в компоненты — это props (свойства).
Как известно, разметка в компонентах рендерится так:
`class C extends React.Component {`
 `render() {`
 `return (`
 `<div>`
 `C component`
 `</div>`
 `)`
 `}`
`}`
`class P extends React.Component {`
 `render() {`
 `return (`
 `<C />`
 `)`
 `}`
`}`

 
C фактически отображается в P, так как P является его родительским компонентом. 
Тег <div> анализируется движком рендеринга в браузере, и для каждого тега создаются экземпляры класса HTMLElement. Все теги в HTML имеют соответствующий HTMLElement:
div -> HTMLDivElement
anchor -> HTMLAnchorElement
body -> HTMLBodyElement
button -> HTMLButtonElement
...

Каждый HTML*Element выше является подклассом HTMLElement. Эти HTML*Element имеют методы и свойства, которые можно использовать для манипулирования данными и рендеринга.
HTML*Element
 - appendChild
 - attributes
 - getAttribute
 - hasAttribute
 - innerHTML
 - innerText
 - setAttribute
...
Context
Для большинства разработчиков передача props глубоко вложенным компонентам в дереве была бы утомительной. React предоставляет способ определять глобальные данные в одном месте и получать к ним доступ из любого места в приложении.
Context (контекст) как раз используется в React для обмена данными между глубоко вложенными компонентами.
const ColorContext = React.createContext("yellow")
class App extends React.Component {
 render() {
 return (
 <ColorContext.Provider>
 <P />
 </ColorContext.Provider>
 )
 }
}
class P extends React.Component {
 render() {
 return (
 {this.context}
 <C />
 )
 }
}
class C extends React.Component {
 render() {
 return (
 <Sub-C />
 )
 }
}
class Sub-C extends React.Component {
 render() {
 <div>
 {this.context}
 </div>
 }
}

В этом фрагменте есть три компонента в дереве: App -> P -> C -> Sub-C. App отображает P, P отображает C, а C отображает Sub-C, который определён как context с именем ColorContext. P заключён в ColorContext.Provider, это обеспечивает доступ к данным, определённым в ColorContext, всем дочерним компонентам P.
Дочерние компоненты могут получить доступ к данным, определённым в ColorContext, выполнив {this.context}.
Чтобы сообщить React о намерении передать context от родительского компонента остальным его дочерним элементам, нужно определить два атрибута в родительском классе:
childContextTypes,
getChildContext.
Чтобы извлечь контекст внутри дочернего компонента, нужно определить в нём contextTypes.
React-Redux/Redux
Это своего рода “ремейк” способа Context в React. Redux — это простая библиотека управления свойствами приложения, которая позволяет легко хранить эти свойства в одном месте и изменять их из любого места.
React-Redux был создан, чтобы сделать Redux легко совместимым с приложениями React.
Поскольку состояние определяется в одном месте, родительские компоненты могут устанавливать или обновлять его значение, а дочерние могут это фиксировать: связь Родитель-Наследник.
Аналогично дочерние компоненты могут устанавливать или обновлять значение состояния в хранилище, и оно также будет фиксироваться родительскими компонентами: связь Наследник-Родитель.
// ...
const initialState = {
 count: 0
}
const countApp = function(state = initialState, action) {
 switch(action) {
 case 'ADD_COUNT':
 return {...state, state.count++}
 return state
 }
}
const store = createStore(countApp)
// Директория src/P.js
class P extends React.Component {
 render() {
 return (
 <button >Increment count</button>
 <h1>Count: {this.props.count}</h1>
 <C />
 )
 }
}
/**
* отправка maps в props
**/
function mapDispatchToProps(dispatch) {
 return {
 updateCount: (count)=> { dispatch({type: "ADD_COUNT",count})}
 }
}
/**
* maps передаёт свойство в props
**/
function mapStateToProps(state) {
 return {
 count: state.count
 }
}
export default connect(mapStateToProps, mapDispatchToProps)(P)
// Директория src/C.js
class C extends React.Component {
 render() {
 return (
 <button &пt;Increment count</button&пt;
 <h1&пt;Count: {this.props.count}</h1&пt;
 )
 }
}
/**
* отправка maps в props
**/
function mapDispatchToProps(dispatch) {
 return {
 updateCount: (count)=&пt; { dispatch({type: "ADD_COUNT",count})}
 }
}
/**
* maps передаёт свойство в props
**/
function mapStateToProps(state) {
 return {
 count: state.count
 }
}
export default connect(mapStateToProps, mapDispatchToProps)(C)

В этом фрагменте создаётся центральное хранилище, в котором содержится свойство count. P может обновить это свойство и дочерний компонент C получит его. Дочерний компонент также может обновить свойство count, и родительский компонент получит его.
Они могут подключиться к центральному хранилищу, объединившись в функцию connect(...), которая возвращает компонент высшего порядка.
