# Utility Classes (`Arrays` & `Collections`)

Java provides two utility classes full of static methods to work with standard arrays (`[]`) and Collections (like `List`, `Set`).

## Arrays

Operations on normal array (`int[]`, `String[]`, etc.)

```java
int[] arr = { 5, 2, 8, 1, 9 };

// 1. Sort (O(n log n))
Arrays.sort(arr);             // [1, 2, 5, 8, 9]

// 2. Binary Search (Must be sorted first!)
int index = Arrays.binarySearch(arr, 8);  // returns 3

// 3. Fill array with specific value
Arrays.fill(arr, 10);         // [10, 10, 10, 10, 10]

// Print array easily
System.out.println(Arrays.toString(arr));
```

## Collections

Operations on Collections (`ArrayList`, `HashSet`, etc.)

```java
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
list.add(5);
list.add(20);
list.add(5);

// 1. Min and Max
int min = Collections.min(list);   // 5
int max = Collections.max(list);   // 20

// 2. Frequency (count occurrences)
int count = Collections.frequency(list, 5);  // 2 (5 appears twice)

// 3. Other useful methods
Collections.sort(list);           // sorts the list
Collections.reverse(list);        // reverses order
```
