# ICollection extensions

## AddRange
`void AddRange<T>(this ICollection<T> collection, IEnumerable<T> toAdd)`
  
Simple foreach with adding each item to collection \(using [ICollection\<T\>.Add](https://msdn.microsoft.com/en-us/library/63ywd54z(v=vs.110).aspx)\).

## RemoveRange
`void RemoveRange<T>(this ICollection<T> collection, IEnumerable<T> toRemove)`
  
Simple foreach with removing each item from collection \(using [ICollection\<T\>.Remove](https://msdn.microsoft.com/en-us/library/bye7h94w(v=vs.110).aspx)\).

## RemoveIf
`ICollection<T> RemoveIf<T>(this ICollection<T> collection, Func<T, bool> predicate)`
  
Collection is filtered using given predicate. Returned items are removed from collection.