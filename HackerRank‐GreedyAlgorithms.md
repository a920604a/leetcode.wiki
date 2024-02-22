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

## Minimum Absolute Difference in an Array
```c++
int minimumAbsoluteDifference(vector<int> arr) {
    sort(arr.begin(), arr.end());
    int ret = INT_MAX;
    for(int i=1;i<arr.size() ; ++i){
        ret = min(ret, abs(arr[i] - arr[i-1]));
    }
    return ret;
}
```

## Greedy Florist
```c++
int getMinimumCost(int k, vector<int> c) {
    int n = c.size();
    sort(c.begin(), c.end());
    int ret = 0, times = 1;
    int cur=k;
    for(int i=n-1;i>-1 ; i--){
        if(cur>0){
            ret+=times*c[i];
            cur--;
        }
        if(cur==0){
            cur = k;
            times++;
        }
    }
    return ret;
}
```
## Reverse Shuffle Merge