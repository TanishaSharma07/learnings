# C++ map and unordered\_map revision notes

Dec 25, 2026 · @Tanisha Sharma

## Which one to use

Use `unordered_map` for fast lookup, and `map` when you need keys in sorted order.

|  | `map` | `unordered_map` |
| --- | --- | --- |
| Header | `<map>` | `<unordered_map>` |
| Inside | Balanced BST (usually red-black) | Hash table |
| Key order | Sorted, ascending | No useful order |
| Insert, find, erase by key | O(log n) | O(1) average, O(n) worst |
| `pair` as key | Works directly | Needs a custom hash |

## Syntax and operations

Everything here works on both types. Swap `unordered_map` for `map` as needed.

```cpp
// Declare
unordered_map<int, int> mp;
map<string, int> m2 = {{"a", 1}, {"b", 2}};

// Insert and update
mp[5] = 10;                // insert, or overwrite
mp[5]++;                   // missing key starts at 0
mp.insert({7, 3});         // does nothing if 7 exists
mp.emplace(8, 4);          // same rule, builds in place

// Access
int a = mp[5];             // INSERTS 5 with 0 if missing
int b = mp.at(5);          // throws if missing

// Search
if (mp.count(5)) { }       // 1 if present, else 0
auto it = mp.find(5);      // iterator, or end()
if (it != mp.end()) {
    int key = it->first;
    int val = it->second;
}

// Erase
mp.erase(5);               // by key
it = mp.find(7);
if (it != mp.end()) mp.erase(it);   // by iterator

// Size
mp.size();
mp.empty();
mp.clear();

// Traverse
for (auto& p : mp) cout << p.first << " " << p.second << "\n";
for (auto& [k, v] : mp) v++;        // C++17
```

## Ordered map only

Sorted keys let you ask for the smallest, largest or nearest key.

```cpp
map<int, int> m = {{10, 1}, {20, 2}, {30, 3}};

m.begin()->first;          // smallest key: 10
m.rbegin()->first;         // largest key: 30

auto lb = m.lower_bound(20);   // first key >= 20 -> 20
auto ub = m.upper_bound(20);   // first key >  20 -> 30

// Largest key < 20
if (lb != m.begin()) prev(lb)->first;   // 10

// Reverse traversal
for (auto it = m.rbegin(); it != m.rend(); ++it)
    cout << it->first << " ";

// Descending order map
map<int, int, greater<int>> desc;

// Access next element (to track current and adjecent pairs)
```cpp
next(it);
next->first;
next->second;
```
Check for `end()` before reading `lb` or `ub`. Use `m.lower_bound(x)`, not `lower_bound(m.begin(), m.end(), x)`, which is O(n) on a map.

## Common patterns and mistakes

```cpp
// Frequency count
for (int x : nums) freq[x]++;

// Value -> index (Two Sum)
for (int i = 0; i < nums.size(); i++) {
    auto it = seen.find(target - nums[i]);
    if (it != seen.end()) return {it->second, i};
    seen[nums[i]] = i;
}

// Count subarrays with sum k
mp[0] = 1;
for (int x : nums) {
    sum += x;
    if (mp.count(sum - k)) ans += mp[sum - k];
    mp[sum]++;
}

// Erase while traversing
for (auto it = mp.begin(); it != mp.end(); ) {
    if (it->second == 0) it = mp.erase(it);
    else ++it;
}
```

- `count` returns 0 or 1, never an index or a value.
- `mp[key]` in a condition adds the key if it is missing. Use `find` or `count` to only check.
- Keys are unique. Use `multimap` if one key needs several entries.
- `unordered_map` has no `lower_bound`, and its iterators do not support `rbegin`.
