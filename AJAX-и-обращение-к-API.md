Для выполнения AJAX-запросов к серверу можно использовать встроенный в браузер метод window.fetch или любую AJAX-библиотеку, например Axios или jQuery AJAX. 

AJAX-запрос делается в componentDidMount, после получения данных необходимо вызвать setState, чтобы передать их компоненту.
В функциональных компонентах запрос делается в useEffect, и далее через useState данные присваиваются переменной.

Пример с хуками: 

     function MyComponent() {
       const [error, setError] = useState(null);
       const [isLoaded, setIsLoaded] = useState(false);
       const [items, setItems] = useState([]);

       // Примечание: пустой массив зависимостей [] означает, что
       // этот useEffect будет запущен один раз
       // аналогично componentDidMount()
       useEffect(() => {
         fetch("https://api.example.com/items")
           .then(res => res.json())
           .then(
             (result) => {
               setIsLoaded(true);
               setItems(result);
             },
              // Примечание: важно обрабатывать ошибки именно здесь, а не в блоке catch(),
              // чтобы не перехватывать исключения из ошибок в самих компонентах.
             (error) => {
               setIsLoaded(true);
               setError(error);
             }
           )
       }, [])

       if (error) {
         return <div>Ошибка: {error.message}</div>;
       } else if (!isLoaded) {
         return <div>Загрузка...</div>;
       } else {
         return (
           <ul>
             {items.map(item => (
               <li key={item.id}>
                 {item.name} {item.price}
              </li>
             ))}
           </ul>
         );
       }
     }


