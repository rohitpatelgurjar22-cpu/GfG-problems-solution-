## 01. Concatenate and Reverse

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/java-strings-set-15112/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given two strings s1 and s2, join s1 and s2 into one string, reverse it, and return the reversed string.Examples:Input: s1 = "Geeks", s2 = "forGeeks"

#### Examples

##### Example 1

- **Output:**
```text
"skeeGrofskeeG"
```
- **Explanation:** Joining s1 and s2 to get "GeeksforGeeks" then reversing it to "skeeGrofskeeG".

##### Example 2

- **Input:**
```text
s1 = "Practice", s2 = "Geeks"
```
- **Output:**
```text
"skeeGecitcarP"
```
- **Explanation:** Joining s1 and s2 to get "PracticeGeeks" then reversing it to"skeeGecitcarP".

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s1| + |s2|)
- **Expected Auxiliary Space Complexity:** O(|s1| + |s2|)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 21:28:36
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    string concatReverse(string &s1, string &s2) {
        // code here
        string result=s1+s2;
        string reverse;
        for(int i=result.size()-1;i>=0;i--){
            reverse+=result[i];
        }
        return reverse;
    }
};
```

*Generated on: 12/29/2026, 9:29:07 PM*