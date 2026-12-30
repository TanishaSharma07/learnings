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
