---
title: Recursion and Backtracking
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Recursion: Fibonacci Numbers
```c++
int fibonacci(int n) {
    // Complete the function.
    if(n<2) return n;
    int a = 0, b = 1, c;
    for(int i=2;i<=n ;++i){
        c = a+b;
        a=b;
        b=c;
    }
    return c;
}
```

## Recursion: Davis' Staircase
```c++
int stepPerms(int n) {
    //  0   1   2   3   4   5   6   7
    //  1   1   2   4   7   13  24  44
    if(n<2) return 1;
    if(n==2) return 2;
    int a = 1, b=1,c=2,d;
    for(int i=3; i<=n;++i){
        d = a+b+c;
        a=b;
        b=c;
        c=d;
    }
    return d;
}
```

## 