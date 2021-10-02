## Что такое Axios?
**[Axios](https://github.com/axios/axios)** - это клиентская библиотека HTTP, которая позволяет делать запросы к заданной конечной точке.
Например, это может быть внешний API или ваш собственный сервер Node.js. Отправляя запрос, вы ожидаете, что ваш API выполнит операцию в соответствии со сделанным вами запросом. Например, если вы делаете запрос GET, вы ожидаете получить обратно данные для отображения в вашем приложении.

## Зачем нужен Axios?
Существует ряд различных библиотек, которые вы можете использовать для выполнения HTTP запросов, так почему же стоит выбирать Axios? 
Вот пять причин, по которым вам следует использовать Axios в качестве клиента для выполнения HTTP-запросов:

1. У него хорошие настройки по умолчанию для работы с данными JSON. В отличие от альтернатив, таких как Fetch API, вам часто не нужно устанавливать HTTP-заголовки или выполнять утомительные задачи, такие как преобразование тела запроса(body) в JSON.
2. Axios имеет функций, соответствующие любым HTTP-методам. Чтобы выполнить запрос GET, вы используете метод `.get()`.
3. Axios делает больше при меньшем количестве кода. В отличие от Fetch API, вам нужен только один обратный вызов .then() для доступа к запрошенным данным JSON.
4. Axios лучше обрабатывает ошибки. Axios выдает за вас ошибки диапазона 400 и 500. В отличие от Fetch API, где вам нужно проверить код состояния и самостоятельно выдать ошибку.
5. Axios можно использовать как на сервере, так и на клиенте. Если вы пишете приложение Node.js, имейте в виду, что Axios также можно использовать в среде, отдельной от браузера.

## Подключаем Axios
Использование Axios с React - очень простой процесс. Вам понадобятся три вещи: 
1.Существующий проект React.
2.Установить Axios с помощью npm / yarn 
2.Конечная точка API для выполнения запросов 

Устанавливаем: `npm install axios`

В этом руководстве вы будете использовать JSON Placeholder API для получения и изменения данных публикации. 
Вот список всех различных рутов, по которым вы можете делать запросы, а также соответствующий HTTP-метод для каждого из них:
![](https://www.freecodecamp.org/news/content/images/2021/07/Screen-Shot-2021-07-10-at-12.21.28-PM.png)

Вот краткий пример всех операций, которые вы будете выполнять с Axios и конечной точкой API - получение, создание, обновление и удаление сообщений:
![](https://www.freecodecamp.org/news/content/images/2021/07/axios-react.gif)

## Как сделать GET запрос?
Чтобы получить данные, сделайте запрос GET. Если вы посмотрите на конечную точку, вы получите первое сообщение от конечной точки / posts:
```jsx
import axios from "axios";
import React from "react";

const baseURL = "https://jsonplaceholder.typicode.com/posts/1";

export default function App() {
  const [post, setPost] = React.useState(null);

  React.useEffect(() => {
    axios.get(baseURL).then((response) => {
      setPost(response.data);
    });
  }, []);

  if (!post) return null;

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </div>
  );
}
```
Чтобы выполнить этот запрос при монтировании компонента, вы используете хук useEffect. Это включает в себя импорт Axios, использование метода .get() для выполнения запроса GET к вашей конечной точке и использование обратного вызова .then() для возврата всех данных респонса. Ответ возвращается как объект. Данные (в данном случае это сообщение со свойствами id, title и body) помещаются в часть состояния, называемую сообщением, которая отображается в компоненте. Обратите внимание, что вы всегда можете найти запрошенные данные из свойства **.data** в ответе.

## Как сделать POST запрос? 
Чтобы создать новые данные, сделайте запрос POST. Согласно API, это необходимо выполнить в конечной точке _/posts_. Если вы посмотрите на код ниже, вы увидите, что там есть кнопка для создания сообщения:
```jsx
import axios from "axios";
import React from "react";

const baseURL = "https://jsonplaceholder.typicode.com/posts";

export default function App() {
  const [post, setPost] = React.useState(null);

  React.useEffect(() => {
    axios.get(`${baseURL}/1`).then((response) => {
      setPost(response.data);
    });
  }, []);

  function createPost() {
    axios
      .post(baseURL, {
        title: "Hello World!",
        body: "This is a new post."
      })
      .then((response) => {
        setPost(response.data);
      });
  }

  if (!post) return "No post!"

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <button onClick={createPost}>Create Post</button>
    </div>
  );
}
```
Когда вы нажимаете на кнопку, вызывается функция createPost. Чтобы сделать этот запрос POST с помощью Axios, вы используете метод .post(). В качестве второго аргумента вы включаете свойство объекта, которое указывает, каким должен быть новый пост. Еще раз, используйте обратный вызов .then(), чтобы вернуть данные ответа и заменить первое сообщение, которое вы получили, новым сообщением, которое вы запросили. Это очень похоже на метод .get(), но новый ресурс, который вы хотите создать, предоставляется в качестве второго аргумента после конечной точки API.

## Как сделать PUT запрос?
Чтобы обновить данный ресурс, сделайте запрос PUT. В этом случае вы обновите первый пост. Для этого вы снова создадите кнопку. Но на этот раз кнопка вызовет функцию для обновления сообщения:
```jsx
import axios from "axios";
import React from "react";

const baseURL = "https://jsonplaceholder.typicode.com/posts";

export default function App() {
  const [post, setPost] = React.useState(null);

  React.useEffect(() => {
    axios.get(`${baseURL}/1`).then((response) => {
      setPost(response.data);
    });
  }, []);

  function updatePost() {
    axios
      .put(`${baseURL}/1`, {
        title: "Hello World!",
        body: "This is an updated post."
      })
      .then((response) => {
        setPost(response.data);
      });
  }

  if (!post) return "No post!"

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <button onClick={updatePost}>Update Post</button>
    </div>
  );
}
```
В приведенном выше коде вы используете метод PUT от Axios. Как и в случае с методом POST, вы включаете в обновленный ресурс свойства, которые хотите видеть. Опять же, используя обратный вызов .then(), вы обновляете JSX возвращаемыми данными.

## Как сделать DELETE запрос?
Наконец, чтобы удалить ресурс, используйте метод DELETE. В качестве примера удалим первый пост. Обратите внимание, что вам не нужен второй аргумент для выполнения этого запроса:
```jsx
import axios from "axios";
import React from "react";

const baseURL = "https://jsonplaceholder.typicode.com/posts";

export default function App() {
  const [post, setPost] = React.useState(null);

  React.useEffect(() => {
    axios.get(`${baseURL}/1`).then((response) => {
      setPost(response.data);
    });
  }, []);

  function deletePost() {
    axios
      .delete(`${baseURL}/1`)
      .then(() => {
        alert("Post deleted!");
        setPost(null)
      });
  }

  if (!post) return "No post!"

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <button onClick={deletePost}>Delete Post</button>
    </div>
  );
}
```

В большинстве случаев вам не нужны данные, возвращаемые методом .delete(). Но в приведенном выше коде обратный вызов .then() по-прежнему используется для обеспечения успешного разрешения вашего запроса. В приведенном выше коде после удаления сообщения пользователь получает предупреждение об успешном удалении сообщения. Затем данные сообщения удаляются из состояния, устанавливая для него начальное значение null. Кроме того, после удаления сообщения сразу после предупреждающего сообщения отображается текст «Нет публикации».

## Как обрабатывать ошибки в Axios?
А как насчет обработки ошибок с помощью Axios? Что делать, если при отправке запроса произошла ошибка? Например, вы могли передать неправильные данные, сделать запрос не к той конечной точке или иметь сетевую ошибку. Чтобы смоделировать ошибку, вы отправите запрос на несуществующую конечную точку API: /posts /asdf. Этот запрос вернет код состояния 404:
```jsx
import axios from "axios";
import React from "react";

const baseURL = "https://jsonplaceholder.typicode.com/posts";

export default function App() {
  const [post, setPost] = React.useState(null);
  const [error, setError] = React.useState(null);

  React.useEffect(() => {
    // invalid url will trigger an 404 error
    axios.get(`${baseURL}/asdf`).then((response) => {
      setPost(response.data);
    }).catch(error => {
      setError(error);
    });
  }, []);
  
  if (error) return `Error: ${error.message}`;
  if (!post) return "No post!"

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </div>
  );
}
```
В этом случае вместо выполнения обратного вызова .then() Axios выдаст ошибку и запустит функцию обратного вызова .catch(). В этой функции мы берем данные об ошибке и переводим их в состояние, чтобы предупредить пользователя об ошибке. Поэтому, если у нас есть ошибка, мы отобразим это сообщение об ошибке. В этой функции данные об ошибке переводятся в состояние и используются для предупреждения пользователей об ошибке. Поэтому, если есть ошибка, отображается сообщение об ошибке. Когда вы запустите этот код, вы увидите текст «Ошибка: запрос не выполнен с кодом состояния 404».
