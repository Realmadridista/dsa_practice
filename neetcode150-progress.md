# NeetCode 150 — Progress Notes (C++)

_Last updated: 25 Dec 2026_

**Setup:** Following NeetCode 150, solving in **C++** (started in Python, switched). Concepts learned from scratch with Claude, no videos. Came back after a ~6 month break and resumed at Arrays & Hashing.

---

## 0. How to help me (read this first, applies to every assistant)

- **Language:** C++ only. Show all code in C++.
- **Teaching style:** I'm learning DSA from scratch and don't watch videos, so explain each concept simply and build up from basics when I ask.
- **Workflow:** I bring NeetCode 150 problems one at a time. Let me attempt the code first. Then point out bugs one at a time, explain *why* each is a bug, and show a small hand trace. Don't give the full solution until I ask for it.
- **Honesty about testing:** If you can run code, compile and test it on edge cases (empty input, single element, duplicates, negatives). If you can't run code, say so, and don't claim a solution passes tests you haven't run.
- **Always state** time and space complexity for a finished solution, and tell me if my approach is correct but too slow.
- **Be direct:** if my approach is wrong or my code has a bug, say so plainly.
- **Keep it concise:** short explanations, small traces, no long recaps.
- **Updating this file:** when I say "update the file", return the **complete** updated file (not a diff), keep the same section structure, don't delete earlier entries, and add a row to the Sync log at the bottom.

---

## 1. Status at a glance

| # | Problem | Section | Status |
|---|---|---|---|
| 217 | Contains Duplicate | Arrays & Hashing | Done |
| 1 | Two Sum | Arrays & Hashing | Done |
| 242 | Valid Anagram | Arrays & Hashing | Done |
| 49 | Group Anagrams | Arrays & Hashing | Done (earlier session) |
| 1752 | Check if Array is Sorted and Rotated | Arrays | Approach learned (count drops) |
| 26 | Remove Duplicates from Sorted Array | Two Pointers | Done |
| 347 | Top K Frequent Elements | Arrays & Hashing | Solution walked through (bucket sort) |
| 271 | Encode and Decode Strings | Arrays & Hashing | **In progress** (`encode` mostly there, `decode` to write) |
| 238 | Product of Array Except Self | Arrays & Hashing | Prefix/suffix version works; **O(1)-space version to try** |
| 36 | Valid Sudoku | Arrays & Hashing | Done (needed the `'.'` skip) |
| 128 | Longest Consecutive Sequence | Arrays & Hashing | Done |
| 20 | Valid Parentheses | Stack | Fix given (parenthesization + swapped pairs) |
| 155 | Min Stack | Stack | Done (needed `<=` for duplicate minimums) |
| 150 | Evaluate Reverse Polish Notation | Stack | Accepted |
| 739 | Daily Temperatures | Stack | **In progress** (monotonic stack explained, to implement) |

**Open items:** Encode/Decode Strings (`decode`), Product of Array Except Self (O(1) space), Daily Temperatures (implement), then Generate Parentheses (better saved for Backtracking), Car Fleet, Largest Rectangle in Histogram, and onward to Binary Search / Sliding Window / Linked Lists.

---

## 2. Concepts covered

### Big O
Measures how work (or memory) **grows with input size**, not exact seconds.

| Big O | Name | Example |
|---|---|---|
| O(1) | Constant | `arr[5]`, hash lookup |
| O(log n) | Logarithmic | Halving each step (binary search) |
| O(n) | Linear | One pass over input |
| O(n log n) | Linearithmic | Good sorts |
| O(n²) | Quadratic | Nested loop over same input |
| O(2ⁿ) | Exponential | Naive recursive Fibonacci |

Rules: drop constants (O(2n) → O(n)); drop lower-order terms (O(n²+n) → O(n²)); **sequential loops add, nested loops multiply**; separate inputs get separate variables (O(a+b)).

**Caveat learned:** a `while` inside a `for` is not automatically O(n²). Count how many times each *element* is touched in total (Longest Consecutive Sequence, monotonic stack).

**Also learned:** LeetCode millisecond timings are noisy and misleading on small inputs (an O(n²) brute force can look faster than an O(n) hash map at tiny n). Reason with Big O, not the timer.

### Arrays
Contiguous memory, indexed from 0.
- Access by index: O(1)
- Search for a value: O(n)
- Insert/delete at end: O(1) usually
- Insert/delete at front or middle: O(n) (elements must shift)

### Hash sets and hash maps
A hash function turns a key into a bucket position, so lookup/insert/delete are **O(1) on average** (worst case O(n) with terrible collisions, practically never).

- `unordered_set<T>`: "have I seen this?" (yes/no)
- `unordered_map<K,V>`: "how many times?" or "where was it?"
- Core pattern: **replace an inner O(n) search with an O(1) hash lookup** → O(n²) becomes O(n).
- Costs O(n) extra space (time vs space tradeoff).

### Frequency counting
Loop once, build `freq[x]++`, then answer from the counts. Backbone of Valid Anagram, Group Anagrams, Top K Frequent.

