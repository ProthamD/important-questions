# Algorithm Solutions

This repository contains C++ solutions to two classical algorithmic problems:

1. **3Sum**
2. **Longest Palindromic Substring** *(Note: this is the substring, not subsequence)*

---

## 1. 3Sum

### Problem
Given an array `nums` of integers, find all unique triplets `(a, b, c)` such that `a + b + c = 0`.

### Intuition

The goal is to find all combinations of three numbers that sum to zero, without returning duplicate triplets. To do this efficiently:

- **Sort the array** so it's easier to skip duplicates and use the two-pointer technique.
- For each number in the sorted list, treat it as a fixed "anchor" of the triplet. Only consider numbers after it for the other two slots.
- Use **two pointers** (`j`, `k`) to search for pairs that, combined with the anchor, sum to zero:
  - If the sum is less than zero, move the left pointer (`j`) up (try a larger value).
  - If the sum is more than zero, move the right pointer (`k`) down (try a smaller value).
  - If exactly zero, record the triplet and skip over any duplicate values at both pointers.
- **Skip duplicate anchors** to avoid repeated results.

### C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        int target = 0;
        vector<vector<int>> res;
        int n = nums.size();
        sort(nums.begin(), nums.end());
        for(int i = 0; i < n-2;i++){
            if(i > 0 && nums[i] == nums[i-1]) continue;
            int j = i+1, k = n -1;
            while(j < k){
                int sum = nums[i] + nums[j] + nums[k];
                if(sum == target){
                    vector<int> cur={nums[i], nums[j], nums[k]};
                    res.push_back(cur);
                    j++;
                    k--;
                    while(j < k && nums[j] == nums[j-1]) j++;
                    while(k > j && nums[k] == nums[k+1]) k--;
                }
                else if(sum < target) j++;
                else k--;
            }
        }
        return res;
    }
};
```

---

## 2. Longest Palindromic Substring

### Problem
Given a string `s`, find the longest substring which is a palindrome.

### Intuition

- A palindrome reads the same forwards and backwards.
- Use a **recursive helper** with memoization (`dp`) to check if a substring is a palindrome:
  - If the characters at the ends match, recursively check the inner substring.
  - Use memoization to prevent redundant checking.
- **Iterate over all substrings** to find the longest palindromic one:
  - For each possible start and end index, check with the helper if it is a palindrome.
  - Keep track of the longest such substring found.

### C++ Solution

```cpp
class Solution {
public:
    bool solve(string &s,vector<vector<int>>& dp,int i, int j){
        if(i >= j){
            return 1;
        }
        if(dp[i][j] != -1) return dp[i][j];
        if(s[i] == s[j]) return dp[i][j] = solve(s,dp,i+1,j-1);
        else return dp[i][j] = 0;
    }

    string longestPalindrome(string s) {
        int n = s.size();
        vector<vector<int>> dp(n, vector<int> (n,-1));
        int maxlen = INT_MIN;
        int sp = 0;
        for(int i = 0 ; i <= n-1;i++){
            for(int j  = i; j <= n-1;j++){
                if(solve(s,dp,i,j)){
                    if(maxlen  < j - i + 1){
                        maxlen = j-i+1;
                        sp = i;
                    }
                }
            }
        }
        return s.substr(sp,maxlen);
    }
};
```

---

## How To Use

- Each algorithm is in a separate C++ class named `Solution`.
- Add your test cases in a `main()` function and use these methods to get results.

### Example Usage

#### 3Sum

```cpp
Solution sol;
vector<int> nums = {-1, 0, 1, 2, -1, -4};
auto result = sol.threeSum(nums);
// result: [[-1, -1, 2], [-1, 0, 1]]
```

#### Longest Palindromic Substring

```cpp
Solution sol;
string s = "babad";
string longest = sol.longestPalindrome(s);
// longest: "bab" or "aba"
```

---

### Notes

- The provided code for the palindrome problem solves for the **longest palindromic substring** (not subsequence, which is a different problem).
- Contributions and corrections are welcome!
