---
title: Miscellaneous
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---

## Flipping bits
```c++
long flippingBits(long n) {
    long ret = 0;
    for(int i=31;i>-1;--i){
        ret<<=1;
        int t = (n>>i)&1;
        ret+= (t ^ 1);
    }
    return ret;
}
```
## Time Complexity: Primality
```c++
string primality(int n) {
    if(n==1) return "Not prime";
    if(n==2 || n==3 || n==5 ) return "Prime";
    if(n%2==0 || n%3 ==0 || n%5 ==0  )  return "Not prime";
    for(int i=3;i<=n/i;++i){
        if(n%i==0) return "Not prime";
    }
    return "Prime";
}
```
## Maximum Xor
```c++
class Node{
public:
  Node *zero, *one;
  void add(int num, int bits) {
      if(bits==-1) return ;
      if(( (num>>bits)&1) ==1){
          if (one == nullptr) one = new Node();
          one->add(num, bits-1);
      }
      else {
          if(zero == nullptr) zero = new Node();
          zero->add(num, bits-1);
      }
  }
  int get(int num, int bits){
      if(bits==-1) return 0;
      if((( (num>>bits)&1) ==0) && one || zero==nullptr){
          return (1<<bits) ^ one->get(num, bits-1);
      }
      else
        return (0<<bits) ^ zero->get(num, bits-1);
  }
};
// Complete the maxXor function below.
vector<int> maxXor(vector<int> arr, vector<int> queries) {
    // solve here
    vector<int> ret;
    Node *root= new Node();
    for(int a:arr) root->add(a, 30);
    for(int q:queries){
        ret.push_back( q^root->get(q, 30));
    }
    return ret;
}
```