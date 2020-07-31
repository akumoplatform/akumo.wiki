### Http & Https

With Akumo Core API you can easily make a http or https connection. See the example:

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

Write and read files are so simply. See the example:

```javascript
//write a file
IO.write().content('hello World').path('/Users/guest/Documents/test.txt').exec();

//read
var content = IO.read().path('/Users/guest/Documents/test.txt').exec();

//showing the content
Console.log(content);

```

The backslash need be escaping on Windows like this:

```javascript
IO.write().content('hello World').path('C:\\guest\\Documents\\test.txt').exec();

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

### Tasks

Tasks could be used to execute parallel unit of work. Tasks run in a process apart to the main script process.


```javascript
var work = task(function(){
 wait(1000);
 Console.log('task...' + (x + 10));
 Console.log(System.isWindows());

 System.exit();

});
var x = 10;

Console.log('first flow: ' + x);
sleep();

```
Be aware that in above example we see besides the Task feature also same other important methods and classes like as System class and sleep method.

### Watching a directory changing

Frequently used to batch process the directories monitoring is so easy. See the example:

```javascript
var create = function(fileName){Console.log('created: ' + fileName);}
var modify = function(fileName){Console.log('modified: ' + fileName);}
var remove = function(fileName){Console.log('deleted: ' + fileName);}

watcher(create, modify, remove, '/Users/guest/Documents');

wait(2000000);

```
### Using Java

We can mixing Java code within our script like this:

```javascript
java.lang.System.out.println('hello java');

var frame = new javax.swing.JFrame("Akumo with Java");
frame.setSize(200,300);
frame.setVisible(true);

```


 


