### Running scripts

We've two ways to run a script: <b>by file</b> or <b>by statement</b>.
<p>
We are look on these two ways then we need create a simple script file with this content:

```bash
Console.log('hello world!');

```

Save this file as <b>.js</b>(eg. hello.js) extension.
<p>
To run the script open a terminal and navigate to your <HOME_AKUMO> directory:

```bash
cd <AKUMO_HOME>

```
Then execute:
<p>
<b><i>Window</i></b>

```bash
akumo run --input:C:\somefolder\hello.js
```
<b><i>Like Unix</i></b>

```bash
./akumo run --input:/Users/somefolder/hello.js

```

The result it'll be just showing the message <i>hello world</i> on the console.
<p>
Now we'll see how run a script by statement, therefore we need run the following command:

<b><i>Window</i></b>

```bash
akumo run --statement:"Console.log('hello world!');"
```

<b><i>Like Unix</i></b>

```bash
./akumo run --statement:"Console.log('hello world!');"

```