### Two pointers (slow/fast, in-place)
`fast` scans, `slow` marks the write position; write only when `fast` finds something worth keeping. O(n) time, O(1) space.

### Bucket sort by frequency
Counts are always in 1..n, so **use the count as an array index**. `buckets[count]` holds the numbers with that count; walk from the highest index down until you have k. Gives O(n) instead of O(n log n) sorting.

### Prefix / suffix products
Answer at `i` = (product of everything left of `i`) × (product of everything right of `i`). No division needed. Two passes, one from each side.

### "Start of a sequence" trick
For unsorted data, put everything in a set and only start counting from numbers whose predecessor (`x-1`) is **not** in the set. Each number is walked over at most once → O(n).

### Stack (LIFO)
Only the top is accessible. `push`, `pop`, `top`, `empty`, `size`, all O(1). Fits any "most recent unresolved thing" problem.
- **Valid Parentheses:** push openers; on a closer, the top must be its partner; stack must be empty at the end.
- **Min Stack:** keep a second stack of "minimum so far" so `getMin` stays O(1) after pops.
- **RPN:** operands wait on the stack; an operator consumes the top two (`second op first`).
- **Monotonic stack (Daily Temperatures):** keep indices of days still waiting for a warmer day; the stack stays sorted, each index pushed once and popped at most once → O(n).

---

## 3. Reference solutions

### Contains Duplicate: O(n) time, O(n) space
```cpp
bool containsDuplicate(vector<int>& nums) {
    unordered_set<int> seen;
    for (int num : nums) {
        if (seen.count(num)) return true;
        seen.insert(num);
    }
    return false;
}
```

### Two Sum: O(n) time, O(n) space
Key = value, stored value = index. Check **before** inserting so an element can't pair with itself.
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int,int> seen;           // value -> index
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

### Valid Anagram (approach)
Early exit if lengths differ; then compare character counts (or sort both).

### Check if Array is Sorted and Rotated: count the "drops"
A valid rotation of a sorted array has **at most one** place where a number is strictly greater than its (circular) next neighbor. Duplicates need no special-casing.
```cpp
bool check(vector<int>& nums) {
    int n = nums.size(), drops = 0;
    for (int i = 0; i < n; i++)
        if (nums[i] > nums[(i + 1) % n]) drops++;
    return drops <= 1;
}
```
Lesson: the "find min index and re-rotate" approach breaks on duplicate minimums (e.g. `[6,10,6]`).

### Remove Duplicates from Sorted Array: O(n) time, O(1) space
```cpp
int removeDuplicates(vector<int>& nums) {
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            nums[slow + 1] = nums[fast];
            slow++;
        }
    }
    return slow + 1;
}
```

### Top K Frequent Elements: O(n) time, O(n) space
```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int,int> freq;
    for (int num : nums) freq[num]++;

    vector<vector<int>> buckets(nums.size() + 1);    // index = frequency
    for (auto& p : freq) buckets[p.second].push_back(p.first);

    vector<int> res;
    for (int i = buckets.size() - 1; i >= 1; i--)
        for (int num : buckets[i]) {
            res.push_back(num);
            if (res.size() == k) return res;
        }
    return res;
}
```
Why both a map and buckets: map is number → count; buckets are count → numbers. Numbers can be negative/huge, counts are always 1..n.

### Valid Sudoku: one pass, 27 hash sets
Box index for cell `(r, c)`: `(r/3)*3 + (c/3)`. **Skip empty cells (`'.'`).**
```cpp
bool isValidSudoku(vector<vector<char>>& board) {
    unordered_set<char> rows[9], cols[9], boxes[9];
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            char curr = board[i][j];
            if (curr == '.') continue;
            int box = (i / 3) * 3 + (j / 3);
            if (rows[i].count(curr) || cols[j].count(curr) || boxes[box].count(curr))
                return false;
            rows[i].insert(curr);
            cols[j].insert(curr);
            boxes[box].insert(curr);
        }
    }
    return true;
}
```

### Longest Consecutive Sequence: O(n) time, O(n) space
```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> myset(nums.begin(), nums.end());
    int highest = 0;
    for (int x : myset) {
        if (myset.count(x - 1)) continue;      // not the start of a sequence
        int length = 1;
        while (myset.count(x + length)) length++;
        if (length > highest) highest = length;
    }
    return highest;
}
```

### Valid Parentheses: O(n) time, O(n) space
```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else {
            if (st.empty()) return false;
            char top = st.top();
            if (!((c==')' && top=='(') || (c==']' && top=='[') || (c=='}' && top=='{')))
                return false;
            st.pop();
        }
    }
    return st.empty();
}
```

### Min Stack: every operation O(1)
`<=` matters: with duplicates of the minimum, each copy needs its own entry.
```cpp
class MinStack {
    stack<int> st, mins;
public:
    MinStack() {}
    void push(int v) {
        st.push(v);
        if (mins.empty() || v <= mins.top()) mins.push(v);
    }
    void pop() {
        if (st.top() == mins.top()) mins.pop();
        st.pop();
    }
    int top() { return st.top(); }
    int getMin() { return mins.top(); }
};
```

