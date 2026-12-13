# JavaScript / TypeScript — before/after scenarios

Idiomatic JS/TS uses `Array`, `Map`, and `Set` (all built-in, all ES2015+). The big gap: **JS/TS has no built-in priority queue / binary heap and no built-in balanced tree / ordered map.** For those you either pull in a small library or write a short class. TypeScript adds static types but the runtime structures are identical to JS; type the generics for safety (`Map<string, number>`, `Set<string>`, a `Stack<T>` class, etc.).

General idiom notes:
- `Array` is the default sequence. `push`/`pop` (the end) are O(1) amortized; `shift`/`unshift` (the front) are **O(n)** because indices renumber.
- `Map` preserves insertion order and accepts any key type; prefer it over a plain object `{}` for dynamic/keyed collections and for non-string keys. Objects are fine for fixed-shape records.
- `Set` gives O(1) average membership; use it instead of `Array.includes()` in loops.

---

## 1. Back-button / undo history → array as a stack (strict push/pop)

**Inefficient:** treating an array as a stack but popping from the front with `shift()` — O(n) per pop.

```ts
// ANTI-PATTERN: shift() is O(n)
const history: string[] = [];
history.push(url);          // visit
const prev = history.shift(); // O(n) — wrong end
```

**Recommended:** use the array strictly as a stack: `push`/`pop` at the end, O(1). For clarity and type-safety, a tiny `Stack<T>` wrapper documents intent and prevents accidental front operations.

```ts
// Idiomatic: array as a stack
const history: string[] = [];
history.push(url);          // O(1)
const prev = history.pop(); // O(1), LIFO
const top = history[history.length - 1]; // peek, O(1)

// Optional typed wrapper that enforces stack semantics:
class Stack<T> {
  private items: T[] = [];
  push(x: T): void { this.items.push(x); }      // O(1)
  pop(): T | undefined { return this.items.pop(); } // O(1)
  peek(): T | undefined { return this.items.at(-1); }
  get size(): number { return this.items.length; }
}
```

- **Big-O:** `shift()` O(n) → `pop()` O(1). Loop of n: O(n²) → O(n).
- **Rule of thumb:** LIFO → array `push`/`pop` only. Never `shift()`/`unshift()` for stack/queue work.

---

## 2. Membership testing → Set

**Inefficient:** `array.includes(x)` is a linear scan — O(n).

```ts
// ANTI-PATTERN: O(n) per check → O(n*m) in a loop
const blocked: string[] = [...];
for (const user of incoming) {
  if (blocked.includes(user)) { /* ... */ }  // O(n) each
}
```

**Recommended:** a `Set` gives O(1) average lookup.

```ts
const blocked = new Set<string>([...]);
for (const user of incoming) {
  if (blocked.has(user)) { /* ... */ }       // O(1) average
}
```

- **Big-O:** lookup O(n) → O(1) average; loop O(n·m) → O(m).
- **Rule of thumb:** repeated `includes()` in a loop → build a `Set` once and use `has()`.

---

## 3. Frequency counting / key-value lookup → Map (or object)

**Inefficient:** an array of pairs you scan with `find()` to locate a key — O(n) per update.

```ts
// ANTI-PATTERN: linear find() to locate the entry to update
const counts: [string, number][] = [];
for (const w of words) {
  const entry = counts.find(e => e[0] === w);  // O(n)
  if (entry) entry[1]++;
  else counts.push([w, 1]);
}
```

**Recommended:** a `Map` — O(1) average get/set, preserves insertion order, any key type.

```ts
const freq = new Map<string, number>();
for (const w of words) {
  freq.set(w, (freq.get(w) ?? 0) + 1);   // O(1) average
}
```

A plain object `{}` also works for string keys, but `Map` is preferred for dynamic key sets, non-string keys, and safe iteration (no prototype pitfalls).

- **Big-O:** per update O(n) → O(1) average; overall O(n²) → O(n).
- **Rule of thumb:** keyed lookup or counting → `Map`. Use a plain object only for fixed, known-shape records.

---

## 4. FIFO task queue → avoid shift(); index pointer or deque

**Inefficient:** an array where you dequeue with `shift()` — O(n) per dequeue.

```ts
// ANTI-PATTERN: O(n) per dequeue
const queue: Task[] = [];
queue.push(task);            // enqueue
const next = queue.shift();  // O(n) — renumbers all indices
```

**Recommended:** there's no built-in queue. For small/medium queues a head-index pointer avoids the shift cost and amortizes to O(1); for heavy use, a small ring-buffer/linked deque class or a library (e.g., `@datastructures-js/queue`, `denque`).

```ts
// Idiomatic O(1)-amortized queue using a moving head index
class Queue<T> {
  private items: T[] = [];
  private head = 0;
  enqueue(x: T): void { this.items.push(x); }          // O(1)
  dequeue(): T | undefined {
    if (this.head >= this.items.length) return undefined;
    const x = this.items[this.head++];                  // O(1) amortized
    if (this.head > 1000 && this.head * 2 >= this.items.length) {
      this.items = this.items.slice(this.head);         // occasional compaction
      this.head = 0;
    }
    return x;
  }
  get size(): number { return this.items.length - this.head; }
}
```

