## Understanding 

When you install (unzip or clone) the Akumo you'll see the following structure (windows style):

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
### examples

Here you can find examples of scripts to different tasks for whom Akumos could be used. Also we have the server folder that contains a **Springboot** application to use as a **Mock Application** in our tests. 

### ext

Every script that reside here will be loaded along the platform and will be possible use them in yours own scripts. They will be loaded for every script that you run.

### akumo (.exe)

It's the entry point for the Compiler, that is, you need use this .exe for running yours scripts.

