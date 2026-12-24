## 01. Matrix Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/2d-world-1614085379/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given a square matrix mat[][], print all its elements in row-major order, where each row is printed in a new line and the elements in a row are printed from left to right.Examples: Input: mat[][] = [[1 2 3], [4 5 6], [7 8 9]]

#### Examples

##### Example 1

- **Output:**
```text
1 2 34 5 6 7 8 9
```
- **Explanation:** The elements of the matrix are printed row by row, from left to right.

##### Example 2

- **Input:**
```text
mat[][] = [[5]]
```
- **Output:**
```text
5
```
- **Explanation:** The matrix contains only one element, which is printed.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 18:43:00
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void twoDimensional(vector<vector<int>> &mat) {
        // code here
        for(int i=0;i<mat.size();i++){
            for(int j=0;j<mat[i].size();j++){
                cout<<mat[i][j]<<" ";
            }
            cout<<endl;
        }
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-24 18:34:25
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void twoDimensional(vector<vector<int>> &mat) {
        // code here
        for(int i=0;i<mat.size();i++){
            for(int j=0;j<mat[i].size();j++){
                cout<<mat[i][j]<<" ";
            }
            cout<<endl;
        }
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-24 12:22:44
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    void twoDimensional(vector<vector<int>> &mat) {
        // code here
        for(int i=0;i<mat.size();i++){
            for(int j=0;j<mat[i].size();j++){
                cout<<mat[i][j]<<" ";
            }
            cout<<endl;
        }
    }
};
```

#### Solution 4 (C++)

- **Submitted:** 2026-12-24 12:06:20
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    void twoDimensional(vector<vector<int>> &mat) {
        // code here
        for(int i=0;i<mat.size();i++){
            for(int j=0;j<mat[i].size();j++){
                cout<<mat[i][j]<<" ";
            }
            cout<<endl;
        }
    }
};
```

*Generated on: 12/24/2026, 6:44:51 PM*