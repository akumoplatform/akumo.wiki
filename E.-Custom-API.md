# Creating your own API

One of key feature of Akumo is how easily you can extends or creating you own customize API.
<p>

Whether your intend is create a global scope API then put our it on <b>/ext</b> directory on AKUMO_HOME (installation directory). Otherwise put the code on <b>/ext</b> directory on ROOT directory of each project whom you want add the API access.
<p>
To show you how easy is extend or create your API see the simple example bellow:


```javascript
//save on a file named date.js
function date(){
    return java.time.LocalDate;
   
}

var date = date();

//example of usage
Console.log(date.now().plusDays(15));

Console.log(date.parse("2016-06-12").getDayOfWeek());

```

Putting this code on <i>/ext</i> of one project every time when you run a script it will could make use of that functions placed on date.js 