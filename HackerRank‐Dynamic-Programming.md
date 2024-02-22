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
## Candies
```c++
long candies(int n, vector<int> arr) {
    //  4   6   4   5   6   2
    //  1   2   1   2   3   1
    //
    
    //  2   4   2   6   1   7   8   9   2   1
    //  1   2   1   2   1   2   3   4   1   1
    //                                  2   1
    vector<int> l(n,1),r(n,1);
    for(int i=1;i<n;++i){
        if(arr[i] > arr[i-1]) l[i]+=l[i-1];
    }
    for(int i=n-2;i>-1 ; i--){
        if(arr[i] > arr[i+1]) r[i]+=r[i+1];
    }
    long total = 0;
    for(int i=0;i<n;++i) {
        total+=max(l[i], r[i]);
    }
    return total;
}
```
## Abbreviation
## Decibinary Numbers