# Tuple operations

Choose an operation by what you want to do with the tuple. Examples use
`namespace st = supertuple;` and the [public header](../installation.md).

## Reading the signatures

The operation pages use shorthand for the public overloads. In tuple
parameters, `T` and `U` stand for SuperTuple types. For example, in
`apply(const T& tuple, F&& lambda, A&&... args)`, `F` is the callable type
and `A` represents zero or more extra argument types.

For `apply`, `T&& tuple` denotes the overload for a mutable rvalue tuple.
The `const T&` overload also accepts mutable lvalues. Both overloads pass
the extra arguments to each call.

See [ownership and references](../tuples.md#ownership-and-references) before
storing a result that may refer to another object.

## Access operations

| Function | Purpose |
| --- | --- |
| [get](get.md) | Read or reference an element by index or unique type |
| [set](set.md) | Assign to an element in place |
| [tie](tie.md) | Bind variables or array elements by reference |

## List operations

| Function | Purpose |
| --- | --- |
| [head](head.md), [last](last.md) | Access the first or last element |
| [tail](tail.md), [init](init.md) | Drop the first or last element |
| [append](append.md), [prepend](prepend.md) | Add one element at either end |
| [concat](concat.md) | Join tuples in order |
| [reverse](reverse.md) | Reverse element order |
| [select](select.md) | Choose and reorder elements by index |

## Folding and scanning

| Function | Purpose |
| --- | --- |
| [foldl, foldr](fold.md) | Reduce from the left or right to a single result |
| [scanl, scanr](scan.md) | Keep each intermediate accumulator |

## Transformation operations

| Function | Purpose |
| --- | --- |
| [apply](apply.md) | Map a callable over individual elements |
| [zip](zip.md) | Pair corresponding elements up to the shorter length |
| [zipwith](zipwith.md) | Combine corresponding elements with a callable |
| [convert](convert.md) | Initialize a destination object from tuple elements |

## Iteration and unpacking

| Function | Purpose |
| --- | --- |
| [foreach, rforeach](foreach.md) | Visit elements in order or reverse order for side effects |
| [forward](forward.md) | Invoke a callable once with all elements as arguments |

For `to_std` and `from_std`, see [interoperability](../interop.md).
