---
title: Sorting
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---


## Sorting: Bubble Sort
```c++
void countSwaps(vector<int> a) {
    int count = 0;
    int n = a.size();
    for(int i=0;i<n-1;++i){
        for(int j=i;j<n;++j){
            if(a[j]< a[i]){
                swap(a[j], a[i]);
                count++;
            }
        }
    }
    cout<<"Array is sorted in "<< count<< " swaps."<<endl;
    cout<<"First Element: "<<a[0]<<endl;
    cout<<"Last Element: "<<a.back()<<endl;
}

```
## Mark and Toys
```c++
int maximumToys(vector<int> prices, int k) {
    sort(prices.begin(), prices.end());
    int n = prices.size();
    //  1   2   3   4   , 7
    int count= 0;
    for(int i=0;i<n;++i){
        if(k>= prices[i]){
            k-=prices[i];    
        }
        else{
            count = i;
            break;
        }
    }
    return count;
}
```
## Sorting: Comparator
```c++
class Checker{
public:
  	// complete this method
    static int comparator(Player a, Player b)  {
        if(a.score == b.score) return a.name < b.name?1:-1;
        return a.score > b.score ? 1:-1;
    }
};

```
## Fraudulent Activity Notifications
## Merge Sort: Counting Inversions
