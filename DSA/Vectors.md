### 2D vector
## Declaration:
```cpp
vector<vector<int>>ans;
```
## insertion:-
1) **if an iterator having key,val pairs**:- ans.push_back(it);

2) **if separate values:- in same method** push { v1,v2};
   ## Traversal
   Using loop:-
   ```cpp
   for(auto it :ans){
   cout<<it[0]<<it[1];
   }
   ```
   ## Can access Last inserted element in vector:-

   ```cpp
   ans.back()[0];
   ans.back()[1];
   ```
   ## Best To Practice:-

- leet 56
