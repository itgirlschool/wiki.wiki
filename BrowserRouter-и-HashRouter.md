# BrowserRouter и HashRouter

Любая маршрутизация начинается с роутера. Для веб-проектов `react-router-dom` предоставляет `<BrowserRouter>` и `<HashRouter>.` Основное отличие между ними состоит в способе хранения URL и взаимодействия с сервером.

## BrowserRouter

Использует [API истории браузера](https://developer.mozilla.org/ru/docs/Web/API/History_API) (`popstate` , `replaceState` а также методы `pushState`) также не поддерживает старые браузеры (IE 9 и ниже)

```jsx
<BrowserRouter
  basename={optionalString}
  forceRefresh={optionalBool}
  getUserConfirmation={optionalFunc}
  keyLength={optionalNumber}
>
  <App />
</BrowserRouter>

```

`basename` - Базовый путь для всех локаций.

Пример:

```jsx
<BrowserRouter basename="/technologies">
    <Link to="/js"/> // рендерит <a href="/technologies/js">
    <Link to="/python"/> // рендерит  <a href="/technologies/python">
</BrowserRouter>

```

---

`getUserConfirmation` - Функция используется для подтверждения навигации. Вы можете использовать эту опцию, когда у вас есть `<MemoryRouter>` непосредственно с `<Prompt>`.

Грубо говоря,когда не надо дать пользователю перейти со страницы (например форму начал заполнять и бросил).

---

`forceRefresh` - Если значение будет `true`, `router` будет полностью обновлять страницы каждый раз, когда вы переходите по ним.

---

`keyLength` - Определяет, какой длины должен быть свойство `location.key`, значение по умолчанию 6.

`<BrowserRouter>` использует обычные URL. В этом случае URL выглядят как обычно, но требуется определенная настройка сервера. В частности, сервер должен обслуживать все страницы, используемые на клиенте. `Create React App` поддерживает это из коробки в режиме разработки и содержит инструкции для правильной настройки сервера.

## HashRouter

использует `hash` в `URL` ( `window.location.hash` ) для манипуляции роутами

```jsx
<HashRouter
  basename={optionalString}
  getUserConfirmation={optionalFunc}
  hashType={optionalString}
>
  <App />
</HashRouter>

```

`hashType` - Тип кодирования для использования в `window.location.hash`. Доступные значение `slash` , `noslash` и `hashbang`.

- `slash` - Создает хеш типо `#/` также `#/main/profile`
- `noslash` - Создает хеш типо `#` также `#main/profile`
- `hashbang` - Третий вариант устарел и не поддерживаетcя Google-ом.

`<HashRouter>` хранить текущую локацию в хэш-части URL (после символа "#"), поэтому URL выглядит примерно так: [http://example.com/#/your/page](http://example.com/#/your/page). Поскольку хэш не отправляется серверу, его специальная настройка не требуется.