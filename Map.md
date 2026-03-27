# Map Interface

![Map](map.png)

- Stores data as **key-value** pairs
- **Keys are unique**, values can be duplicate
- `Map` is an interface (not part of Collection interface)

Types :

| Type | Order | Internally Uses |
|------|-------|-----------------|
| `HashMap` | No order | Hash Table |
| `LinkedHashMap` | Insertion order | Hash Table + Linked List |
| `TreeMap` | Sorted by key | Red-Black Tree |

---

## HashMap

```java
HashMap<String, Integer> map = new HashMap<>();
```

### Most used methods

```java
// Adding
map.put("Java", 90);           // add key-value
map.put("Python", 85);
map.put("C++", 75);
map.put("Java", 95);           // duplicate key → value updated to 95

// Accessing
map.get("Java");               // 95
map.getOrDefault("Go", 0);    // 0 (key not found, returns default)

// Checking
map.containsKey("Java");      // true
map.containsValue(85);        // true

// Size
map.size();                    // 3
map.isEmpty();                 // false

// Removing
map.remove("C++");             // removes key-value pair
```

### getOrDefault — how it works

```java
// Without getOrDefault
if (map.containsKey("Go")) {
    int val = map.get("Go");
} else {
    int val = 0;  // default
}

// With getOrDefault (same thing in 1 line)
int val = map.getOrDefault("Go", 0);
```

> Very useful in **frequency counting** :

```java
// Count frequency of each character
String s = "hello";
HashMap<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) {
    freq.put(c, freq.getOrDefault(c, 0) + 1);
}
// {h=1, e=1, l=2, o=1}
```

---

## Iterating a Map

**keySet()** — get all keys :

```java
for (String key : map.keySet()) {
    System.out.println(key);
}
```

**values()** — get all values :

```java
for (int val : map.values()) {
    System.out.println(val);
}
```

**entrySet()** — get both key & value :

```java
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
```

---

## Methods table

| Method | Description |
|--------|-------------|
| `put(key, value)` | Add or update key-value |
| `get(key)` | Get value by key (null if not found) |
| `getOrDefault(key, default)` | Get value or return default |
| `containsKey(key)` | Check if key exists |
| `containsValue(value)` | Check if value exists |
| `remove(key)` | Remove by key |
| `size()` | Total entries |
| `isEmpty()` | Check if empty |
| `keySet()` | Returns all keys as Set |
| `values()` | Returns all values |
| `entrySet()` | Returns all key-value pairs |
| `clear()` | Remove all entries |

---

## TreeMap

- Sorted by **keys** (ascending by default)
- Uses **Red-Black Tree** internally
- All operations → **O(log n)**

```java
TreeMap<String, Integer> map = new TreeMap<>();
map.put("Banana", 2);
map.put("Apple", 5);
map.put("Cherry", 3);

System.out.println(map);
// {Apple=5, Banana=2, Cherry=3}  (sorted by key)

map.firstKey();    // "Apple"
map.lastKey();     // "Cherry"
```