- **Big-O:** dequeue O(n) → O(1) amortized.
- **Rule of thumb:** FIFO → never `shift()` in a hot loop. Use a head-index queue or a queue library. (Note: JS/TS ships no queue type — this is a known standard-library gap.)

---

## 5. Maintaining sorted order with frequent inserts → library (no built-in tree)

**Inefficient:** push then `sort()` after every insert — O(n log n) per insert.

```ts
// ANTI-PATTERN: re-sort on every insert
const data: number[] = [];
data.push(x);
data.sort((a, b) => a - b);   // O(n log n) every time
```

**Reality for JS/TS:** there is **no built-in balanced tree or ordered map**. Options, in order of preference:
- A library that keeps order: e.g., `@datastructures-js/binary-search-tree`, `js-sdsl` (`OrderedMap`/`OrderedSet`), or `sorted-btree`. These give O(log n) inserts with ordered iteration and range queries.
- If you only sort **once** then read, keep a plain array and binary-search it.
- A hand-rolled binary insert (`splice` at the found index) keeps order but the `splice` shift is O(n) — fine only when inserts are rare.

```ts
// Library example (js-sdsl): O(log n) ordered insert
import { OrderedSet } from 'js-sdsl';
const data = new OrderedSet<number>();
data.insert(x);                       // O(log n), stays sorted
// ordered iteration and bounds available via iterators

// Binary search into an already-sorted array (read-only after one sort):
function lowerBound(arr: number[], target: number): number {
  let lo = 0, hi = arr.length;        // O(log n)
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (arr[mid] < target) lo = mid + 1; else hi = mid;
  }
  return lo;
}
```

- **Big-O:** maintain-order O(n log n) per insert → O(log n) with an ordered structure.
- **Rule of thumb:** order must persist across many inserts → use an ordered-map/tree library. Sort once and read → array + binary search. Don't hand-roll a balanced tree unless it's a learning exercise.

---

## 6. Fast min/max retrieval → heap (library or small class)

**Inefficient:** `Math.min`/scan or `sort()` to grab the smallest each time — O(n) (or O(n log n)).

```ts
// ANTI-PATTERN: O(n log n) sort just to read the smallest
jobs.sort((a, b) => a.priority - b.priority);
const min = jobs.shift();   // and shift() is another O(n)
```

**Recommended:** a binary heap gives O(log n) push/pop and O(1) peek. JS/TS has **no built-in heap**; use a library (`@datastructures-js/priority-queue`, `heap-js`) or a compact class.

```ts
// Minimal binary min-heap
class MinHeap<T> {
  private a: T[] = [];
  constructor(private less: (x: T, y: T) => boolean) {}
  get size(): number { return this.a.length; }
  peek(): T | undefined { return this.a[0]; }           // O(1)
  push(v: T): void {                                     // O(log n)
    this.a.push(v);
    let i = this.a.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.less(this.a[i], this.a[p])) { [this.a[i], this.a[p]] = [this.a[p], this.a[i]]; i = p; }
      else break;
    }
  }
  pop(): T | undefined {                                 // O(log n)
    if (this.a.length === 0) return undefined;
    const top = this.a[0], last = this.a.pop()!;
    if (this.a.length) {
      this.a[0] = last;
      let i = 0;
      for (;;) {
        const l = 2 * i + 1, r = l + 1; let s = i;
        if (l < this.a.length && this.less(this.a[l], this.a[s])) s = l;
        if (r < this.a.length && this.less(this.a[r], this.a[s])) s = r;
        if (s === i) break;
        [this.a[i], this.a[s]] = [this.a[s], this.a[i]]; i = s;
      }
    }
    return top;
  }
}
const pq = new MinHeap<{priority: number}>((x, y) => x.priority < y.priority);
```

- **Big-O:** repeated min O(n)/O(n log n) → O(log n) extract, O(1) peek.
- **Rule of thumb:** repeated min/max or priority scheduling → a heap. Note this is another standard-library gap in JS/TS; prefer a vetted library unless the heap is tiny.

---

## 7. Insertion/deletion in the middle → array.splice vs. a real linked list

**Inefficient (in theory):** `array.splice(i, ...)` in the middle shifts elements — O(n).

```ts
arr.splice(i, 0, item);   // O(n): inserts and shifts the tail
arr.splice(i, 1);         // O(n): removes and shifts
```

**Recommended (in theory):** a doubly linked list gives O(1) insert/remove *at a node you already hold*.

```ts
class Node<T> { constructor(public value: T, public prev: Node<T> | null = null, public next: Node<T> | null = null) {} }
// removing a held node is O(1):
function remove<T>(n: Node<T>): void {
  if (n.prev) n.prev.next = n.next;
  if (n.next) n.next.prev = n.prev;
}
```

- **Big-O:** middle insert/delete *at a held node* O(n) → O(1).
- **Caveat — read before switching:** finding the node by index is O(n), and pointer chasing has poor cache locality, so in practice arrays usually beat linked lists in JS even for middle ops. A linked list pays off only in node-holding patterns (e.g., an LRU cache pairing a `Map` with a doubly linked list for O(1) eviction). Otherwise keep the array.
- **Rule of thumb:** "many middle inserts" alone doesn't justify a linked list — measure. Use one only when you hold the node and aren't indexing in.
