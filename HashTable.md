---
title: LeetCode HashTable
slug: leetcode-hashtable
date: 2020-04-10
status: hidden
---

## [1. 两数之和](https://leetcode-cn.com/problems/two-sum/) - TOP 100

```cpp
vector<int> twoSum(vector<int> &nums, int target) {
    unordered_map<int, int> idx;
    for (int i = 0; i < nums.size(); i++) {
        if (idx.count(target - nums[i]) != 0)
            return {idx[target - nums[i]], i};
        idx[nums[i]] = i;
    }
    return {};
}
```

### [15. 三数之和](https://leetcode-cn.com/problems/3sum/) - TOP 100

- sort + 双指针

```cpp
vector<vector<int>> threeSum(vector<int> &nums) {
    int len = nums.size();
    vector<vector<int>> res;
    sort(nums.begin(), nums.end());
    for (int i = 0; i < len - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1])
            continue;
        int l = i + 1, r = len - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (sum == 0) {
                res.push_back({nums[i], nums[l], nums[r]});
                while (l + 1 < r && nums[l] == nums[l + 1])
                    ++l;
                while (l < r - 1 && nums[r] == nums[r - 1])
                    --r;
                ++l, --r;
            } else if (sum < 0)
                ++l;
            else
                --r;
        }
    }
    return res;
}
```

### [167. 两数之和 II - 输入有序数组](https://leetcode-cn.com/problems/two-sum-ii-input-array-is-sorted/)

```cpp
vector<int> twoSum(vector<int> &numbers, int target) {
    if (numbers.size() == 0)
        return {};
    int l = 0, r = numbers.size() - 1;
    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target)
            return {l + 1, r + 1};
        else if (sum < target)
            ++l;
        else
            --r;
    }
    return {l + 1, r + 1};
}
```

### [653. 两数之和 IV - 输入 BST](https://leetcode-cn.com/problems/two-sum-iv-input-is-a-bst/)

- InOrder + BinSearch

```cpp
bool findTarget(TreeNode *root, int k) {
    vector<int> v;
    inorder(root, v);
    int l = 0, r = v.size() - 1;
    while (l < r) {
        int sum = v[l] + v[r];
        if (sum == k)
            return true;
        else if (sum < k)
            ++l;
        else
            --r;
    }
    return false;
}

void inorder(TreeNode *root, vector<int> &v) {
    if (root == nullptr)
        return;
    inorder(root->left, v);
    v.push_back(root->val);
    inorder(root->right, v);
}
```

- BFS

```cpp
bool findTarget(TreeNode *root, int k) {
    if (root == nullptr)
        return false;
    unordered_set<int> s;
    queue<TreeNode *> q;
    q.push(root);
    while (!q.empty()) {
        TreeNode *t = q.front();
        q.pop();
        if (s.insert(k - t->val).second == false)
            return true;
        s.insert(t->val);
        if (t->left)
            q.push(t->left);
        if (t->right)
            q.push(t->right);
    }
    return false;
}
```

## [49. 字母异位词分组](https://leetcode-cn.com/problems/group-anagrams/) - TOP 100

- 将字符数量数组转化为 string 当作映射的 key，如 #0#1#0#0...#1

```cpp
vector<vector<string>> groupAnagrams(vector<string> &strs) {
    unordered_map<string, vector<string>> mp;
    for (string str : strs) {
        int count[26] = {0};
        for (char c : str)
            ++count[c - 'a'];
        string key;
        for (int i = 0; i < 26; i++)
            key += ('#' + to_string(count[i]));
        mp[key].push_back(str);
    }
    vector<vector<string>> res;
    for (auto it = mp.begin(); it != mp.end(); it++)
        res.push_back((*it).second);
    return res;
}
```

### [242. 有效的字母异位词](https://leetcode-cn.com/problems/valid-anagram/)

- 哈希表计数

```cpp
bool isAnagram(string s, string t) {
    if (s.length() != t.length())
        return false;
    int c1[26] = {0}, c2[26] = {0};
    for (char c : s)
        ++c1[c - 'a'];
    for (char c : t)
        if (++c2[c - 'a'] > c1[c - 'a'])
            return false;
    return true;
}
```

### [438. 找到字符串中所有字母异位词](https://leetcode-cn.com/problems/find-all-anagrams-in-a-string/) - TOP 100 U

## [1160. 拼写单词](https://leetcode-cn.com/problems/find-words-that-can-be-formed-by-characters/)

- $char\rightarrow hash,check\ word\in words$

```cpp
int countCharacters(vector<string> &words, string chars) {
    int ch[26] = {0};
    for (char c : chars)
        ++ch[c - 'a'];
    int res = 0;
    for (string s : words) {
        bool match = true;
        int count[26] = {0};
        for (char c : s)
            if (++count[c - 'a'] > ch[c - 'a']) {
                match = false;
                break;
            }
        if (match)
            res += s.length();
    }
    return res;
}
```
