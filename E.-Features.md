### Learn by Examples

We decided create topics based on practical examples to present the <b>Akumo Platform features</b>. Thus the nexts wiki's topics are divided in the way to present the main features.
<p>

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