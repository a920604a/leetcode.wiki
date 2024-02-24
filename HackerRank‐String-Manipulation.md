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
