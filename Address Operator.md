## 01. Address Operator

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/address-operator/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given a variable a, store its address in variable addr. Then, print the value of variable a using addr without newline.Examples :Input: a = 4 Output: 4 Input: a = 61

#### Examples

##### Example 1

- **Output:**
```text
61
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 21:30:52
- **Status:** Correct
- **Marks:** 2

```cpp
void printUsingAddress() {
    int a;
    cin >> a;
    int *addr;

    // code here
    addr=&a;
    cout<<*addr;
}
```

*Generated on: 12/29/2026, 9:34:37 PM*