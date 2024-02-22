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

## Queues: A Tale of Two Stacks
```c++
class MyQueue {
    public:
        stack<int> stack_newest_on_top, stack_oldest_on_top;   
        void push(int x) {
            stack_newest_on_top.push(x);
        }

        void pop() {
            if (stack_oldest_on_top.empty()){
                while (!stack_newest_on_top.empty()){
                    stack_oldest_on_top.push(stack_newest_on_top.top());
                    stack_newest_on_top.pop();
                }
            }
            stack_oldest_on_top.pop();
        }

        int front() {
            if (stack_oldest_on_top.empty()){
                while (!stack_newest_on_top.empty()){
                    stack_oldest_on_top.push(stack_newest_on_top.top());
                    stack_newest_on_top.pop();
                }
            }
            return stack_oldest_on_top.top();
        }
};
```
## Largest Rectangle
```c++
long largestRectangle(vector<int> h) {
    long ret = 0;
    stack<int> sta;
    h.push_back(0);
    for(int i=0;i<h.size() ; ++i){
        while(!sta.empty() && h[sta.top()] >= h[i]){
            int t = sta.top(); sta.pop();
            if(!sta.empty())
                ret = max( ret, (long)(i-sta.top()-1)*h[t]);
            else ret = max(ret, (long)i*h[t]);
        }
        sta.push(i);
    }
    return ret;
}
```