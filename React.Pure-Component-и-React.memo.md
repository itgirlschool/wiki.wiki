# React.Pure Component и React.memo

# `React.PureComponent`

`React.PureComponent` похож на [React.Component](https://ru.reactjs.org/docs/react-api.html#reactcomponent). Отличие заключается в том, что [React.Component](https://ru.reactjs.org/docs/react-api.html#reactcomponent) не реализует [shouldComponentUpdate()](https://ru.reactjs.org/docs/react-component.html#shouldcomponentupdate), а `React.PureComponent` реализует его поверхностным сравнением пропсов и состояния.

Если метод `render()` вашего React-компонента всегда рендерит одинаковый результат при одних и тех же пропсах и состояниях, для повышения производительности в некоторых случаях вы можете использовать `React.PureComponent`.

В исходниках React при условии, что компонент является «Pure», и проводится такая проверка:

```jsx
if (this._compositeType === CompositeTypes.PureClass) {
 shouldUpdate = !shallowEqual(prevProps, nextProps) || ! shallowEqual(inst.state, nextState);
}

```

Использование shallowEqual говорит о том, что происходит неглубокая проверка props и state, так что сравнение не будет происходить по глубоко вложенным объектам, массивам.

> Метод shouldComponentUpdate() базового класса React.PureComponent делает только поверхностное сравнение объектов. Если они содержат сложные структуры данных, это может привести к неправильной работе для более глубоких различий (то есть, различий, не выраженных на поверхности структуры). Наследуйте класс PureComponent только тогда, когда вы ожидаете использовать простые пропсы и состояние, или используйте forceUpdate(), когда знаете, что вложенные структуры данных изменились. Также подумайте об использовании иммутабельных объектов, чтобы упростить процесс сравнения вложенных данных.Кроме того, метод shouldComponentUpdate() базового класса React.PureComponent пропускает обновление пропсов для всего поддерева компонентов. Убедитесь, что все дочерние компоненты также являются «чистыми».
> 

---

# `React.memo`

`const MyComponent = React.memo(function MyComponent(props) {
  /* рендер с использованием пропсов */
});`

`React.memo` — это [компонент высшего порядка](https://ru.reactjs.org/docs/higher-order-components.html).

Если ваш компонент всегда рендерит одно и то же при неменяющихся пропсах, вы можете обернуть его в вызов `React.memo` для повышения производительности в некоторых случаях, мемоизируя тем самым результат. Это значит, что React будет использовать результат последнего рендера, избегая повторного рендеринга.

`React.memo` затрагивает только изменения пропсов. Если функциональный компонент обёрнут в `React.memo` и использует [useState](https://ru.reactjs.org/docs/hooks-state.html), [useReducer](https://ru.reactjs.org/docs/hooks-reference.html#usereducer) или [useContext](https://ru.reactjs.org/docs/hooks-reference.html#usecontext), он будет повторно рендериться при изменении состояния или контекста.

По умолчанию он поверхностно сравнивает вложенные объекты в объекте `props`. Если вы хотите контролировать сравнение, вы можете передать свою функцию сравнения в качестве второго аргумента.

`function MyComponent(props) {
  /* рендер с использованием пропсов */
}
function areEqual(prevProps, nextProps) {
  /*
  возвращает true, если nextProps рендерит
  тот же результат что и prevProps,
  иначе возвращает false
  */
}
export default React.memo(MyComponent, areEqual);`

Этот метод предназначен только для **[оптимизации производительности](https://ru.reactjs.org/docs/optimizing-performance.html).** Не полагайтесь на него, чтобы «предотвратить» рендер, так как это может привести к ошибкам.

> В отличие от метода shouldComponentUpdate() для классовых компонентов, функция areEqual возвращает true, если пропсы равны, и значение false, если пропсы не равны. Это обратные значения для shouldComponentUpdate.
>