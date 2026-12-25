## 01. Check Consonants and Vowels

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/consonants-and-vowels-check-java/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** You are given a string s, containing only lowercase letters. Count the number of vowels and the number of consonants. If vowel count > consonant return 1.If vowel count < consonant return -1.If vowel count = consonant return 0.Examples:Input: s = thequickbrownfoxjumpsoverthelazydog

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: The string contains 6 vowels and 0 consonants. Since the number of consonants is lesser than the number of vowels, the output is 1Input: s = ababOutput: 0Explanation: The string contains 2 vowels and 2 consonants. Since the number of consonants is same as than the number of vowels, the output is 0
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 12:30:31
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int checkString(string& s) {
        // code here
        int vowelCount=0;
        int consCount=0;
        for(int i=0;i<s.size();i++){
            if(s[i]=='a' || s[i]=='e' || s[i]=='i' || s[i]=='o' || s[i]=='u' ){
                vowelCount++;
            }
            else{
                consCount++;
            }
        }
        if(consCount==vowelCount){
            return 0;
        }
        else if(vowelCount>consCount){
            return 1;
        }
        else{
            return -1;
        }
    }
};
```

*Generated on: 12/25/2026, 12:31:42 PM*