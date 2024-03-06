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
```c++
double median(vector<int> & window, int size){
    int n;
    if(size%2){
        n = size/2;
        for(int i=0;i<=201 ; ++i){
            if( n- window[i]<0) return i;
            else n-=window[i];
        }
    }
    else{
        n = size/2;
        int a =0, b=0;
         for(int i=0;i<=201 ; ++i){
            if(n -window[i]>0) n-=window[i];
            else if(n-window[i]<0 ) return i;
            else{
                a = i;
                i++;
                while(i<=201 && window[i]==0) i++;
                b=i;
                return (double)(a+b)/2.0;
            }
        }
    }
    return  -1;
}
int activityNotifications(vector<int> expenditure, int d) {
    vector<int> window(201,0);
    int ret = 0;
    for(int i=0;i<d;++i) window[expenditure[i]]++;
    for(int i=d;i<expenditure.size() ; ++i){
        double med = median(window, d);
        
        if(med*2 <= expenditure[i]) ret+=1;
        cout<<med<<" "<<expenditure[i]<<endl;
        window[expenditure[i-d]]--;
        
        window[expenditure[i]]++;
    }
    return ret;
}
```
## Merge Sort: Counting Inversions
```c++
void Merge(vector<int> & nums, int l, int mid, int r, long & count){
    if(l>=r) return;
    int i=l, j =mid+1;
    vector<int> ret;
    while(i<=mid && j<=r ){
        if (nums[i] <= nums[j]){
            ret.push_back(nums[i++]);
        }
        else{
            count+=(mid-i+1);
            ret.push_back(nums[j++]);
        }
    }
    while(i<=mid) ret.push_back(nums[i++]);
    while(j<=r) ret.push_back(nums[j++]);
    for(int i=l;i<=r;++i) nums[i] = ret[i-l];
    
}
void MergeSort(vector<int> & nums,int l,int r ,long & count){
    if(l>=r) return;
    int mid = l + (r-l)/2;
    MergeSort(nums, l, mid, count);
    MergeSort(nums, mid+1, r, count);
    Merge(nums, l, mid, r, count);
    
}
```
