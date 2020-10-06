# Running scripts

We've four ways to run a script: <b>interactive</b>, <b>by file</b>, <b>by statement</b> or <b>by project</b>.
<p>

## Interactive

Just call the akumo executable file without any parameter:

```bash
> akumo 
> #akumo interactive mode
> console.log('hello world!')

```

Another example of running interactive way:

```javascript
#akumo interactive mode
function hello(msg){console.log(msg);};
let msg = 'hello world!';
hello(msg)

#after 'enter' the output should be seems as this
hello world!

```
Therefore, as we can see above, on interactive mode if the line ending with ";" then the line content will be stored in the context of one interactive session, and it content will be interpreted just on the next line ending without ";". <br>

So see the example bellow to understanding how clean a context on interactive mode:

```javascript
context.clean()

```

Using the above command we can clean all variables and methods regards a one interactive session.

To ending the interactive mode type: 

```bash
> exit

```

## By file

Firstly we'll create a simple script file with the content bellow:

```bash
console.log('hello world!');

```

Save this file as <b>.js</b>(eg. hello.js) extension.
<p>

To run the script open a terminal and navigate to your <AKUMO_HOME> directory:

```bash
cd <AKUMO_HOME>

```
Then execute:
<p>
<b><i>Window</i></b>

```bash
akumo.exe --input:C:\somefolder\hello.js
//or 
akumo.exe -i:"C:\somefolder with space\hello.js"
```

<b><i>Like Unix</i></b>

```bash
./akumo --input:"/Users/somefolder with space/hello.js"
//or
./akumo -i:/Users/somefolder/hello.js

```

The result it'll be just showing the message <i>hello world</i> on the console.
<p>

## By statement

Now we'll see how run a script by statement, therefore we need run the following command:

<b><i>Window</i></b>

```bash
akumo.exe console.log('hello world')

```

<b><i>Like Unix</i></b>

```bash
./akumo "console.log('hello world\!')"

```

## By project 

We can organize our scripts with a project scope. To do that we need firstly create the project:

```javascript
akumo --create:"My project"


```
The parameter for <b>--create</b> command is the title or name of project itself. After running the command we can see that Akumo had created all project's structure like as this:

```bash
PROJECT_DIR
  |
   -- akumo.json
  |
   -- /ext 
  | 
   -- /log
  |
   -- /script
     |
      __ example.js
  
````
<b>akumo.json</b>
<p>
Its file represents all project's information. The content of this file is like this:

```json
{
  "name": "My project",
  "path": "/Users/guest",
  "log": "/Users/guest/log",
  "script": "/Users/guest/script",
  "ext": "/Users/guest/ext",
  "scripts": [
    {
      "key": "start",
      "value": "console.log('Starting...');"
    },
    {
      "key": "version",
      "value": "console.log('Akumo Platform - v0.0.1');"
    },
    {
      "key": "example",
      "value": "example.js"
    }
  ]
}
  
````
How we can see above the file contain information about the path of the project itself and the: <b>log, ext</b> and <b>script</b> directories. 

### /ext

The <b>/ext</b> dir is the place to put <b>.js </b> files that will be loaded in the <b>bootstrap</b> creating in this way a mechanism to extend the Core API.

### /script

The <b>/script</b> dir is the place to put your own scripts.

### scripts section

Besides the directories paths the <b>akumo.json</b> file has the <b>scripts</b> section. This section is a group of <i>key/value</i> declarations. 

<p>

Basically we've two kind of elements: <b>file</b> and <b>runners</b>. File elements has keys that making reference to a file <i>path</i>. Lets look an example to run a <i>file key element</i>:

```bash
#always run the akumo executable in na dir where there is a akumo.json file
akumo --file:example

#the result will be something like this
hello world example!

```

In the example above we see that we called the file <b>example.js</b> that resides on the <b>/script</b> directory. This file as your name suggest is a simple example of file key element. You can create your own scripts and put on the <i>/script</i> directory. 

<p>
Now we'll see an example of <b>runners elements</b>. Run the command bellow:

```bash
#always run the akumo executable in na dir where there is a akumo.json file
akumo --run:version

#the result will be something like this
Starting...

```

In the same way as the <i>file elements</i> the <i>runners</i> will searching for a key value as the inputed on <b>--run</b> command and then will run, as script, the valeu regard of the <i>key</i>. Thus you can create your owns script to run.



  

