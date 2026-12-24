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
