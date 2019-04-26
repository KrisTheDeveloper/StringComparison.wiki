# **String Comparison2 Wiki:**

There will be 3 conditional matches.

1) each letter matches, case-insensitive.
2) using special character . matches any character in that index.
3) using special character * matches 0 or more occurrences of previous character(s).

**return** = boolean

**_Examples:_**
1. input string: "abc"; string pattern: "ABC" ----- return true
2. input string: "a.c"; string pattern: "ABC" ----- return true
3. input string: "a*c"; string pattern: "aac" ----- return true
4. input string: "a*c"; string pattern: "abc" ----- return false
5. input string: ".*" ; string pattern: "afde" ---- return true (this is a match any condition)