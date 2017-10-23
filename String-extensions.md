# String extensions

## ReplaceSafe
`string ReplaceSafe(this string str, char from, char to)`
`string ReplaceSafe(this string str, string from, string to)`
  
Same as [String.Replace](https://msdn.microsoft.com/en-us/library/system.string.replace(v=vs.110).aspx) but with checking if object exists.

## IsEmptyOrWhiteSpace
`bool IsEmptyOrWhiteSpace(this string str)`
  
Same as [string.IsNullOrWhiteSpace](https://msdn.microsoft.com/en-us/library/system.string.isnullorwhitespace(v=vs.110).aspx) but can be used as object method.

## IsNotEmptyOrWhiteSpace
`bool IsNotEmptyOrWhiteSpace(this string str)`
  
Result of `!str.IsEmptyOrWhiteSpace()`

## TrimSafe TrimStartSafe TrimEndSafe
`string TrimSafe(this string str, params char[] trimChars)`

`string TrimStartSafe(this string str, params char[] trimChars)`

`string TrimEndSafe(this string str, params char[] trimChars)`
  
Same as [String.Trim](https://msdn.microsoft.com/en-us/library/d4tt83f9(v=vs.110).aspx)/[String.TrimStart](https://msdn.microsoft.com/en-us/library/system.string.trimstart(v=vs.110).aspx)/[String.TrimEnd](https://msdn.microsoft.com/en-us/library/system.string.trimend(v=vs.110).aspx) but with checking if object exists.

## IsAlfaNumeric
`bool IsAlfaNumeric(this string str)`
  
Simplification for `str.IfNotNull(strVal => strVal.All(char.IsLetterOrDigit), false)`