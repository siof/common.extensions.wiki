# IEnumerable extensions

## ToString
`string ToString<T>(this IEnumerable<T> collection)`
`string ToString<T>(this IEnumerable<T> collection, char separator)`
`string ToString<T>(this IEnumerable<T> collection, string separator)`
  
Uses [StringBuilder](https://msdn.microsoft.com/en-us/library/system.text.stringbuilder(v=vs.110).aspx) to produce string. Each item is 'converted' to string using [ToString\(\)](https://msdn.microsoft.com/en-us/library/system.object.tostring(v=vs.110).aspx) method with optional separator added after each element.

## ForEach
`void ForEach<T>(this IEnumerable<T> collection, Action<T> action)`
  
Iterates through collection and invokes action on each element.

## SplitToList
`List<List<T>> SplitToList<T>(this IEnumerable<T> collection, uint chunkSize)`
  
Splits collection to list of lists. Each list has size lower or equal to requested in second parameter.