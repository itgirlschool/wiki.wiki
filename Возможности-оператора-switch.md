Оператор **switch** удобно использовать для случаев, когда нам нужно сравнить несколько кейсов, чтобы не устраивать многоступенчатые if else. 
Классический пример - выводить название дня недели в зависимости от значения date.getDay(). Или, еще интереснее, выводить название месяца в зависимости от значения date.getMonth(), ведь тогда количество case возрастет от 7 до 12. Но что, если нам нужны **кейсы-условия**? Что, если **нужно** делать кейсом не значение, а **логическое выражение**? Такое тоже возможно. Главное отличие: в параметры нужно записать **true**

Допустим, <s>мы увлеклись возрастной психологией</s> наш заказчик хочет скрипт, который показывает возрастной период, если ввести возраст. Реализация может быть вот такой:

HTML:

`<p>Введите возраст и узнайте, в каком ворзастном периоде он расположен`
        `(согласно теории психосоциального развития Эрика Эриксона).</p>`

    <input type="text" placeholder="10" id="userAge">

    <button type="button" id="getAge">Click!</button> 

***

SCRIPT:

`  
    let userAge;

    let result = "";

    let button = document.querySelector("#getAge");

    button.addEventListener("click", function() {

        userAge = Number(document.querySelector("#userAge").value);

    switch(true) {

        case userAge <= 1:
            result = "Младенчество";
            break;

        case userAge >1 && userAge <= 3:
            result = "Раннее детство";
            break;

        case userAge > 3 && userAge <= 7:
            result = "Дошкольный возраст";
            break;

        case userAge > 7 && userAge <= 12:
            result = "Школьный возраст";
            break;

        case userAge > 13 && userAge <= 19:
            result = "Юность";
            break;

        case userAge > 19 && userAge <= 39:
            result = "Молодость";
            break;   
            
        case userAge > 40 && userAge <= 60:
            result = "Зрелость";
            break;  
            
        case userAge > 61:
            result = "Старость";
            break;
        
        default:
            result = "Ой, вы что-то странное ввели";
        
    }
    alert(result);
    });`