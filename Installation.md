## Download

If you have a git installed you could easily **clone this repository**, otherwise you can download the entire repo like a **.zip file**. You can find the platform available to **Linux**, **MacOs** and **Windows**.

Either if you cloned or download ( _and unzip_ ) the .zip file, you'll see the follow structure:

```bash
akumo
  |
   -- examples
     |
      __ server
  |
   -- ext
  |
  | 
   akumo (.exe)


```

## AKUMO_HOME

Set the **AKUMO_HOME** variable pointing to your installation directory. 
### For Windows users 

If you unzip or clone directory at _"C:\projects"_ 

```bash
set AKUMO_HOME=C:\project\akumo

``` 
Windows users also can use the **akumo.bat** to init the platform, this sometimes could be easier for lesser experienced windows users.

### Like Unix users
If you unzip or clone directory at _"/Users/someone"_ edit the **~/.bash_profile** (it depends on which like unix SO you are using)

```bash
export AKUMO_HOME=/Users/someone/akumo

```
We also highly recommend put this on **PATH** variable.

### Verifying 

Go to **AKUMO_HOME** directory and then type it:

```bash
akumo version
``` 
The expected result will be something like this:

```bash
Akumo Platform v0.1.0
```