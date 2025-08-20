# 📌 Frequency Sort (C++)

## 📝 Problem Statement

Given a string `s`, rearrange the characters in the string such that the characters are sorted in **descending order based on their frequency**.

For example:

* Input: `"tree"`
* Output: `"eert"` or `"eetr"`

Both are valid because `'e'` appears twice and `'r'`/`'t'` appear once.

---

## 💡 Approach

1. **Count frequencies**

   * Use a `map<char, int>` to count how many times each character appears.

2. **Store in a vector of pairs**

   * Convert the map into a `vector<pair<char,int>>` for sorting.

3. **Sort by frequency**

   * Use `std::sort` with a **custom lambda comparator** to sort characters by their frequency in descending order.

4. **Build the result string**

   * For each `(char, freq)` pair, append the character `freq` times to the result string.

---

## 🚀 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string frequencySort(string s) {
        map<char,int> mpp;
        for(char c:s){
            mpp[c]++;
        }
        
        vector<pair<char,int>> v(mpp.begin(),mpp.end());
        
        sort(v.begin(), v.end(), [](auto &a, auto &b){ 
            return a.second > b.second; 
        });
        
        string result = "";
        for(auto &it : v){
            result.append(it.second, it.first); // append 'it.first' 'it.second' times
        }
        
        return result;
    }
};
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:**

  * Counting frequencies: **O(n)**
  * Sorting characters: **O(k log k)** (where `k` is unique characters, ≤ 26 for lowercase letters, ≤ 256 in ASCII)
  * Building string: **O(n)**
  * **Total:** `O(n + k log k)`

* **Space Complexity:**

  * Map + vector storage: **O(k)**

---

## ✅ Example Runs

### Example 1

Input:

```
s = "tree"
```

Output:

```
"eert" (or "eetr")
```

### Example 2

Input:

```
s = "cccaaa"
```

Output:

```
"cccaaa" (or "aaaccc")
```

### Example 3

Input:

```
s = "Aabb"
```

Output:

```
"bbAa" (or "bbaA")
```
Lambda Function
Got it 👍. I’ll prepare a clean **README.md** for your `frequencySort` code that explains the **problem**, **approach**, **complexity**, and **example runs**.

Here’s a polished README:

---

# 📌 Frequency Sort (C++)

## 📝 Problem Statement

Given a string `s`, rearrange the characters in the string such that the characters are sorted in **descending order based on their frequency**.

For example:

* Input: `"tree"`
* Output: `"eert"` or `"eetr"`

Both are valid because `'e'` appears twice and `'r'`/`'t'` appear once.

---

## 💡 Approach

1. **Count frequencies**

   * Use a `map<char, int>` to count how many times each character appears.

2. **Store in a vector of pairs**

   * Convert the map into a `vector<pair<char,int>>` for sorting.

3. **Sort by frequency**

   * Use `std::sort` with a **custom lambda comparator** to sort characters by their frequency in descending order.

4. **Build the result string**

   * For each `(char, freq)` pair, append the character `freq` times to the result string.

---

## 🚀 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string frequencySort(string s) {
        map<char,int> mpp;
        for(char c:s){
            mpp[c]++;
        }
        
        vector<pair<char,int>> v(mpp.begin(),mpp.end());
        
        sort(v.begin(), v.end(), [](auto &a, auto &b){ 
            return a.second > b.second; 
        });
        
        string result = "";
        for(auto &it : v){
            result.append(it.second, it.first); // append 'it.first' 'it.second' times
        }
        
        return result;
    }
};
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:**

  * Counting frequencies: **O(n)**
  * Sorting characters: **O(k log k)** (where `k` is unique characters, ≤ 26 for lowercase letters, ≤ 256 in ASCII)
  * Building string: **O(n)**
  * **Total:** `O(n + k log k)`

* **Space Complexity:**

  * Map + vector storage: **O(k)**

---

## ✅ Example Runs

### Example 1

Input:

```
s = "tree"
```

Output:

```
"eert" (or "eetr")
```

### Example 2

Input:

```
s = "cccaaa"
```

Output:

```
"cccaaa" (or "aaaccc")
```

### Example 3

Input:

```
s = "Aabb"
```

Output:

```
"bbAa" (or "bbaA")
```

---

## 📚 Key Learnings

* **`map<char,int>`** is useful for frequency counting.
* **Custom comparator in `std::sort`** allows sorting by frequency instead of key.
* **`string.append(count, char)`** is a clean way to add repeated characters.
---
Lambda Function
---
Got it 👍. I’ll prepare a clean **README.md** for your `frequencySort` code that explains the **problem**, **approach**, **complexity**, and **example runs**.

