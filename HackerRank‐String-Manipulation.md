---
title: String Manipulation
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Strings: Making Anagrams

```c++
int makeAnagram(string a, string b) {
    vector<int> vec1(26,0), vec2(26,0);
    for(char c:a) vec1[c-'a']++;
    for(char c:b) vec2[c-'a']++;
    int count =0;
    for(int i=0;i<26;++i) count+=abs(vec2[i] - vec1[i]);
    return count;
}
```
## Alternating Characters
```c++
int alternatingCharacters(string s) {
    //AAAA
    int n = s.size(), count=0;
    char pre = s[0];
    for(int i=1;i<n;++i){
        if(s[i]==pre){
            count++;
        }
        pre = s[i];
    }
    return count;
}
```
## Sherlock and the Valid String
## Special String Again
## Common Child
```c++
int commonChild(string s1, string s2) {
    //      s   a   l   l   y
    //
    //h     0   0   0   0   0
    //a         1   1   1   1
    //r         1   1   1   1   
    //r         1   1   1   1
    //y                     2
    int n= s1.size(), m=s2.size();
    vector<vector<int>> dp(n+1, vector<int>(m+1,0));
    for(int i=1;i<n+1;i++){
        for(int j=1;j<m+1;++j){
            if(s1[i-1] == s2[j-1]) dp[i][j] = 1 + dp[i-1][j-1];
            else dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[n][m];
}
```
