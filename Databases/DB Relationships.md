### Note( for detail explanation we can prefer: - https://www.mongodb.com/company/blog/mongodb/6-rules-of-thumb-for-mongodb-schema-design
# Type of  Relationships
- one to one
## one to few
-  relationships such that where one tABLE is related to mulltiple other tables
  
-  in this case we tend to not make seprate models and try to keep child document in Parent
-  ex:- in a ride booking app, the addresses corrosponding to one person can only be few and also those addresses are not required to us separately,they are only related to User
    so it can be like
     <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/37811458-4860-47a1-9a31-2144366890a2" />

  ## one to many:- 
- in this the child document has its own multiple details so size of child is large,
- so we stored the reference to child in our parent Doc
- Ex: -  orders placed by customer
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c3389a1a-cb1b-488e-9b8d-76d2e53e37b9" />
  
- **example**:- the orders Feild of Customer model schema is a reference from Order model

```javascript
   
  const mongoose = require("mongoose");
const main = require("../init");

const orderSchema = new mongoose.Schema({
    food: String,
    price: Number
});

const customerSchema = new mongoose.Schema({
    name: {
        type: String
    },
    orders: [{
       type: mongoose.Schema.Types.ObjectId, //for ID
        ref: "Order"
    }]
});

// Create models FIRST
const Order = mongoose.model("Order", orderSchema);
const Customer = mongoose.model("Customer", customerSchema);

// Then define function

const addOrders = async () => {
    const res = await Order.insertMany([
        {
            food: "Samosa",
            price: 12
        },
        {
            food: "Dosa",
            price: 300
        },
        {
            food: "Cold-coffee",
            price: 60
        }
    ]);

    console.log(res);
};
const addCustomer= async()=>{
const cust1= new Customer({
    name:"Rahul Kumar",
});
let order1= await Order.findOne({food:"Samosa"})
let order2=await Order.findOne({food:"Cold-coffee"});
cust1.orders.push(order1); // even whole object is pushed but the Id is saved only bcs orders feild has a type:-objectId
cust1.orders.push(order2);
 let res=await cust1.save();
 console.log(res);
}
// Call function
addOrders();
```
 ## Populate
 it is a method that helps to replace referenced object IDs with actual obect document
 - **example :**- Here in place of objIds , all oeders are printed
   ```javascript
 let findCust = async () => {
    let cust = await Customer.find({}).populate("orders");

    cust.forEach((customer) => {
        console.log("Customer:", customer.name);

        customer.orders.forEach((order) => {
            console.log("Food:", order.food);
            console.log("Price:", order.price);
        });
    });
};

findCust();
```

## One to squillions :-
- A relationship in which one parent document is related to a very large number of child documents (potentially millions). In this case, we store the parent's reference (ObjectId) in each child document instead of storing all child references in the parent.

Example: One user having millions of posts or comments.
```javascript
const addData=async ()=>{
    let User1=await new User({
     username: "Priya",
     email : " Priya123gmail.com",
    })

    const Post1=new Post({
      content:"How To Improve Focus",
      likes:50
    })
     const Post2=new Post({
      content:"Lemme Introduce my pets",
      likes:501
    })

    Post1.user=User1,
 Post2.user=User1,
await User1.save()
await Post1.save()
await Post2.save()
console.log("Data Added Successfully!")
}
addData()
```


## Handeling Deletions in RelationShips
1) if we want to dlt a doc and don't want its related docs to be dlted we can dltthat doc sepratly.
2) if we want cascading deletions , means the related docs should also gets deleted
in this techniques we use 2 query mddle wares
`
- pre :- Runs before the query is executed
- post :- Runs after the query is executed
  for example:-
  ```javascript
  customerSchema.post("findOneAndDelete", async (customer) => {

    if (!customer) return;

    if (customer.orders.length) {
        let res = await Order.deleteMany({
            _id: { $in: customer.orders }
        });

        console.log(res);
    }
});
const dltCust =async()=>{
    let data= await Customer.findByIdAndDelete("6b3544db481585be1bed4fe0")
    console.log(data);
}
// dltCust()
```
`
- here firstly the query   let data= await Customer.findByIdAndDelete("6b3544db481585be1bed4fe0")
- this will triger the middleware ( customerSchema.post("findOneAndDelete", async (customer)  
+  Here , the method findByIdAndDelete trigers findOneAndDlt theres no seperate middleware exists for  findByIdAndDelete query

