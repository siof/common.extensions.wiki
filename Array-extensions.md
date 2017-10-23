# Array extensions

## ArraysEqual
`bool ArraysEqual<T>(this T[] array1, T[] array2)`
  
Checks if arrays are equal. Checking is done by using [default EqualityComparer](https://msdn.microsoft.com/en-us/library/ms224763(v=vs.110).aspx) for type of array.

## Clear
`void Clear<T>(this T[] array)`
  
Clear array by using [Array.Clear](https://msdn.microsoft.com/en-us/library/system.array.clear%28v=vs.110%29.aspx) method