### Extension

Besides the Akumo Core features you can easily extends the Core API or even create your own libraries to enhancement the features.
The main way to accomplish these enhancements is creating reusable scripts files and placed them on the <b>/ext</b> Akumo directory. 

Therefore create a file named <i>myfunc.js</i> with this content:

```javascript
function hello(){
 Console.log('hello world!');

}
```

Then save it file on <i>/ext</i> Akumo installation directory. 
And then run the following command:

```bash
akumo --statement:"hello()"
```
To see examples of 'js' extensions look at <a href="https://github.com/akumoplatform/akumo-js">repository</a> (akumo-commons).
     
<p>

To extend or add Java libraries you need first of all, create the jar (along module.info) and editing the <b>'AKUMO_HOME/conf/akumo.properties'</b> file. So look at this <a href="https://github.com/akumoplatform/akumo-commons">repository</a> (akumo-commons) to see how simple is a java extension and see bellow to check an example of configuration on 'akumo.properties':

```bash
# all keys starting by 'args' will be put on bootstrap's arguments command line.
# --add-modules put here the custom module (a .jar along module-info.class)
args.vm.module.path=--add-modules akumo.commons
# and then open the module to 'com.akumo' module
args.vm.commons=--add-opens akumo.commons/com.akumo.commons=com.akumo

```

Following the above steps you'll be capable to call any Java class in yours scripts.

### Import

To import a .js file inside another one use the Import class. This class has to main methods to import either based on relative path and to import by a absolute path. See the examples:

```bash
Import.abs('/Users/guest/import.js');

Import.rel('import.js');

```

Be aware that relative means that the root of path is based on 'user.dir' and if in this 'user.dir' directory there is a file named 'akumo.json' (akumo project file) then the lookup by the file will following this rule:

```bash
'user.dir' + '/script' (the akumo project pattern to store scripts)

```
Otherwise, if there won't a akumo.json file the lookup will be just from 'user.dir' directory.

### Require

The Akumo Core API make using of CommonJS to import/require files. Therefore we need firstly create a file which hold the functions that we need reuse. So save the bellow content in a file named import.js:

```javascript
exports.hello = function() {
    Console.log('The CommonJS require works well!')
}

exports.doTheSame = function() {
   Console.log('The CommonJS require AGAIN works well!')
}

```

Then to test create a new file where we'll require the above script. See:

```javascript
const x = require('/Users/guest/Documents/import.js')
x.hello();
x.doTheSame();

```

### Using Java Code

We can mixing Java code within our script. See a few examples:

```javascript
java.lang.System.out.println('hello java');

var frame = new javax.swing.JFrame("Akumo with Java");
frame.setSize(200,300);
frame.setVisible(true);

```


### Core API

We decided used a practical approach to showing how Core API works, thus the next topic on this wiki is a bunch of examples following by a short description of it. Enjoy.
<p>