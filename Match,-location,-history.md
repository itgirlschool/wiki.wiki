Match, location, history - это свойства, которые получает каждый компонент.

Например, есть следующий код.
Эти 4 компонента (LoginScreen, RegisterScreen, StudentScreen, Home) автоматически получают match, location и history.

```jsx
import { BrowserRouter as Router, Route } from "react-router-dom";

function App() {
  return (

    <Router>
      <Route path="/loginscreen" component={LoginScreen} />
      <Route path="/registerscreen" component={RegisterScreen} />
      <Route path="/studentscreen/:id?" component={StudentScreen} />
      <Route exact path="/" component={Home} />
    </Router>
  );
}

export default App;
```

## History
По-другому это URL-адрес. Одним из методов в history является .push (), который перенаправляет на другой URL-адрес. Например, изначально вы можете находиться в localhost: 3000 (HomeScreen). Затем, когда пользователь нажимает кнопку, его нужно перенаправить на LoginScreen, мы пишем history.push("/loginscreen"), чтобы привести пользователя туда:

```jsx
function Home({ history, location, match }) {

  const handleClick = () => {
    history.push("/loginscreen");
  };

  return (
    <div>
      <Button onClick={handleClick}>
        Click me to go to login page! 
      </Button>
    </div>
  );
}

export default Home;
```

## Location
Объект location имеет множество функций, но наиболее часто используемым является свойство поиска внутри объекта местоположения. Это также означает URL-адрес, но, в частности, параметр строки запроса. 
Когда вы перенаправляете пользователя на другой экран, вы также отправляете дополнительные данные, например, history.push("/addToCart?quantity=99"). Здесь мы перенаправляем пользователя в корзину, но добавляем дополнительные данные в качестве параметров строки запроса. location.search в данном случае - это вопросительный знак и все, что после него ?quantity=99. Пример кода:

```jsx
function CartScreen({ history, location, match }) {
  const productQuantity = location.search ? 
  parseInt(location.search.split("=")[1])) : 1;
}
```
## Match
Имеет множество функций, но обычно свойство, которое вы хотите использовать в match - это свойство params, которое содержит все параметры в URL-адресе. Например, вы могли быть внутри localhost:3000/student/student0098. В этом случае путь есть, /student, но после этого у нас есть id с именем student0098. Он назван «id», потому, что маршрут установлен таким образом:

```jsx
function App() {
  return (

    <Router>
      <Route path="/login" component={LoginScreen} />
      <Route path="/register" component={RegisterScreen} />
      <Route path="/student/:id?" component={StudentScreen} />
      <Route exact path="/" component={Home} />
    </Router>
  );
}
```

Id будет меняться для каждого студента. А вот как получить доступ к id:

```jsx
function StudentScreen({ history, location, match }) {
  const theStudentId = match.params.id;
}
```
