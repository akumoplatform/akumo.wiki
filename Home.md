# Akumo Platform Wiki

The propose of this Wiki is help on understanding of <b>Akumo Platform</b> cover topics since download, installation and much more.

<p>
Any feedback could be made by email:
</p>
<p>
<b><i>akumoplatform@gmail.com</i></b>

# Download

First of all we need download the binaries. Choose the file based on Operation System, nowadays we have three options: 
<p>
<b>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/mac/akumo-mac.tar.gz">Mac</a><br>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/linux/akumo-linux.tar.gz">Linux</a><br>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/win/akumo-win.zip">Windows</a><br>

</b>
</p>

After downloaded and decompress the file we suggested either create the $AKUMO_HOME variable pointing to the Akumo's installation directory and put the $AKUMO_HOME on the <b>PATH</b> variable, doing it you'll be capable to call akumo executable file anywhere in your SO.

```bash
export AKUMO_HOME=/home/user/akumo-mac

#windows users
set AKUMO_HOME=C:\programs\akumo-win
```

```bash
PATH=$PATH:$AKUMO_HOME

#windows users
PATH=%PATH%;%AKUMO_HOME%
```

# Running scripts

We've three ways to run a script: <b>interactive</b>, <b>by file</b> and <b>by statement</b>.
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
Therefore, as we can see above, on interactive mode if the line ending with ";" the line content will be stored in the context of one interactive session. Otherwise to run the statements the line needed be ending without ";". <br>

To clean the interactive context on interactive mode:

```javascript
Context.clean()

```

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


  









