# Python Iterables and Iterators: Short Notes

## Iterable
- An **iterable** is an object that holds zero, one or many elements and can return them **one at a time**.
- You can loop over it with `for`.
- **⭐ Rule of thumb:** if you can loop over it, it's an iterable.

Examples of iterables:
```python
for i in range(3):     # range()
    print(i)

for ch in 'Hi':        # string
    print(ch)

for rank in ['high', 'medium', 'low']:   # list, tuple
    print(rank)
```

## Iterator
- An **iterator** is the object that performs the iteration.
- **⭐ Get one with `iter()`**, then get elements with `next()`.

```python
colors = ['red', 'green', 'blue']
it = iter(colors)

print(next(it))   # red
print(next(it))   # green
print(next(it))   # blue
next(it)          # StopIterationError: no more elements
```

## Key points
- **⭐ Iterators are stateful.** Once an element is consumed, it's gone.
- **⭐ An iterator is also an iterable,** so you can loop over it. Looping uses up its elements.
- Calling `iter()` on an iterator returns the **same** iterator.

```python
it = iter(['red', 'green'])
print(list(it))   # ['red', 'green']
print(list(it))   # []  already used up
```

## Summary
| Term | Meaning | Example |
|---|---|---|
| Iterable | Can be looped over | list, tuple, string, `range()` |
| Iterator | Gives one element at a time | `iter(my_list)` |
| `iter()` | Gets an iterator from an iterable | `iter([1, 2])` |
| `next()` | Gets the next element | `next(it)` |

## Interview questions
1. **What's the difference between an iterable and an iterator?** An iterable can be looped over; an iterator is the object that tracks the position and returns elements.
2. **Is a list an iterator?** No. It's an iterable, but `next(my_list)` raises `TypeError`. You need `iter(my_list)` first.
3. **Why does a second loop over the same iterator print nothing?** The iterator is stateful and its elements were already consumed.
4. **What does `for` do behind the scenes?** It calls `iter()` on the object, then calls `next()` until `StopIteration` is raised.