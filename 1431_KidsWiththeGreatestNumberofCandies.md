---
categories: leetcode
comments: false
tags: null
title: 1431. Kids With the Greatest Number of Candies
---

## [problem](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/description/)
## solution
```c++
class Solution {
public:
    vector<bool> kidsWithCandies(vector<int>& candies, int extraCandies) {
        vector<bool> ret;
        int n = candies.size(), mx =0;
        for(int c:candies) mx = max(mx, c);
        for(int c:candies) ret.push_back( (c+extraCandies)>=mx?true:false );
        return ret;
    }
};
```


## analysis
- time complexity `O(n)`
- space complexity `O(n)`