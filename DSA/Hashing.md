# Pattern
for:- longest subarray, count subarray equal to k
## Key :- 
for these patterns, sliding window app also works such that keep two pointers
- when sum equal k cnt++
- while  sum>k sum- nums[i] and i++;
but it doesn't work for negatives
# APPROACH
while iterating keep storing sum in case of longest sum and frequency for cnt
### 1) longest sum:-
- keep adding currSum at each idx
- if equals to k calc maxLen
 - check if sum-k exists in map upto now means   
- then for each sum store the earliest occ of sum in map by checking if(mpp.find(sum)==mpp.end()) **this keeps the distance longest possible**
  ### 2) Count subarrays with sum k
  here we need to store the frequencies that how many time every sum occurs
  **KEY**  :- before loop keep a freq[0]=1 that means sum 0 occ ones even before loop (it also helps in storing freq for k) bcs we only checks if (sum-k exists ) 
  not sum==k  so for sum=k sum-k is 0
 here we need to store the frequencies ... so for sum=k sum-k is 0

```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> freq;
        freq[0] = 1;                          // empty prefix
        int cnt = 0, currSum = 0;
        for (int i = 0; i < nums.size(); i++) {
            currSum += nums[i];
            auto it = freq.find(currSum - k);
            if (it != freq.end()) cnt += it->second;
            freq[currSum]++;
        }
        return cnt;
    }
};
```
