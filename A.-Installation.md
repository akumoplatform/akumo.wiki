## Download

First of all we need download the binaries. Choose the file based on Operation System, nowadays we have three options: 
<p>
<b>
Mac<br>
Linux<br>
Windows<br>
</b>
</p>

After downloaded decompress the file and we also suggested the creation of a environment variable named:

```bash
export AKUMO_HOME=<the_installation_dir>

# windows users
set AKUMO_HOME=<the_installation_dir>
```

As we can see the value of that variable should be the Akumo Platform directory of installation. Furthermore you can put this variable on your <b>SO PATH</b> variable.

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
the place to put the extension files.<br><br>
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

