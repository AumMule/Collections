# Set Interface

- Collection that stores **unique elements only** (no duplicates)
- `Set` is an interface

Types :

| Type | Order | Internally Uses |
|------|-------|-----------------|
| `HashSet` | No order | HashMap |
| `LinkedHashSet` | Insertion order | LinkedHashMap |
| `TreeSet` | Sorted order | Red-Black Tree |

---

## HashSet

```java
HashSet<String> set = new HashSet<>();
set.add("A");
set.add("B");
set.add("A");   // duplicate → ignored
System.out.println(set);  // [A, B] (no fixed order)
```

### How HashSet works (Hashing)

When you call `set.add("A")` :

```
1. "A".hashCode()  →  generates a number (e.g. 65)
2. 65 % bucketSize  →  index (e.g. 5)
3. Goes to bucket[5]
4. If bucket is empty → element stored ✅
5. If bucket has elements → checks .equals()
   - Same? → duplicate, not added ❌
   - Different? → stored in same bucket (linked list) ✅
```

> **hashCode()** → decides **which bucket**
> **equals()** → decides **is it duplicate**

---

## LinkedHashSet

- Has **both properties** : unique elements (like HashSet) + **insertion order preserved**
- Internally uses **LinkedHashMap** (doubly linked list + hash table)
- Slightly slower than HashSet due to maintaining order

```java
LinkedHashSet<String> set = new LinkedHashSet<>();
set.add("C");
set.add("A");
set.add("B");
set.add("A");   // duplicate → ignored
System.out.println(set);  // [C, A, B] (insertion order maintained)
```

---

## TreeSet

- Stores elements in **sorted form** (ascending by default)
- Internally uses **Red-Black Tree** (self-balancing BST)
- Elements must implement `Comparable` or provide a `Comparator`

```java
TreeSet<Integer> set = new TreeSet<>();
set.add(30);
set.add(10);
set.add(20);
set.add(10);   // duplicate → ignored
System.out.println(set);  // [10, 20, 30] (always sorted)

// Descending order
TreeSet<Integer> desc = new TreeSet<>(Collections.reverseOrder());
desc.add(30);
desc.add(10);
desc.add(20);
System.out.println(desc);  // [30, 20, 10]
```

---

## Most used methods

```java
set.add("A");             // add element
set.remove("A");          // remove element
set.contains("A");        // check if exists
set.size();               // total elements
set.isEmpty();            // check if empty
set.clear();              // remove all
```

| Method | Description |
|--------|-------------|
| `add(e)` | Add element (ignored if duplicate) |
| `remove(e)` | Remove element |
| `contains(e)` | Check if element exists |
| `size()` | Total elements |
| `isEmpty()` | Check if empty |
| `clear()` | Remove all elements |

---

## Time Complexity

| Operation | HashSet | LinkedHashSet | TreeSet |
|-----------|---------|---------------|----------|
| `add()` | O(1) | O(1) | O(log n) |
| `remove()` | O(1) | O(1) | O(log n) |
| `contains()` | O(1) | O(1) | O(log n) |
| `size()` | O(1) | O(1) | O(1) |
| Order | ❌ None | ✅ Insertion | ✅ Sorted |

**Why different?**

- **HashSet** → O(1) — uses **hashing**, directly jumps to bucket using hashCode
- **LinkedHashSet** → O(1) — same hashing + extra **linked list** to maintain order (slightly more memory)
- **TreeSet** → O(log n) — uses **Red-Black Tree**, has to compare & traverse tree to find correct position
