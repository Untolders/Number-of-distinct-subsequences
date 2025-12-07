Given a string str consisting of lowercase english alphabets, the task is to find the number of distinct subsequences of the string
Note: Answer can be very large, so, ouput will be answer modulo 109+7.

Examples:
```
Input: str = "gfg"
Output: 7
Explanation: 
The seven distinct subsequences are "", "g", "f", "gf", "fg", "gg" and "gfg" .
```
```
Input: str = "ggg"
Output: 4
Explanation: 
The four distinct subsequences are "", "g", "gg", "ggg".
```
Constraints:
1 ≤ |str| ≤ 105
str contains lower case English alphabets


```cpp
class Solution {
  public:
  int distinctSubseq(string &str) {
        const long long mod = 1000000007;
        int n = str.size();
        vector<long long> dp(n + 1);
        vector<int> last(26, -1);
        
        dp[0] = 1;
        
        for (int i = 1; i <= n; i++) {
            dp[i] = (dp[i - 1] * 2) % mod;
            int c = str[i - 1] - 'a';
            if (last[c] != -1) dp[i] = (dp[i] - dp[last[c] - 1] + mod) % mod;
            last[c] = i;
        }
        
        return dp[n];
    }
};

```

