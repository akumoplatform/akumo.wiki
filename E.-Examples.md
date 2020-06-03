### Introduction 
We decided split this section in three parts that regard to three levels of complexity.<br>
Most of time to run the scripts you need just run a command like this:

```bash
akumo run --input:/putHereThePathOfAkumoHomeUser/example/something/script.js
```
 
<br>
Firstly we goes see the most basic tasks and progressively we goes moving to the most complex examples.

### Index of Examples
1. [Security](https://github.com/akumoplatform/akumo/wiki/E.-Examples/_edit#security)
2. [Https and Process](https://github.com/akumoplatform/akumo/wiki/E.-Examples#https-and-process)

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
Important notice that if we try add an existente key it will be replaced for the new adding value. <br>

## Https and Process

<p>This example is a little bit more complex than one we saw before. Here we'll handle with REST calls, database access and containers.</p>
To run this script we are using a simple Spring boot application, here simple means almost naive it is for sake of learning.
<p>
This simple spring-boot application could be split in much lesser pieces, like in a microservice approach, but again for simplicity we put all in one .jar application.
</p>
<p>
Firstly this script will populate two endpoints (that could be split each one in separate and isolated pieces in a more complex and real world example) to create either Customer and Products, we are using the class Https to do that. 
</p>
<p>
Then after we will make, through the Https class, one order and create a loop conditional searching on a Postgres Database verifying wether the payment was done.
</p>

Also here we need some pre-requisites to run it:
<br>
1. Firstly the needed either have **JAVA** (at least 8) and **maven** installed. 
2. **Docker** and **Docker-Compose** running

Filled these requirements the next step is navigate to _'<AKUMO_HOME>/examples/server'_ folder and type it:

```bash
docker-compose up -d
```
After we need get up one Spring-boot application:

```bash
mvn clean install
```
And then: 

```bash
java -jar ./target/server.jar
```
If everything is ok the next step is easier:

```bash
akumo run --input:/User/someone/akumo/examples/httpsAndDocker/script.js
```
Now let's take a closer at the script:

### /examples/httpsAndDocker/script.js
```javascript
Import.rel('/examples/httpsAndDocker/functions.js');

console.time();

let tokenizer = new Tokenizer();
let context = setContext();
let https = setUp();

createData();

let orderResponse = makeAnOrder();
let dockerLsResult = new Process().args(['docker', 'ps']).run(tokenizer.simple);

print(dockerLsResult.rows);

let postgresProcess = buildPostgresProcess();
while (true) {
    if (postgresProcess.run(tokenizer.simple).rows.length >= 4) {
        console.log('payment success...');
        break;

    }

}
console.timeLog();

```
<p>
In the first line we can see the use of Import class. Basically this class has to kind of imports: <b>absolute</b> and <b>relative</b>, these methods are implemented in <i>abs('path')</i> and <i>rel('path')</i> respectively. 
Where relative is always from <b>AKUMO_HOME</b> variable. </p>

How we can see in this script we are importing a file from a relative path.
```javascript
Import.rel('/examples/httpsAndDocker/functions.js');

```
