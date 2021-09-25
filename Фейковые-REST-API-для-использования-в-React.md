# 1. [Mirage JS](https://miragejs.com/)
Преимущества Mirage Js: 
* Mirage запускается в браузере вместе с кодом внешнего интерфейса, поэтому запустить его в среде разработки и использовать для выполнения тестов на серверах CI (серверах непрерывной интеграции) проще - никаких дополнительных процессов для управления или сброса. 
* Mirage поддерживает полную ссылочную целостность через свой ORM(Object-Relational Mapping, объектно-реляционное отображение, или преобразование) и управляет внешними ключами всех ваших ресурсов, даже когда ваше приложение изменяет данные. 
* Mirage сбрасывает свое состояние при каждой перезагрузке браузера, что может быть палкой о двух концах, но часто это то, что вам нужно для разработки и тестирования. (Вы можете использовать localStorage, если хотите добавить в Mirage временную сохраняемость.) 
* Mirage работает с GraphQL или любым другим форматом API.

***

Видео об использовании есть на официальном [сайте](https://miragejs.com/).
А также на ютуб: 
1. [Mirage Js for React](https://www.youtube.com/watch?v=Xw3K6Kk5Npw&t=669s&ab_channel=Classsed)
2. [Domain Modeling with Mirage Js](https://www.youtube.com/watch?v=kKV7zQRZPSY&ab_channel=SamSelikoff)

# 2. [JSON Server](https://github.com/typicode/json-server)
Преимущества JSON Server: 
* Это настоящий сервер, поэтому вы можете использовать вкладку сети в инструментах разработки и других HTTP-инструментах, таких как Paw или curl, для отправки запросов и проверки ответов. 
* Он написан на node и express, поэтому вы получаете всю мощь экосистемы node. 
* Он имеет стандартные реализации фильтрации и сортировки. 
* Более популярный.

***

Об использовании можно почитать на официальном [сайте](https://github.com/typicode/json-server).
А также на ютуб: 
1. [Full React Tutorial #16 - Using JSON Server](https://www.youtube.com/watch?v=eao7ABGFUXs&ab_channel=TheNetNinja)
2. [Тестовое задание на frontend разработчика (React JS). Создаем свой JSON сервер](https://www.youtube.com/watch?v=RtqUUxL8MlE&ab_channel=codedd3)
3. [Up & Running with JSON Server (Part 1)](https://www.youtube.com/watch?v=mAqYJF-yxO8&ab_channel=TheNetNinja)

# 3. [MSW](https://github.com/mswjs/msw)
Основное преимущество использования MOCK Service Worker заключается в том, что запросы отображаются на вкладке Network в DevTools - это настоящие HTTP-запросы с точки зрения браузера. Это приближает опыт разработчика к анализу ответов от MSW к взаимодействию с реальным серверным API.
Преимущества MSW: 
* Он может работать в ноде, что означает, что ваши макеты могут использоваться в среде нода, отличном от браузера. Mirage также работает в узле, но только в среде, подобной браузеру (то есть при наличии чего-то вроде jsdom, которые настраивают для вас такие инструменты, как Jest). 
* У него есть собственные API, которые помогут вам смоделировать GraphQL.

***

Об использовании можно почитать на официальном [сайте](https://github.com/mswjs/msw).
А также на ютуб: 
1. [React Testing Library - Mock API Calls - Mock Service Worker (msw)
](https://www.youtube.com/watch?v=oMv2eAGWtZU&ab_channel=TechCheck)
2. [Mock Service Worker Tutorial | How to Mock Network Requests
](https://www.youtube.com/watch?v=V-CKjACOfmc&ab_channel=RedhwanNacef)
