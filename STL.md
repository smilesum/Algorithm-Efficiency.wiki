## map 获取key和value
```c++
        //两种方法
        unordered_map<int,int> num;
        for(auto v:num) cout<<v.second;  //v是对象，肯定用.
        auto it=num.begin();cout<<it->second;  //it是迭代器，类似指针，用->
```