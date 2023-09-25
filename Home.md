[How to Wait 1 Second in JavaScript [Easy Guide]](https://alvarotrigo.com/blog/wait-1-second-javascript/)
console.log("Executed now");

### // 1 second delay
### setTimeout(function(){
###     console.log("Executed after 1 second");
### }, 1000);

***

### function delay(milliseconds){
###     return new Promise(resolve => {
###         setTimeout(resolve, milliseconds);
###     });
### }

### async function init(){
###     console.log("Executed now");

###     await delay(1000);

###     console.log("Executed after 1 second wait");

###     await delay(1000);

###     console.log("Executed after 2 seconds wait");
### }

### init();
### console.log("Executed after the 1st log and before the 2 delays");
***
### var wait = (ms) => {
###     const start = Date.now();
###     let now = start;
###     while (now - start < ms) {
###       now = Date.now();
###     }
### }

### console.log("Executed now");
### wait(1000);
### console.log("Executed after 1 second");

***

[JavaScript Interview Prep: Functions, Closures, Currying](https://www.youtube.com/watch?v=tbqVqP5ilzQ)

[Javascript Interview Questions](https://www.youtube.com/playlist?list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5)

[Javascript Interview Questions  Promises  - Polyfills, Callbacks, Async/await, Output Based, etc
](https://www.youtube.com/watch?v=HaJdoFp2OEc)

[Javascript Interview Questions  Promises and its Polyfills ](https://roadsidecoder.hashnode.dev/javascript-interview-questions-promises-and-its-polyfills)

[Javascript Interview Questions ( Call, Bind and Apply ) - Polyfills, Output Based, Explicit Binding](https://www.youtube.com/watch?v=VkmUOktYDAU&list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5&index=8)

[Javascript Interview Questions ( Call, Bind and Apply ) - Polyfills, Output Based, Explicit Binding](https://roadsidecoder.hashnode.dev/javascript-interview-questions-call-bind-and-apply-polyfills-output-based-explicit-binding)

[Javascript Interview Questions ( 'this' Keyword ) - Output Based, Scope, Implicit Binding, etc](https://www.youtube.com/watch?v=rv7Q11KWmKU&list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5&index=7)
[Javascript Interview Questions ( 'this' Keyword ) - Output Based, Scope, Implicit Binding, etc](https://roadsidecoder.hashnode.dev/javascript-interview-questions-this-keyword-output-based-scope-implicit-binding-etc)
[Javascript Interview Questions ( Debouncing and Throttling ) - Implementation, Examples etc](https://www.youtube.com/watch?v=kCfTEoeQvQw&list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5&index=10)
[https://roadsidecoder.hashnode.dev/](https://roadsidecoder.hashnode.dev/)

[RoadsideCoder](https://www.youtube.com/@RoadsideCoder)