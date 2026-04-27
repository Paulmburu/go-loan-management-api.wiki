# Phase 2 — Arrays + Hash Maps

## 1. Why Phase 2 comes after Big O

Phase 1 introduced how to reason about time and space complexity.

Phase 2 applies that knowledge to one of the most common DSA interview patterns:

> “Can I reduce repeated searching by storing useful information in a `Map` or `Set`?”

This is where you move from slow brute-force solutions like `O(n²)` to optimized solutions like `O(n)`.

Your earlier Phase 2 problems were:

1. **Two Sum**
2. **Contains Duplicate**
3. **Valid Anagram**
4. **Majority Element**
5. **Top K Frequent Elements**

These are all strong beginner-to-intermediate problems for learning lookup, counting, and frequency-based thinking.

---

## 2. Main idea of Phase 2

Arrays give you data to scan.

Hash maps and sets give you fast lookup.

So the main question in this phase is:

> “While scanning this list/string, what information should I remember so I don’t have to scan again?”

That “remembered information” is usually stored in:

- `Set`
- `Map`

---

## 3. Dart structures used in Phase 2

### `List`

Use `List` when:

- order matters
- duplicates are allowed
- you need indexed access
- you need to scan values

Example:

```dart
final nums = [2, 7, 11, 15];
print(nums[0]); // 2
```

Common complexity:

```text
Access by index: O(1)
Scan all items: O(n)
```

---

### `Set`

Use `Set` when:

- you only need to know whether something exists
- you want to avoid duplicates
- you need fast membership checks

Example:

```dart
final seen = <int>{};

seen.add(5);

if (seen.contains(5)) {
  print('Already seen');
}
```

Typical use cases:

- Contains Duplicate
- checking seen characters
- checking whether a value exists

Common complexity:

```text
Add: O(1) average
Contains: O(1) average
Space: O(n) worst case
```

---

### `Map`

Use `Map` when:

- you need to associate one value with another
- you need counts
- you need indexes
- you need frequency tracking

Example:

```dart
final counts = <String, int>{};

counts['a'] = (counts['a'] ?? 0) + 1;
```

Typical use cases:

- value → index
- character → count
- number → frequency
- item → metadata

Common complexity:

```text
Insert/update: O(1) average
Lookup: O(1) average
Space: O(n) worst case
```

---

## 4. Main patterns learned in Phase 2

### Pattern 1: Complement lookup

This is the pattern behind **Two Sum**.

Instead of asking:

> “Which other number can I pair with this?”

You ask:

> “Have I already seen the number I need?”

For a number `x`, the number you need is:

```text
target - x
```

Example:

```dart
final complement = target - nums[i];
```

If the complement already exists in the map, you found the pair.

---

### Pattern 2: Seen-before detection

This is the pattern behind **Contains Duplicate**.

The question is:

> “Have I seen this value before?”

If yes, there is a duplicate.

Use `Set`.

