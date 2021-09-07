# Виды конструкторов в JS
**Конструктор** - это специальная функция, задача которой заполнить пустой объект свойствами и методами. Иными словами, конструктор - это функция, которая конфигурирует объект для дальнейшего использования.

## Встроенные конструкторы (Built-In Constructors)
```html
new String()    // A new String object
new Number()    // A new Number object
new Boolean()   // A new Boolean object
new Object()    // A new Object object
new Array()     // A new Array object
new RegExp()    // A new RegExp object
new Function()  // A new Function object
new Date()      // A new Date object
```
## Определяемый пользователем конструктор (User-defined Constructor)

Здесь может быть любой конструктор, который захочет написать пользователь, например:
```html
 function Human(firstName, lastName) {
        this.firstName = firstName
        this.lastName = lastName
    }
```
Пользовательские конструкторы обязательно должны содержать ключевое слово «this».
this позволяет сохранять и получать доступ к уникальным значениям создаваемого экземпляра. Экземпляры создаются с помощью ключевого слова «new».
```html
const liza = new Human('Liza', 'Monetochka')
console.log(liza.firstName) // Liza
console.log(liza.lastName) // Monetochka
```
### Зачем используется «new»

Когда мы вызываем функцию конструктора с помощью new, мы автоматизируем следующие действия:

* Создание нового объекта

* Привязку this к объекту

* Объектом прототипа функции конструктора становится свойство __proto__ нового объекта

* Возвращается объект из функции
