## 01. String Functions

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/string-functions-i/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given two strings s1 and s2, perform the following operations on s1:trim() should remove all leading and trailing spaces from s1.exists() should find the first occurrence of s2 in s1 and return its index. If s2 is not present, return -1.titleIt() should convert the first character of each word in s1 to uppercase.casesSwap() should swap the case of every character in s1.Implement these operations and return the required results.Examples:Input: s1 = "hello", s2 = "llo"

#### Examples

##### Example 1

- **Explanation:** hello 2 Hello HELLOInput: s1 = " Hello World ", s2 = "geek" Hello World -1 Hello WorldhELLO wORLD

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 12:36:34
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    string trim(string &s1) {
        int start = 0;
        int end = s1.size() - 1;
        string str = "";

        while (start <= end && s1[start] == ' ') {
            start++;
        }

        while (end >= start && s1[end] == ' ') {
            end--;
        }

        for (int i = start; i <= end; i++) {
            str.push_back(s1[i]);
        }

        return str;
    }

    int exists(string &s1, string &s2) {
        // code here
        size_t pos = s1.find(s2);

           if (pos != string::npos) {
               return pos;
           }
           return -1;
        
        
    }

    string titleIt(string &s1) {
            string res = s1;
            if (!res.empty() && res[0] >= 'a' && res[0] <= 'z') {
                res[0] = res[0] - 'a' + 'A';
            }
            for (int i = 1; i < res.size(); i++) {
                if (res[i - 1] == ' ' && res[i] >= 'a' && res[i] <= 'z') {
                    res[i] = res[i] - 'a' + 'A';
                }
            }
            return res;
        }

        string casesSwap(string &s1) {
            string res = s1;
            for (int i = 0; i < res.size(); i++) {
                if (res[i] >= 'a' && res[i] <= 'z') {
                    res[i] = res[i] - 'a' + 'A';
                }
                else if (res[i] >= 'A' && res[i] <= 'Z') {
                    res[i] = res[i] - 'A' + 'a';
                }
            }
            return res;
        }
};
```

*Generated on: 12/27/2026, 12:37:04 PM*