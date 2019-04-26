# **String Comparison2 Wiki:**

There will be 3 conditional matches.

1) each letter matches, case-insensitive.
2) using special character . matches any character in that index.
3) using special character * matches 0 or more occurrences of previous character(s).

**return** = boolean

**constraint** = Any characters after matchAny condition will be ignored in the pattern.

**_Examples:_**
1. string pattern: "abc"; input string: "ABC" ----- return true
2. string pattern: "a.c"; input string: "ABC" ----- return true
3. string pattern: "a*c"; input string: "aac" ----- return true
4. string pattern: "a*c"; input string: "abc" ----- return false
5. string pattern: ".*" ; input string: "afde" ---- return true (this is a matchAny condition)