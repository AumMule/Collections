# List Interface & Iterators

- Ordered collection (keeps insertion order)
- Allows duplicates
- Index-based access (starts from 0)

Types : `ArrayList`, `LinkedList`, `Vector`, `Stack`

---

## ArrayList

- Uses dynamic array internally
- Fast for **read/access** (`get`), slow for **insert/delete** in middle

```java
ArrayList<String> list = new ArrayList<>();
```

Most used methods :

```java
list.add("A");           // add at end
list.add(0, "B");        // add at index
list.get(0);             // access element
list.set(0, "C");        // update element
list.remove(0);          // remove by index
list.size();             // total elements
list.contains("A");      // check if exists
list.clear();            // remove all
```

---

## LinkedList

- Uses doubly linked list internally
- Fast for **insert/delete**, slow for **access**

```java
LinkedList<String> list = new LinkedList<>();
```

Most used methods :

```java
list.add("A");           // add at end
list.addFirst("B");      // add at start
list.addLast("C");       // add at end
list.getFirst();         // first element
list.getLast();           // last element
list.removeFirst();      // remove first
list.removeLast();       // remove last
```

---

## ArrayList vs LinkedList

| | ArrayList | LinkedList |
|--|-----------|------------|
| Access | Fast | Slow |
| Insert/Delete | Slow | Fast |
| Memory | Less | More |
| Best for | Reading data | Frequent add/remove |

---

## Iterator

- Used to loop through a collection one element at a time
- Can **remove** elements while iterating (for-each can't)

```java
ArrayList<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String val = it.next();    // get next element
    System.out.println(val);
    it.remove();               // safely remove during iteration
}
```

Most used methods :

| Method | Description |
|--------|-------------|
| `hasNext()` | Returns true if more elements exist |
| `next()` | Returns the next element |
| `remove()` | Removes the last returned element |

---

## ListIterator

- Works only with `List` (ArrayList, LinkedList)
- Can go **both directions** (forward & backward)
- Can **add** and **set** elements while iterating

```java
ArrayList<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");

ListIterator<String> it = list.listIterator();

// forward
while (it.hasNext()) {
    System.out.println(it.next());
}

// backward
while (it.hasPrevious()) {
    System.out.println(it.previous());
}
```

Extra methods over Iterator :

| Method | Description |
|--------|-------------|
| `hasPrevious()` | Check if previous element exists |
| `previous()` | Returns previous element |
| `add(element)` | Insert element at current position |
| `set(element)` | Replace last returned element |
