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

