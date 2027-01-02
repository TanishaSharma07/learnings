# Arrays

## Two Sum, 3Sum, 4Sum

**Common idea:** fix some numbers, then search for what is left.

### Two Sum (LeetCode 1)

**Trigger:** find one pair with sum = target, return **indices**.

1. Walk the array once.
2. For each number, work out `need = target - x`.
3. Is `need` already in the map? Return both indices.
4. If not, store the current number with its index.

- **Key syntax:** `auto it = mp.find(need); if (it != mp.end())` → `it->second` is the index
- **Cost:** O(n) average time, O(n) space
- **Watch out:** sorting loses the original indices. `count` gives 0 or 1, not an index.

### 3Sum (LeetCode 15)

**Trigger:** all **unique** triplets with sum = 0, return **values**.

1. Sort.
2. Fix `i`.
3. Two pointers on the rest: `j = i + 1`, `k = n - 1`.
4. Sum too small → `j++`. Too big → `k--`.
5. Match → save, move both, skip repeated values at all 3 positions.
6. for `i` , before 2nd loop  **if(i>0&&nums[i]==nums[i-1])**
7. for j and k, after pushing valid array and shifting both **while(j>k && nums[j]==nums[j+1])j-- ; similiar for k**

- **Key syntax:** `while (j < k)`, and skip `i` with `if (i > 0 && nums[i] == nums[i-1]) continue;`
- **Cost:** O(n^2) time
- **Watch out:** `j > k` never runs. `i >= 0` reads `nums[-1]`.

### 4Sum (LeetCode 18)

**Trigger:** all unique quadruplets with sum = target.

1. Sort.
2. Fix `first`, then fix `second`.
3. Same two pointers as 3Sum.
4. Skip repeated values at all four positions.

- **Key syntax:** `second > first + 1` for its duplicate check, and `long long sum`
- **Cost:** O(n^3) time
- **Watch out:** loop is `second < n - 2`, not `>`.

## Recall in one line

| Problem | Fix | Search with |
| --- | --- | --- |
| Two Sum | 1 number | hashmap (reserves index) |
| 3Sum | 1 number | two pointers (sorted) |
| 4Sum | 2 numbers | two pointers (sorted) |
