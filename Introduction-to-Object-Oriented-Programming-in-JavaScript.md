## As JavaScript is widely used in Web Development, in this article we would explore some of the Object Oriented mechanism supported by JavaScript to get most out of it. Some of the common interview question in JavaScript on OOPS includes,- “How Object-Oriented Programming is implemented in JavaScript? How they differ from other languages? Can you implement Inheritance in JavaScript and so on…”

### There are certain features or mechanisms which makes a Language Object-Oriented like: 
 
* Object
* Classes
* Encapsulation
* Inheritance

Let’s dive into the details of each one of them and see how they are implemented in JavaScript.

### 1. Object– 
An Object is a unique entity which contains property and methods. For example “car” is a real life Object, which have some characteristics like color, type, model, horsepower and performs certain action like drive. The characteristics of an Object are called as Property, in Object Oriented Programming and the actions are called methods. An Object is an instance of a class. Objects are everywhere in JavaScript almost every element is an Object whether it is a function,arrays and string. 
Note: A Method in javascript is a property of an object whose value is a function. 
Object can be created in two ways in JavaScript: 
### * Using an Object Literal 
`
//Defining object
let person = {
    first_name:'Mukul',
    last_name: 'Latiyan',
  
    //method
    getFunction : function(){
        return (`The name of the person is 
          ${person.first_name} ${person.last_name}`)
    },
    //object within object
    phone_number : {
        mobile:'12345',
        landline:'6789'
    }
}
console.log(person.getFunction()); 
console.log(person.phone_number.landline);
`
### * Using an Object Constructor: 
 
`
//using a constructor
function person(first_name,last_name){
   this.first_name = first_name;
   this.last_name = last_name;
}
//creating new instances of person object
let person1 = new person('Mukul','Latiyan');
let person2 = new person('Rahul','Avasthi');
  
console.log(person1.first_name);
console.log(`${person2.first_name} ${person2.last_name}`);`

### * Using Object.create() method: The Object.create() method creates a new object, using an existing object as the prototype of the newly created object. 
 
`// Object.create() example a
// simple object with some properties
const coder = {
    isStudying : false,
    printIntroduction : function(){
        console.log(`My name is ${this.name}. Am I 
          studying?: ${this.isStudying}.`)
    }
}
// Object.create() method
const me = Object.create(coder);
  
// "name" is a property set on "me", but not on "coder"
me.name = 'Mukul'; 
  
// Inherited properties can be overwritten
me.isStudying = true; 
  
me.printIntroduction(); `

### 2. Classes– Classes are blueprint of an Object. A class can have many Object, because class is a template while Object are instances of the class or the concrete implementation. 
Before we move further into implementation, we should know unlike other Object Oriented Language there is no classes in JavaScript we have only Object. To be more precise, JavaScript is a prototype based object oriented language, which means it doesn’t have classes rather it define behaviors using constructor function and then reuse it using the prototype. 
Note: Even the classes provided by ECMA2015 are objects.

`// Defining class using es6
class Vehicle {
  constructor(name, maker, engine) {
    this.name = name;
    this.maker =  maker;
    this.engine = engine;
  }
  getDetails(){
      return (`The name of the bike is ${this.name}.`)
  }
}
// Making object with the help of the constructor
let bike1 = new Vehicle('Hayabusa', 'Suzuki', '1340cc');
let bike2 = new Vehicle('Ninja', 'Kawasaki', '998cc');
  
console.log(bike1.name);    // Hayabusa
console.log(bike2.maker);   // Kawasaki
console.log(bike1.getDetails());`