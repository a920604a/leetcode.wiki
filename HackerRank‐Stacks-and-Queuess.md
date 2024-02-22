---
title: Stacks and Queuess
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Balanced Brackets

```c++
string isBalanced(string s) {
    stack<char> sta;
    for(char c:s){
        if(c=='(' || c=='[' || c=='{') sta.push(c);
        else{
            if(sta.empty()) return "NO";
            else if(sta.top() == '(' && c==')') sta.pop();
            else if(sta.top() == '[' && c==']') sta.pop();
            else if(sta.top() == '{' && c=='}') sta.pop();
            else return "NO";
        }
    }
    return sta.empty()?"YES":"NO";
}

```

## 