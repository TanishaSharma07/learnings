# Default error handler
for any error in the code a Default error handler of express is triggered automatically and we don't need to write anything for that in our code.
ex: - 
```
app.get("/abc",(req,res)=>{
 abc=abc;
});
```
> When a request wil be sent on /abc  err will come such that ReferenceError: abc is not defined
    at C:\Users\hp\MiddleWares\app.js:12:2
    at Layer.handleRequest (C:\Users\hp\MiddleWares\node_modules\router\lib\layer.js:169:33)
    at next (C:\Users\hp\MiddleWares\node_modules\router\lib\route.js:163:13)
    at Route.dispatch (C:\Users\hp\MiddleWares\node_modules\router\lib\route.js:123:3)
    at handle (C:\Users\hp\MiddleWares\node_modules\router\index.js:449:11)
    at Layer.handleRequest (C:\Users\hp\MiddleWares\node_modules\router\lib\layer.js:169:33)
    at C:\Users\hp\MiddleWares\node_modules\router\index.js:309:15
    at processParams (C:\Users\hp\MiddleWares\node_modules\router\index.js:619:12)
    at next (C:\Users\hp\MiddleWares\node_modules\router\index.js:305:5)
    at C:\Users\hp\MiddleWares\app.js:6:5

this is due to default err handeler with a **fix default status code=500**
     
