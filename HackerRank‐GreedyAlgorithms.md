---
title: GreedyAlgorithms
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Max Min
```c++
int maxMin(int k, vector<int> arr) {
    sort(arr.begin(), arr.end());
    int n = arr.size();
    int ret = INT_MAX;
    for(int i=k-1;i<n;++i){
        int mn = arr[i], mx=arr[i];
        for(int j=i-k+1 ; j<=i;++j){
            mx = max(mx, arr[j]);
            mn = min(mn, arr[j]);
        }
        ret = min(ret, mx-mn);
    }
    return ret;
}
```

## Luck Balance
```c++
int luckBalance(int k, vector<vector<int>> contests) {
    int ret = 0;
    sort(contests.begin(), contests.end(), [](vector<int> &a, vector<int>&b){
        return a[0]>b[0];
    });
    for(vector<int> contest:contests){
        int l = contest[0], t = contest[1];
        if(t==0) ret+=l;
        else{
            if(k>0){
                ret+=l;
                k--;
            }
            else ret-=l;
        }
    }
    return ret;
}

````
