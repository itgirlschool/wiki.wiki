# Использование хука useEffect на примере

## Теория
Хук useEffect решает задачи всех используемых в примере методов жизненного цикла (componentDidMount, componentDidUpdate, и componentWillUnmount). Какие параметры принимает useEffect и с какими условиями его можно вызывать?

Первым параметром данного хука является функция, в которой инициализируется логика эффекта. 

```jsx
useEffect(() => { 
  console.log('render')
});
```
В этой функции можно написать код, который будет выполнятся при рендере функционального компонента. Запись в примере выше будет аналогична вызову componentDidUpdate в React классе.

Вторым параметром useEffect является массив с зависимостями, главная цель которого следить за обновлениями в состоянии и при их изменении перерендеривать компонент (соотвественно снова вызывать useEffect). Если оставить массив пустым, то useEffect будет вызываться один раз после успешного добавления компонента (данная логика повторяет работу componentDidMount).

```jsx
useEffect(() => {
	console.log('mounted')
}, []);
```

Для того, чтобы воспроизвести в useEffect работу componentWillUnmount, требуется вернуть функцию из функции, где описывается логика событий, происходящих после удаления компонента. 

```jsx
useEffect(() => {
  return () => {
    console.log('will unmount');
  }
}, []);
```
## Использование useEffect

В данном примере реализован вывод координат мыши с расчетом времени движения указателя мыши по экрану. Также имеется дополнительное условие, которое будет срабатывать, если указатель находится на одинаковом расстоянии по x и y от левого верхнего угла экрана браузера.

В componentDidMount мы добавляем событие mousemove в виде функции mouseMoveHandler, в которой мы будем присваивать текущие координаты мыши. Условие проверки изменения координат в componentDidUpdate позволяет менять состояние счётчика при движении мыши. Таким образом, когда мы двигаем курсор, счетчик будет «наматывать» свое значение. Для расчета позиции двух точек был использован getDerivedStateFromProps (можно перенести данный код в componentDidUpdate), в котором мы просто сравниваем координаты x и y. Если они равны, то мы обновляем состояние и добавляем новое значение cross. 

В componentWillUnmount происходит удаление подписки на событие mousemove из DOM.

```jsx
export default props => {
  const [x, setX] = useState(0);
  const [y, setY] = useState(0);
  const [moveCount, setMoveCount] = useState(0);
  const [cross, setCross] = useState(0);

return (
  <div>
      <p>
        Координаты мыши: {x}, {y}
      </p>
      <p>
	Счетчик движения мыши: {moveCount} сек
	</p>
      <p>
        Позиция пересечения двух точек: {cross}, {cross}
      </p>
    </div>
)}
```
Вызовем обработчик события мыши, когда компонент будет добавлен в DOM и удалим его, когда компонент будет удален. При перемещении мыши будем устанавливать новые координаты.

```jsx
export default props => {
  const [x, setX] = useState(0);
  const [y, setY] = useState(0);
  const [moveCount, setMoveCount] = useState(0);
  const [cross, setCross] = useState(0);

  const mouseMoveHandler = event => {
    setX(event.clientX);
    setY(event.clientY);
  };

  useEffect(() => {
    console.log("componentDidMount");
    document.addEventListener("mousemove", mouseMoveHandler);
    return () => {
      console.log("componentDidUnmount");
      document.removeEventListener("mousemove", mouseMoveHandler);
    };
  }, []);

  return (
    <div>
      <p>
        Координаты мыши: {x}, {y}
      </p>
      <p>
	Счетчик движения мыши: {moveCount} сек
      </p>
      <p>
        Позиция пересечения двух точек: {cross}, {cross}
      </p>
    </div>
  );
};
```
Осталось добавить логику со счётчиком движения мыши и позиции пересечения двух точек. Для удобства напишем useEffect еще два раза. В первом вызове укажем условие, где координата x === y, добавим x в cross, как точку пересечения двух осей.

```jsx
useEffect(() => {
    console.log("componentDidUpdate");
    if (x === y) {
      setCross(x);
    }
});
```

Во втором useEffect добавим конечным параметром массив с зависимостями x и y. Внутри функции первого параметра вызовем setMoveCount, который будет добавлять +1 каждый раз при изменении координат (x,y) указателя мыши.

```jsx
useEffect(() => {
   setMoveCount(moveCount => moveCount + 1);
}, [x, y]);
```

Посмотрим что у нас получилось в финальной версии кода:
```jsx
export default props => {
  const [x, setX] = useState(0);
  const [y, setY] = useState(0);
  const [moveCount, setMoveCount] = useState(0);
  const [cross, setCross] = useState(0);

  const mouseMoveHandler = event => {
    setX(event.clientX);
    setY(event.clientY);
  };

  useEffect(() => {
    console.log("componentDidUpdate");
    if (x === y) {
      setCross(x);
    }
  });

  useEffect(() => {
    console.log("componentDidMount");
    document.addEventListener("mousemove", mouseMoveHandler);
    return () => {
      console.log("componentDidUnmount");
      document.removeEventListener("mousemove", mouseMoveHandler);
    };
  }, []);

  useEffect(() => {
    setMoveCount(moveCount => moveCount + 1);
  }, [x, y]);

  return (
    <div>
      <p>
        Координаты мыши: {x}, {y}
      </p>
      <p>Счетчик движения мыши: {moveCount} сек</p>
      <p>
        Позиция пересечения двух точек: {cross}, {cross}
      </p>
    </div>
  );
};
```