```dart
bool containsDuplicate(List<int> nums) {
  final seen = <int>{};

  for (final num in nums) {
    if (seen.contains(num)) return true;
    seen.add(num);
  }

  return false;
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

---

### Pattern 3: Frequency counting

This is the pattern behind:

- Valid Anagram
- Majority Element
- Top K Frequent Elements

The question is:

> “How many times does each item appear?”

Use `Map`.

```dart
Map<int, int> countFrequencies(List<int> nums) {
  final freq = <int, int>{};

  for (final num in nums) {
    freq[num] = (freq[num] ?? 0) + 1;
  }

  return freq;
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

---

### Pattern 4: Frequency + ordering

This appears in **Top K Frequent Elements**.

First count frequencies:

```dart
final freq = <int, int>{};
```

Then sort by frequency:

```dart
final entries = freq.entries.toList()
  ..sort((a, b) => b.value.compareTo(a.value));
```

Complexity:

```text
Counting: O(n)
Sorting unique values: O(m log m)
```

Where `m` is the number of unique values.

---

## 5. Problem-by-problem context

# Problem 1: Two Sum

## Problem

Given a list of numbers and a target, return the indices of two numbers that add up to the target.

Example:

```dart
nums = [2, 7, 11, 15]
target = 9
```

Answer:

```dart
[0, 1]
```

Because:

```text
2 + 7 = 9
```

---

## Brute force

Check every pair.

```dart
List<int> twoSumBruteForce(List<int> nums, int target) {
  for (int i = 0; i < nums.length; i++) {
    for (int j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] == target) {
        return [i, j];
      }
    }
  }

  return [];
}
```

Complexity:

```text
Time: O(n²)
Space: O(1)
```

Why `O(n²)`?

Because for each item, you compare it against many other items.

---

## Optimized solution

Use a `Map<int, int>`.

The map stores:

```text
number -> index
```

```dart
List<int> twoSum(List<int> nums, int target) {
  final seen = <int, int>{};

  for (int i = 0; i < nums.length; i++) {
    final complement = target - nums[i];

    if (seen.containsKey(complement)) {
      return [seen[complement]!, i];
    }

    seen[nums[i]] = i;
  }

  return [];
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

### Key lesson

Use a map when you need to remember previous values and their indexes.

---

# Problem 2: Contains Duplicate

## Problem

Given a list, return `true` if any value appears more than once.

Example:

```dart
[1, 2, 3, 1]
```

Answer:

```dart
true
```

---

## Brute force

Compare every pair.

```dart
bool containsDuplicateBruteForce(List<int> nums) {
  for (int i = 0; i < nums.length; i++) {
    for (int j = i + 1; j < nums.length; j++) {
      if (nums[i] == nums[j]) return true;
    }
  }

  return false;
}
```

Complexity:

```text
Time: O(n²)
Space: O(1)
```

---

## Optimized solution

Use a `Set`.

```dart
bool containsDuplicate(List<int> nums) {
  final seen = <int>{};

  for (final num in nums) {
    if (seen.contains(num)) return true;
    seen.add(num);
  }

  return false;
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

### Key lesson

Use a `Set` when you only care whether a value has been seen before.

---

# Problem 3: Valid Anagram

## Problem

Given two strings, return `true` if they contain the same characters with the same frequencies.

Example:

```dart
s = "anagram"
t = "nagaram"
```

Answer:

```dart
true
```

---

## Brute force idea

Sort both strings and compare.

```dart
bool isAnagramBySorting(String s, String t) {
  if (s.length != t.length) return false;

  final sChars = s.split('')..sort();
  final tChars = t.split('')..sort();

  return sChars.join() == tChars.join();
}
```

Complexity:

```text
Time: O(n log n)
Space: O(n)
```

---

## Optimized frequency map solution

```dart
bool isAnagram(String s, String t) {
  if (s.length != t.length) return false;

  final freq = <String, int>{};

  for (final ch in s.split('')) {
    freq[ch] = (freq[ch] ?? 0) + 1;
  }

  for (final ch in t.split('')) {
    if (!freq.containsKey(ch)) return false;

    freq[ch] = freq[ch]! - 1;

    if (freq[ch] == 0) {
      freq.remove(ch);
    }
  }

  return freq.isEmpty;
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

### Key lesson

Use a map when the question cares about exact counts.

---

# Problem 4: Majority Element

## Problem

Given a list, return the element that appears more than `n / 2` times.

Example:

```dart
[3, 2, 3]
```

Answer:

```dart
3
```

---

## Frequency map solution

```dart
int majorityElement(List<int> nums) {
  final freq = <int, int>{};
  final threshold = nums.length ~/ 2;

  for (final num in nums) {
    freq[num] = (freq[num] ?? 0) + 1;

    if (freq[num]! > threshold) {
      return num;
    }
  }

  return -1;
}
```

Complexity:

```text
Time: O(n)
Space: O(n)
```

### Key lesson

Frequency counting is useful when the answer depends on how often values appear.

---

## Optional advanced version: Boyer-Moore Voting Algorithm

For interviews, you can mention there is an optimized `O(1)` space solution.

```dart
int majorityElementBoyerMoore(List<int> nums) {
  int candidate = nums[0];
  int count = 0;

  for (final num in nums) {
    if (count == 0) {
      candidate = num;
    }

    count += num == candidate ? 1 : -1;
  }

  return candidate;
}
```

Complexity:

```text
Time: O(n)
Space: O(1)
```

### Why it works

If an element appears more than half the time, it cannot be fully cancelled out by all other elements.

For now, it is okay if the map version feels clearer. The map version is easier to explain early in the learning path.

---

# Problem 5: Top K Frequent Elements

## Problem

Given a list of numbers, return the `k` most frequent elements.

Example:

```dart
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

Answer:

```dart
[1, 2]
```

Because:

```text
1 appears 3 times
2 appears 2 times
3 appears 1 time
```

---

## Simple solution: frequency map + sorting

```dart
List<int> topKFrequent(List<int> nums, int k) {
  final freq = <int, int>{};

  for (final num in nums) {
    freq[num] = (freq[num] ?? 0) + 1;
  }

  final entries = freq.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));

  return entries.take(k).map((entry) => entry.key).toList();
}
```

Complexity:

```text
Time: O(n + m log m)
Space: O(m)
```

Where:

```text
n = total number of items
m = number of unique items
```

### Key lesson

This problem combines:

- frequency counting
- sorting by frequency
- selecting the top `k`

Later, when we reach heaps, we can revisit this problem with a heap-based solution.

---

## 6. Interview clues from Phase 2

You should think **Map** or **Set** when the question says:

### Use `Set` when you hear:

- “contains duplicate”
- “seen before”
- “unique”
- “exists”
- “membership check”

### Use `Map` when you hear:

- “count”
- “frequency”
- “how many times”
- “index of previous item”
- “pair that adds to target”
- “top frequent”
- “first unique”

---

## 7. Common mistakes in Phase 2

### Mistake 1: Using nested loops too quickly

Example:

```dart
for (...) {
  for (...) {
    ...
  }
}
```

Before writing this, ask:

> “Can I store what I have already seen?”

---

### Mistake 2: Using `Map` when `Set` is enough

For Contains Duplicate, this is enough:

```dart
final seen = <int>{};
```

You do not need:

```dart
final seen = <int, bool>{};
```

Use the simpler structure when possible.

---

### Mistake 3: Forgetting length checks

For Valid Anagram:

```dart
if (s.length != t.length) return false;
```

This saves unnecessary work.

---

### Mistake 4: Overwriting useful data too early

In Two Sum, check the complement before storing the current value.

Correct:

```dart
if (seen.containsKey(complement)) {
  return [seen[complement]!, i];
}

seen[nums[i]] = i;
```

This avoids using the same item twice accidentally.

---

### Mistake 5: Not explaining space complexity

Many Phase 2 solutions improve time by using memory.

Example:

```text
Two Sum:
Time improves from O(n²) to O(n)
Space increases from O(1) to O(n)
```

This is not a weakness. It is a trade-off.

---

## 8. The main Phase 2 complexity patterns

| Problem | Pattern | Time | Space |
|---|---|---:|---:|
| Two Sum | Map complement lookup | `O(n)` | `O(n)` |
| Contains Duplicate | Set membership | `O(n)` | `O(n)` |
| Valid Anagram | Frequency map | `O(n)` | `O(n)` |
| Majority Element | Frequency map | `O(n)` | `O(n)` |
| Top K Frequent Elements | Frequency map + sort | `O(n + m log m)` | `O(m)` |

Where:

```text
n = total input size
m = number of unique values
```

---

## 9. How to answer Phase 2 problems aloud

Use this structure:

### 1. Restate the problem

“I need to find two indices whose values add up to the target.”

### 2. Start with brute force

“The brute-force approach is to compare every pair.”

### 3. State why it is slow

“That takes `O(n²)` time because of the nested loop.”

### 4. Identify the pattern

“This is a complement lookup problem.”

### 5. Explain the optimized structure

“I can use a map to store values I have already seen and their indices.”

### 6. Walk through the logic

“For each value, I calculate `target - current` and check if that complement exists.”

### 7. State complexity

“This gives `O(n)` time and `O(n)` space.”

### 8. Mention edge cases

“Empty input, no valid pair, duplicate values, and negative numbers.”

---

## 10. Extra Phase 2 practice questions not yet covered

Since you have already tackled the main five, these are good extras before Phase 3.

### Easier extras

1. **First Unique Character in a String**
   - Pattern: frequency map
   - Why useful: tests counting + second pass

2. **Intersection of Two Arrays**
   - Pattern: set lookup
   - Why useful: tests membership between two inputs

3. **Missing Number**
   - Pattern: set or math
   - Why useful: introduces multiple valid solutions

4. **Find All Duplicates in an Array**
   - Pattern: set or frequency map
   - Why useful: extends Contains Duplicate

5. **Ransom Note**
   - Pattern: frequency map
   - Why useful: similar to Valid Anagram but more practical

### Medium extras

6. **Group Anagrams**
   - Pattern: map grouped by sorted key or frequency key
   - Why useful: takes Valid Anagram to the next level

7. **Subarray Sum Equals K**
   - Pattern: prefix sum + hash map
   - Why useful: bridge from Phase 2 to sliding window/prefix logic

8. **Longest Consecutive Sequence**
   - Pattern: set
   - Why useful: shows how set lookup can avoid sorting

9. **Isomorphic Strings**
   - Pattern: two maps
   - Why useful: tests one-to-one mapping

10. **Word Pattern**
   - Pattern: map relationship
   - Why useful: similar to isomorphic logic

---

## 11. Quick self-check before Phase 3

Before proceeding, you should be able to answer these confidently:

1. When do you use a `Set` instead of a `Map`?
2. What does `freq[ch] = (freq[ch] ?? 0) + 1` mean?
3. Why does Two Sum check the complement before storing the current number?
4. Why is Valid Anagram a frequency problem?
5. Why is Top K Frequent Elements more than just a map problem?
6. What is the space trade-off in most Phase 2 solutions?
7. How do you explain `O(n)` time and `O(n)` space clearly?

---

## 12. Final summary of Phase 2

Phase 2 taught you this core interview move:

> Replace repeated searching with remembered information.

That remembered information is usually:

- a `Set` for existence
- a `Map` for counts, indices, or relationships

The main skill is not just knowing `Map` and `Set`.

The real skill is knowing **what to store while scanning**.

Once that is clear, you are ready for **Phase 3: Two Pointers and Sliding Window**, where the next big idea is:

> Instead of remembering everything, can I move pointers intelligently to avoid unnecessary work?