Here’s a polished README:

---

# 📌 Frequency Sort (C++)

## 📝 Problem Statement

Given a string `s`, rearrange the characters in the string such that the characters are sorted in **descending order based on their frequency**.

For example:

* Input: `"tree"`
* Output: `"eert"` or `"eetr"`

Both are valid because `'e'` appears twice and `'r'`/`'t'` appear once.

---

## 💡 Approach

1. **Count frequencies**

   * Use a `map<char, int>` to count how many times each character appears.

2. **Store in a vector of pairs**

   * Convert the map into a `vector<pair<char,int>>` for sorting.

3. **Sort by frequency**

   * Use `std::sort` with a **custom lambda comparator** to sort characters by their frequency in descending order.

4. **Build the result string**

   * For each `(char, freq)` pair, append the character `freq` times to the result string.

---

## 🚀 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string frequencySort(string s) {
        map<char,int> mpp;
        for(char c:s){
            mpp[c]++;
        }
        
        vector<pair<char,int>> v(mpp.begin(),mpp.end());
        
        sort(v.begin(), v.end(), [](auto &a, auto &b){ 
            return a.second > b.second; 
        });
        
        string result = "";
        for(auto &it : v){
            result.append(it.second, it.first); // append 'it.first' 'it.second' times
        }
        
        return result;
    }
};
```

---

## ⏱️ Complexity Analysis

* **Time Complexity:**

  * Counting frequencies: **O(n)**
  * Sorting characters: **O(k log k)** (where `k` is unique characters, ≤ 26 for lowercase letters, ≤ 256 in ASCII)
  * Building string: **O(n)**
  * **Total:** `O(n + k log k)`

* **Space Complexity:**

  * Map + vector storage: **O(k)**

---

## ✅ Example Runs

### Example 1

Input:

```
s = "tree"
```

Output:

```
"eert" (or "eetr")
```

### Example 2

Input:

```
s = "cccaaa"
```

Output:

```
"cccaaa" (or "aaaccc")
```

### Example 3

Input:

```
s = "Aabb"
```

Output:

```
"bbAa" (or "bbaA")
```

---

## 📚 Key Learnings

* **`map<char,int>`** is useful for frequency counting.
* **Custom comparator in `std::sort`** allows sorting by frequency instead of key.
* **`string.append(count, char)`** is a clean way to add repeated characters.
---
Lambda Function
---
## 🔎 What’s happening in this line?

```cpp
sort(v.begin(), v.end(), [](auto &a, auto &b){
    return a.second > b.second;
});
```

### 1️⃣ `sort(v.begin(), v.end(), comparator)`

* `std::sort` normally arranges elements in **ascending order**.
* If you give it a **custom comparator function**, it will use that instead of the default `<` operator.

---

### 2️⃣ `[](auto &a, auto &b)`

* This is a **lambda function** (an *inline anonymous function*).
* `auto &a` and `auto &b` represent two elements from the vector `v` that are being compared.
* Each element of `v` is a `pair<char,int>` →

  * `a.first` → character
  * `a.second` → frequency of that character

So here, `a` and `b` are references to two `(char, frequency)` pairs.

---

### 3️⃣ `return a.second > b.second;`

* This tells `sort` how to order the elements.
* Instead of sorting by the character itself (`a.first`), we want to sort by **frequency** (`a.second`).
* `a.second > b.second` → means **higher frequency comes first** (descending order).

---

### ✅ Example Walkthrough

Suppose our string is `"tree"` →

* Frequency map: `{ 't':1, 'r':1, 'e':2 }`
* Vector before sort: `[('t',1), ('r',1), ('e',2)]`

Now sorting happens like this:

* Compare `('t',1)` vs `('r',1)` → both have frequency 1 → order stays the same.
* Compare `('t',1)` vs `('e',2)` → `1 > 2`? ❌ → so `('e',2)` should come before.
* Compare `('r',1)` vs `('e',2)` → same logic → `('e',2)` comes before.

Final sorted vector: `[('e',2), ('t',1), ('r',1)]`

---

### 🔹 Custom Sorting with Lambda

We use a **lambda comparator** inside `std::sort`:

```cpp
[](auto &a, auto &b){
    return a.second > b.second;
}
```

* `auto &a`, `auto &b` → elements of type `pair<char,int>`
* `a.second`, `b.second` → frequency of the characters
* `return a.second > b.second;` → ensures sorting is done in **descending order of frequency**

This makes sure the characters with **higher frequency appear first** in the result string.
