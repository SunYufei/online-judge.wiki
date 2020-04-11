---
title: LeetCode 二分查找
slug: leetcode-binsearch
date: 2020-04-10
status: hidden
---

## [33. 搜索旋转排序数组](https://leetcode-cn.com/problems/search-in-rotated-sorted-array/) - TOP 100

- 二分找出旋转点 + 二分查找
- 直接二分查找

```cpp
int search(vector<int> &nums, int target) {
    int l = 0, r = nums.size() - 1;
    while (l <= r) {
        int m = (l + r) >> 1;
        if (nums[m] == target)
            return m;
        else if (nums[l] <= nums[m]) {
            // left grow
            if (nums[l] <= target && target <= nums[m])
                r = m - 1;
            else
                l = m + 1;
        } else {
            // right grow
            if (nums[m] <= target && target <= nums[r])
                l = m + 1;
            else
                r = m - 1;
        }
    }
    return -1;
}
```

### [153. 寻找旋转排序数组中的最小值](https://leetcode-cn.com/problems/find-minimum-in-rotated-sorted-array/)

```cpp
int findMin(vector<int> &nums) {
    if (nums[0] > nums[nums.size() - 1]) {
        int l = 0, r = nums.size() - 1;
        while (l <= r) {
            int m = (l + r) >> 1;
            if (nums[m] > nums[m + 1])
                return nums[m + 1];
            else if (nums[m] < nums[l])
                r = m - 1;
            else
                l = m + 1;
        }
    }
    return nums[0];
}
```

### [154. 寻找旋转排序数组中的最小值 II](https://leetcode-cn.com/problems/find-minimum-in-rotated-sorted-array-ii/)

```cpp
int findMin(vector<int> &nums) {
    for (int i = 1; i < nums.size(); i++)
        if (nums[i] < nums[i - 1])
            return nums[i];
    return nums[0];
}
```

```cpp
int findMin(vector<int> &nums) {
    int l = 0, r = nums.size() - 1;
    while (l < r) {
        int p = (l + r) >> 1;
        if (nums[p] < nums[r])
            r = p;
        else if (nums[p] > nums[r])
            l = p + 1;
        else
            --r;
    }
    return nums[l];
}
```

## [34. 在排序数组中查找元素的第一个和最后一个位置](https://leetcode-cn.com/problems/find-first-and-last-position-of-element-in-sorted-array/) - TOP 100

```cpp
vector<int> searchRange(vector<int> &nums, int target) {
    int l = 0, r = nums.size() - 1;
    while (l <= r) {
        int m = (l + r) >> 1;
        if (nums[m] == target) {
            while (nums[l] < nums[m])
                ++l;
            while (nums[r] > nums[m])
                --r;
            return {l, r};
        } else if (nums[m] < target)
            l = m + 1;
        else
            r = m - 1;
    }
    return {-1, -1};
}
```

## [69. x 的平方根](https://leetcode-cn.com/problems/sqrtx/)

```cpp
int mySqrt(int x) {
    if (x < 2)
        return x;
    int l = 2, r = x >> 1;
    while (l <= r) {
        long m = (l + r) >> 1;
        long t = m * m;
        if (t > x)
            r = m - 1;
        else if (t < x)
            l = m + 1;
        else
            return m;
    }
    return r;
}
```

## [74. 搜索二维矩阵](https://leetcode-cn.com/problems/search-a-2d-matrix/)

```cpp
bool searchMatrix(vector<vector<int>> &matrix, int target) {
    int m = matrix.size();
    if (m == 0)
        return false;
    int n = matrix[0].size();
    int i = 0, j = n - 1;
    while (i < m && j >= 0) {
        if (matrix[i][j] == target)
            return true;
        else if (matrix[i][j] < target)
            ++i;
        else
            --j;
    }
    return false;
}
```

### [240. 搜索二维矩阵 II](https://leetcode-cn.com/problems/search-a-2d-matrix-ii/) - TOP 100 U

