# Regex extensions

## IsValidRegex
`bool IsValidRegex(this string pattern)`
  
Checks if given pattern is valid regex. Checking is done in very simple way and will return false if:
* pattern will be empty
* or [Regex.Match\(\"\", pattern\)](https://msdn.microsoft.com/en-us/library/0z2heewz(v=vs.110).aspx) will throw exception

In any other case this function will return true.