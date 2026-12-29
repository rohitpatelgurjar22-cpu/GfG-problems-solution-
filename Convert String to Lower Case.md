## 01. Convert String to Lower Case

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/convert-string-to-lowercase/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given a string s, convert all its characters to lowercase.Examples:Input: s = "ABCddE"

#### Examples

##### Example 1

- **Output:**
```text
"lmnoppqq"
```
- **Explanation:** L, M, N, O, and Q are converted to l, m, n, o and q thus all uppercase characters of the string converted to lowercase letter.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 10:21:50
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    string toLower(string& s) {
        // code here
         
        for(char &c: s){
            
             c=tolower(c);
            
            }
        return s;
    }
    
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-29 10:19:00
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    string toLower(string& s) {
        // code here
         
        for(int i=0;i<s.size();i++){
            
            if(s[i]>='A' && s[i]<='Z' ){
                s[i]=s[i]-'A'+'a';
            
            }
        }
        return s;
    }
    
};
```

*Generated on: 12/29/2026, 10:21:55 AM*