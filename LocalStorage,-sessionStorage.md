# LocalStorage и sessionStorage


 - localStorage (локальное хранилище) и sessionStorage (сессионное хранилище) позволяют хранить пары ключ/значение в браузере.

Данные, которые в них записаны, сохраняются после обновления страницы, но стираются после закрытия окна браузера (в случае sessionStorage) и хранятся бессрочно (при использовании localStorage). 

**Методы localStorage**

![](https://snipp.ru/uploads/contents/2021-01-2912-24-46.png)

* setItem() — добавляет пару ключ/значение в локальное веб-хранилище

`localStorage.setItem('pet', 'Барсик');`

* getItem() — получает значение по ключу

`localStorage.getItem('pet');`

* removeItem() — удаляет элемент по ключу

`localStorage.removeItem('pet');`

* clear() — очищает хранилище

`localStorage.clear();`


**!для sessionStorage методы аналогичные!**

_И ключ и значение должны быть строками, поэтому при записи объекта или массива в хранилище, нужно сначала превратить их в строки._




