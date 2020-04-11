---
title: LeetCode 分治回溯
slug: leetcode-backtrack
date: 2020-04-10
status: hidden
---

## [17. 电话号码的字母组合](https://leetcode-cn.com/problems/letter-combinations-of-a-phone-number/) - TOP 100 U

### [22. 括号生成](https://leetcode-cn.com/problems/generate-parentheses/) - TOP 100

```cpp
vector<string> res;

vector<string> generateParenthesis(int n) {
    if (n != 0)
        backtracking("", n, n);
    return res;
}

void backtracking(string s, int l_rest, int r_rest) {
    if (l_rest == 0 && r_rest == 0) {
        res.push_back(s);
        return;
    }
    if (l_rest > r_rest || l_rest < 0 || r_rest < 0)
        return;
    backtracking(s + '(', l_rest - 1, r_rest);
    backtracking(s + ')', l_rest, r_rest - 1);
}
```

### [39. 组合总和](https://leetcode-cn.com/problems/combination-sum/) - TOP 100


## [31. 下一个排列](https://leetcode-cn.com/problems/next-permutation/) - TOP 100 U

### [46. 全排列](https://leetcode-cn.com/problems/permutations/) - TOP 100

```cpp
vector<vector<int>> permute(vector<int> &nums) {
    vector<vector<int>> res;
    vector<bool> vis(nums.size(), false);
    vector<int> level;
    backtrack(nums, vis, level, res);
    return res;
}

void backtrack(const vector<int> &nums, vector<bool> &vis, vector<int> &level, vector<vector<int>> &res) {
    if (level.size() == nums.size()) {
        res.push_back(level);
        return;
    }
    for (int i = 0; i < nums.size(); i++) {
        if (vis[i])
            continue;
        vis[i] = true;
        level.push_back(nums[i]);
        backtrack(nums, vis, level, res);
        vis[i] = false;
        level.pop_back();
    }
}
```