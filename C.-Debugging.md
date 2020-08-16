### How debugging 

So debugging script's is easy like all the other features on the platform. Firstly create a file with the following content:

```javascript
let x = 7;
let y = 4;

console.log('starting script..');

function sum(v1, v2){
 console.log(v1 + v2);
}

debug();

console.log('scripting mode again...');

x = 19;

debug();

console.log('after second calling debug...');
```

Named it file as 'example.js' and then execute it:

```bash
./akumo -i:example.js

```

Did you realized that we are calling the debug calling the 'debug()' function? So cause it when you running the command above the application will enter on debug mode. Now to playing with debug mode type on the terminal:

```bash
> run:sum(x,y)      
> 11.0

```
To exit from debug mode:

```bash
> stop:

```