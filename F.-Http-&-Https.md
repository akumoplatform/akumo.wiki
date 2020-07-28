### Http & Https

With Akumo Core API you can easily make a http or https connection. See the below example:

```javascript
//make the connection
var http = http().url('http://example.com/');

//make request and storing the result
var response = http.get();

Console.log(response);

``` 
To https is very similar whit the above example. See:

```javascript
var https = https().url('https://github.com');

var response = https.get();
Console.log(response);

``` 

### IO

Write and read files are so simply. See the bellow example:

```javascript
//write a file
IO.write().content('hello World').path('/Users/guest/Documents/test.txt').exec();

//read
var content = IO.read().path('/Users/guest/Documents/test.txt').exec();

//showing the content
Console.log(content);

```

### Process

We can running any OS process just passing the right parameters. See how simple this is:

```javascript

var processVar = process();
var result = processVar.args(['ls','-la']).base('/Users').exec();
Console.log(result.raw);

var see = process().args(['java','-version']).type('x').exec();
Console.log(see.raw);

//pay attention here you need have the print.jnlp in /Users dir
var processVar = process();
var result = processVar.args(['javaws','print.jnlp']).base('/Users').exec();
Console.log(result.raw);

```

### Schedule

To schedule a work use the code bellow:

```javascript
var processVar = process().args(['ls','-la']);

var success = function(result){Console.log('success: ' + result);}
var error = function(result){Console.log('error: ' + result);}

schedule(success, error, 1000, processVar);

wait(20000);

```

