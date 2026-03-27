# Queue & Stack

## Stack

![Stack](stack.png)

- Follows **LIFO** (Last In, First Out)
- Extends `Vector` class

```java
Stack<Integer> stack = new Stack<>();
```

Most used methods :

```java
stack.push(10);          // add to top
stack.push(20);
stack.push(30);

stack.peek();            // view top element (30), doesn't remove
stack.pop();             // remove & return top element (30)
stack.isEmpty();         // check if empty
stack.size();            // total elements
stack.search(10);        // position from top (1-based), -1 if not found
```

| Method | Description |
|--------|-------------|
| `push(element)` | Add element to top |
| `pop()` | Remove & return top element |
| `peek()` | View top element without removing |
| `isEmpty()` | Check if stack is empty |
| `search(element)` | Position from top (1-based) | 

---

## Queue

![Queue](queue.png)

- Follows **FIFO** (First In, First Out)
- Addition from **rear**, Deletion from **front**
- `Queue` is an interface → use `LinkedList` to create

```java
Queue<Integer> q = new LinkedList<>();
```

Most used methods :

```java
q.offer(10);       // add at rear (returns false if fails)
q.offer(20);
q.offer(30);

q.peek();          // view front element (10), doesn't remove
q.poll();          // remove & return front element (10)
```

### Safe vs Exception-throwing methods

| Operation | Safe (returns null/false) | Throws Exception |
|-----------|--------------------------|------------------|
| **Add** | `offer(element)` | `add(element)` |
| **Remove** | `poll()` | `remove()` |
| **View** | `peek()` | `element()` |

> Use `offer`, `poll`, `peek` — they return `null`/`false` on failure instead of crashing.

---

## PriorityQueue

- Elements are served based on **priority**, not insertion order
- Internally uses **Min-Heap** (binary heap)
- Default priority → **smallest element first** (natural ordering)
- Does **not** allow `null` values

### Default Priority (Min-Heap)

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(30);
pq.offer(10);
pq.offer(20);

System.out.println(pq.peek());  // 10 (smallest first)
System.out.println(pq.poll());  // 10 (removes smallest)
System.out.println(pq.poll());  // 20
System.out.println(pq.poll());  // 30
```

### Custom Priority (Max-Heap / Reverse)

Use `Comparator` to change priority order :

```java
// Max-Heap (largest first)
PriorityQueue<Integer> maxPQ = new PriorityQueue<>(Collections.reverseOrder());
maxPQ.offer(30);
maxPQ.offer(10);
maxPQ.offer(20);

System.out.println(maxPQ.poll());  // 30 (largest first)
System.out.println(maxPQ.poll());  // 20
System.out.println(maxPQ.poll());  // 10
```

Custom object priority :

```java
// Sort by age (ascending)
PriorityQueue<Student> pq = new PriorityQueue<>((a, b) -> a.age - b.age);
```

### Most used methods

| Method | Description |
|--------|-------------|
| `offer(element)` | Add element based on priority |
| `poll()` | Remove & return highest priority element |
| `peek()` | View highest priority element |
| `size()` | Total elements |
| `isEmpty()` | Check if empty |
| `contains(element)` | Check if element exists |

---

## ArrayDeque

- **Double-ended queue** (Deque) — add/remove from **both ends**
- Faster than `Stack` and `LinkedList`
- No `null` values allowed
- Can be used as both **Stack** and **Queue**

```java
ArrayDeque<Integer> deque = new ArrayDeque<>();
```

Most used methods :

```java
// Adding
deque.offerFirst(10);     // add at front
deque.offerLast(20);      // add at rear
deque.offerFirst(5);      // add at front
// deque → [5, 10, 20]

// Viewing
deque.peekFirst();        // 5 (front element)
deque.peekLast();         // 20 (rear element)

// Removing
deque.pollFirst();        // removes & returns 5 (front)
deque.pollLast();         // removes & returns 20 (rear)
```

| Method | Description |
|--------|-------------|
| `offerFirst(e)` | Add at front |
| `offerLast(e)` | Add at rear |
| `peekFirst()` | View front element |
| `peekLast()` | View rear element |
| `pollFirst()` | Remove & return front |
| `pollLast()` | Remove & return rear |
| `size()` | Total elements |
| `isEmpty()` | Check if empty |

### Use as Stack (LIFO)

```java
ArrayDeque<Integer> stack = new ArrayDeque<>();
stack.push(10);       // same as offerFirst
stack.push(20);
stack.peek();         // 20
stack.pop();          // 20
```

### Use as Queue (FIFO)

```java
ArrayDeque<Integer> queue = new ArrayDeque<>();
queue.offer(10);      // same as offerLast
queue.offer(20);
queue.peek();         // 10
queue.poll();         // 10
```
