# Download

First of all we need download the binaries. Choose the file based on Operation System, nowadays we have three options: 
<p>
<b>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/mac/akumo-mac.tar.gz">Mac</a><br>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/linux/akumo-linux.tar.gz">Linux</a><br>
<a href="https://github.com/akumoplatform/akumo/raw/master/bin/win/akumo-win.zip">Windows</a><br>
</b>
</p>

After downloaded and decompress the file we suggested the creation of an environment variable named AKUMO_HOME. This variable need has the value of root installation directory (where we find the akumo (<i>.ex</i>) binary file). <b>For windows users is mandatory set the AKUMO_HOME variable</b>, see the code bellow:

```bash
export AKUMO_HOME=<the_installation_dir>

# windows users
set AKUMO_HOME=<the_installation_dir>
```

As we can see the value of that variable should be the Akumo Platform installation directory. Furthermore you can put this variable on your <b>PATH</b> variable, doing it you'll be capable to call akumo executable file anywhere in your SO.

```bash
PATH=$PATH:$AKUMO_HOME

#windows users
PATH=%PATH%;%AKUMO_HOME%
```

### Structure

After decompress you'll see the follow structure:

```bash
AKUMO_HOME
  |
   -- akumo
  |
   -- /bin 
  | 
   -- /conf
  |
   -- /ext
     |
      __ /java
  |
   -- /include
  |
   -- /lib
````
<b>akumo</b>: 
the executable file.<br><br>
<b>/bin</b>: 
the binaries folder.<br><br>
<b>/conf</b>: 
the configuration files.<br><br>
<b>/ext</b>: 
the place to put the global scope extension files. The root place directory place is for .js files and /java is for java extensions. <b>By the way, java extensions just work with global scope.</b><br><br>
<b>/include</b>: 
the native code auxiliary files using by platform.<br><br>
<b>/lib</b>: 
libraries used by platform.<br><br>

Among this directories and file the two most important for the user are the executable file (akumo) and the /ext folder.
<p>
The executable file is the entry point to running scripts and others features of the platform.
</p>
<p>
In its turn the <b>/ext</b> folder is the place where you'll put yours own <b>.js</b> files to extend the API. Thus on the bootstrap all files placed there will be <b>loaded along the Akumo core scripts</b>.
<p>
Be aware that /ext folder has global scope whether you are looking for local or per project extension files you need use the /ext directory of your project instead of use the /ext directory of akumo's installation.
<p>
To know more about projects scope look at <a href="https://github.com/akumoplatform/akumo/wiki/B.-Running">running</a> wiki page.

