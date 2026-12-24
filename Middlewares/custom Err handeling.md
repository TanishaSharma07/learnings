# 1) custom server side err handling AND  default clint side err handling
```
app.get("/abc",(req,res)=>{
 abc=abc;
}) 
app.use((err,req,res,next)=>{
    console.log("--------ERROR---------") //handled err
    next(err);//to trigger the default error handeler (to show err on page)
})
```
> next()=> means transferring control to non-err handeling MW

> next(err) => eans transferring control to err handeling MW

> passing err as parameter is must to trigger default error handeler

## 2.)  custom server side err handling AND  Custom clint side err handling
```
const checkout= (req,res,next)=>{
    let {token}=req.query;
    if(token==="giveAccess"){
      return next(); //search next non-error handeling MW
    }
    throw new ExpressError(401,"Access Denied"); **will give control to err handeling middleware**
    
}
<!-- execute if token matched -->
app.get("/api", checkout,(req,res)=>{
 res.send("data");     
});
<!-- else error handler will execute  -->

```
### since custom error was thrown so its parameter were fetched and sent to clint side

```
app.use((err,req,res,next)=>{
    let {status,message}=err;
    console.log("--------ERROR---------") 
    <!-- handled err -->
    res.status(status).send(message); 
    <!-- to trigger the custom error handeler (to show err on page) -->
})
```
## 3) Default parameters are required if error is not thrown from any route
ex: -
```
app.get("/abc",(req,res)=>{
 abc=abc;
}) 
```
```diff
app.use((err,req,res,next)=>{
+   let {status=500, message="Something went wrong"} = err;
    console.log("--------ERROR---------") //handled err
    res.status(status).send(message);//to trigger the default error handeler (to show err on page)
})
```
# 4) Handeling Async errors
in async route, we just cannot write  throw new ExpressError(); bcs the async fxn do not automatically calls next() so we need to wrap the error into next
## Try -Catch for async (basic way)

for fixed/expected async errors we can define them and call next(new ExpressError()) but for multiple or to be safe from any unexpected one we wrap the code of every async fxn of route in a try catch block for ex :-
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6efb1dec-c18f-43e3-b12e-998cd1812f92" />

# 5) Wrap async (enhanced way to do try catch work)
 adding try catch with each route is bulky and repetitive, to avoid that we can use a WrapAsync fxn 
 ### Wrap async Fxn--- 
 a fxn that takes a fxn (say fn) as parameter , returns a fxn that executes fn 
**structure** : -
```
  function asyncWrap(fn){
return function(){
    fn();
}
};
```
### Usage of async Wrap : -
```
  function asyncWrap(fn){
return function(req,res,next){
  try{
  return fn(req,res,next)
}catch(err){
next(err)// can also use custom error 
};
```
> wrap Every async fxn in wrapAsync
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f6eeb07-abb1-47bd-b884-90881c7268df" />

