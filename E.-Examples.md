We decided split this section in three parts that regard to three levels of complexity. 

Firstly we goes see the most basic tasks then we'll moving to the most complex examples. Thus let's go.

## Security

This example show us the use of some security features of the platform. Sometimes in our script we need put some literal values regard sensitive datas as password, user names and so on. To minimize it **Akumo** has a class based on **key/value pairs** where we can store this sensitive datas.

### /examples/security/script.js
```javascript
let context = new Context();
    
context.setProperty('gmail.user', 'akumo');
context.setProperty('gmail.password', 'password');

console.log(`The value stored on gamil.user key: ${context.getProperty('gmail.user')}`);
```
This values are persisted in a file system so you can reuse across yours scripts.<br>
If we try add an existente key it will be replaced. 
