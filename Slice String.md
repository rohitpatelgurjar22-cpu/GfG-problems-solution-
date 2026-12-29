## 01. Slice String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/slice-the-string--141628/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given a string s, slice it so that the output is a substring containing the entire string s except the first and last characters.Examples:Input: s = "Hello"

#### Examples

##### Example 1

- **Output:**
```text
ell
```
- **Explanation:** The first and last character are ignored.Input: s = "World"Output: orlExplanation: The first and last characters are ignored.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 20:45:24
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    string sliceString(string &s) {
        // code here
        string s1="";
        for(int i=1;i<s.size()-1;i++){
             s1 += s[i];
        }
        return s1;
    }
};
```

*Generated on: 12/29/2026, 8:45:53 PM*