---
title: Dynamic Programming
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Max Array Sum
```c++
// Complete the maxSubsetSum function below.
int maxSubsetSum(vector<int> arr) {
    //  -2  1   3   -4  5
    //  0   1   3   3   8
    int n = arr.size();
    vector<int> dp(n,0);
    dp[0] = max(0,arr[0]);
    if(n==1) return dp.back();
    dp[1] = max(arr[1], dp[0]);
    for(int i=1;i<n;++i){
        dp[i] = max(arr[i] + dp[i-2], dp[i-1]);
    }
    return dp.back();
}
```