### Evaluate Reverse Polish Notation (accepted)
Pop `last` then `slast`; compute `slast op last` (order matters for `-` and `/`); compare the **whole token** to `"-"` so negative numbers like `"-11"` aren't mistaken for operators. C++ integer division truncates toward zero, which is what the problem wants.

### Daily Temperatures (monotonic stack skeleton)
```cpp
vector<int> dailyTemperatures(vector<int>& temperatures) {
    int n = temperatures.size();
    vector<int> answer(n, 0);
    stack<int> st;                              // indices still waiting for a warmer day
    for (int i = 0; i < n; i++) {
        while (!st.empty() && temperatures[i] > temperatures[st.top()]) {
            // idx = st.top(); st.pop(); answer[idx] = i - idx;
        }
        st.push(i);
    }
    return answer;
}
```

### Product of Array Except Self: idea for the O(1)-space version
Write each **left product** straight into the output array (`res[i]` = product of everything before `i`, starting from 1), then walk backwards with one running `right` variable, multiplying it into `res[i]`.

### Encode and Decode Strings: approach
Put the length in front of each string: `"4#neet4#code"`. To decode: find the next `#` from `i`, read the digits before it as `len`, take the next `len` characters, then jump `i` to the start of the next length. Never scan *inside* a string, so a `#` inside a string is harmless. State must live in the encoded string itself, not in class members (`decode` may run on a fresh object).

---

## 4. C++ pitfalls hit so far

| Pitfall | Fix |
|---|---|
| `nums.length()` on a vector | Vectors use `.size()` (`length()` is for strings) |
| `vector<int>& res;` | A reference must bind to something; use `vector<int> res(2);` |
| Missing `return` at the end | Undefined behavior; add `return {};` |
| `int min, mini = 0;` | Only `mini` is initialized; `int a=0, b=0;` or separate lines |
| `int min = 0` as "smallest so far" | Start from the first element (`nums[0]`), not an arbitrary 0 |
| `map.contains(k)` | C++20 only; use `map.count(k)` |
| `map[key]` on a missing key | **Creates** the key; check with `count()` first when reading |
| Using `seen(key)` to read a map | Square brackets: `seen[key]` |
| `board[i,j]` | Comma operator! Use `board[i][j]` |
| `"#" + str.length()` | Pointer arithmetic, not concatenation; use `to_string(n)` |
| `s[i] == "#"` | `char` vs string; single quotes: `s[i] == '#'` |
| `'4'` vs `4` | A `char` digit is its ASCII code; use `stoi(...)` or `c - '0'` |
| `substr(pos, len)` | Second argument is a **length**, not an end index |
| `i < s.size() - 1` | `size()` is unsigned; on empty input it wraps to a huge number. Use `i + 1 < s.size()` |
| `if (i = n-1)` | Assignment, not comparison; use `==` |
| `A \|\| B` for "neither" | "not A or not B" is almost always true; use `&&` |
| `(c=='{' \|\| '}')` | `'}'` alone is always true; repeat `c ==` each time |
| `!A \|\| B \|\| C` | `!` only covers `A`; wrap the group: `!(A \|\| B \|\| C)` |
| Variables declared in a constructor | They're local and vanish; declare them as class members |
| Extra/missing `}` | Match each `{` with a `}` at the same indentation |
| Index vs value confusion | A loop counter `i` is not an element of the array (Top K, Longest Consecutive) |
| `using namespace std;` | Fine for NeetCode/LeetCode (templates already have it); avoid in big projects |
| Naming a variable `min` | Shadows `std::min`; prefer `mins` / `minimum` |

---

## 5. Patterns cheat-sheet

| When you see… | Reach for… |
|---|---|
| "Have I seen this before?" | `unordered_set` |
| "How many times?" / "where was it?" | `unordered_map` |
| O(n²) pair search | Hash lookup of the complement |
| Sorted array, dedupe/in-place | Slow/fast two pointers |
| "Top k by frequency" | Count map + buckets indexed by frequency |
| Everything except self | Prefix and suffix passes |
| Streak/sequence in unsorted data | Set + only start from sequence starts |
| Matching / nesting / most-recent-unresolved | Stack |
| "Next greater element" | Monotonic stack of indices |
| Need min/max after pops in O(1) | Parallel stack of running min/max |

---

## 6. Next steps

1. Finish `decode` for Encode and Decode Strings.
2. O(1)-space Product of Array Except Self.
3. Implement Daily Temperatures with the monotonic stack.
4. Continue the Stack list (Car Fleet, Largest Rectangle in Histogram), then Binary Search, Sliding Window, Linked List.
5. Habit to keep: re-type solutions from scratch a day later, and trace one example by hand before running.

---

## 7. Sync log

Add one row each time any assistant (or I) updates this file.

| Date | Tool | What changed |
|---|---|---|
| 25 Dec 2026 | Claude | Created file; progress through Daily Temperatures; added "How to help me" |
