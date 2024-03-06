---
title: Search
categories: 
    - interview-preparation-kit
    - HackerRank
comments: false
---


## Hash Tables: Ice Cream Parlor
```c++
void whatFlavors(vector<int> cost, int money) {
    int n = cost.size();
    unordered_map<int,int> mp; //value map to index
    for(int i=0;i<n;++i) {
        if(mp.count(money - cost[i])){
            cout<<mp[money-cost[i] ] <<" "<<i+1<<endl;
            break;
        }
        mp[cost[i]] = i+1;
    }
}
```
## Pairs
binary search
```c++
int pairs(int k, vector<int> arr) {
    sort(arr.begin(), arr.end());
    // binary search
    int n = arr.size(), count = 0;
    for(int i=0;i<n-1;++i){
        int target = k+arr[i];
        int l = i+1, r = n-1;
        while(l<=r){
            int mid = l+ (r-l)/2;
            if(arr[mid]==target){
                count++;
                break;
            }
            else if(arr[mid] < target) l = mid+1;
            else r = mid-1;
        }
    }
    return count;
}
```
hash table
```c++
int pairs(int k, vector<int> arr) {
    unordered_map<int,int> mp;
    int count =0;
    for(int a:arr) mp[a]++;
    for(int a:arr){
        if(mp.count(a+k)) count+=mp[a+k];
    }
    return count;
}
```
## Triple sum
```c++
int search(vector<int> & nums, int target){
    int l= 0, r = nums.size();
    while(l<r){
        int mid = l+(r-l)/2;
        if(nums[mid] == target){
            r = mid;
        }
        else if(nums[mid] < target) l = mid+1;
        else r = mid;
    }
    return nums[l]==target?l+1:l;
}
vector<int> deDeuplicate(vector<int> a){
    unordered_set<int> s(a.begin(),a.end());
    vector<int> t(s.begin(), s.end());
    sort(t.begin(), t.end());
    return t;
}
// Complete the triplets function below.
long triplets(vector<int> a, vector<int> b, vector<int> c) {
    // de-deuplicate
    vector<int> nums1 = deDeuplicate(a);
    vector<int> nums2 = deDeuplicate(b);
    vector<int> nums3 = deDeuplicate(c);
    long count =0 ;
    for(int i=0;i<nums2.size() ; ++i){
        // binary search  find the number of lower and equal than b[i]
        int j = (int)search(nums1, nums2[i]);
        int k = (int)search(nums3, nums2[i]);
        count += (double)j*k;
    }
    return count;
}
```
## Minimum Time Required
```c++
long calMinTime(vector<long> machines, long times){
    long ret = 0;
    for(long n:machines){
        ret+=(times/n);
    }
    return ret;
}
// Complete the minTime function below.
long minTime(vector<long> machines, long goal) {
    long l = 0, r= 0;
    for(long a:machines) r = max(r, a);
    r*=goal;
    while(l<r){
        long mid = l + (r-l)/2;
        long val = calMinTime(machines, mid);
        // cout<<l<<" "<<r<<"\t spend time: "<<mid<<"\tcost: "<<val<<" "<<goal<<endl;
        if(val == goal) r=mid;
        else if(val > goal) r = mid;
        else l = mid+1;
    }
    return l;
}

```
## Swap Nodes [Algo]
## Maximum Subarray Sum
- TLE
```c++
void traverse(vector<long> &a, vector<int> & path , int start, long &ret, long m){
    long sum = 0;
    for(long t:path){
        sum+=t;
        // cout<<t<<" ";
    }
    // cout<<endl;
    ret = max(ret, sum%m);
    
    if(start == a.size()) return;
   
    path.push_back(a[start]);
    traverse(a, path, start+1, ret, m);
    path.pop_back();
    
    
    
}
long maximumSum(vector<long> a, long m) {
    long ret = 0;
    int n = a.size();
    // sub array
    //  3   3   2   2   5
    vector<int> path;
    for(int i=0;i<a.size() ;++i)
        traverse(a, path, i, ret, m);
    return ret;
}
```
- prefix sum, binary search
```c++
long maximumSum(vector<long> a, long m) {
    vector<long> ret;
    long max_sum = 0;
    long cur = 0;  
    for (int i = 0; i < a.size(); ++i) {
        cur = (cur + a[i]) % m; 
        // cur     3   6   1   3   1 (7)        
        // sum     3   6   
        // ret     3   6
        // select lowest number which higher than cur in array
        auto pos = lower_bound(ret.begin(), ret.end(), cur);
        long d = pos == ret.end() ? 0 : *pos;
        
        // cout<<"insert: "<<cur<<" position: "<<d<<"\t"<<(cur + m - d)%m <<endl;
        max_sum = max(max_sum, (cur + m - d) % m);
        // insert position
        ret.insert(pos, cur);
    }

    return max_sum;
}
```
## Making Candies