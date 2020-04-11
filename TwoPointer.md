---
title: LeetCode 数组、双指针
slug: leetcode-array
date: 2020-04-10
status: hidden
---

## [11. 盛水最多的容器](https://leetcode-cn.com/problems/container-with-most-water/) - TOP 100

> 两边向中间收敛法
>
> 1. 令 $i$ 指向第一根线段，$j$ 指向最后一根线段
> 2. 将指向较长线段的指针向内测移动，矩形面积受限于较短线段而不会增加
> 3. 将指向较短线段的指针向内测移动，可能会指向更长的线段，矩形面积可能会增加

![img](../img/algo/q11.jpg)

```cpp
int maxArea(vector<int> &height) {
    int res = 0;
    int l = 0, r = height.size() - 1;
    while (l < r) {
        int h = height[l] < height[r] ? height[l++] : height[r--];
        res = max(res, h * (r - l + 1));
    }
    return res;
}
```

### [42. 接雨水](https://leetcode-cn.com/problems/trapping-rain-water/) - TOP 100

- 使用栈存储条形块下标
- 遍历数组
  - 栈非空且 height[current] > height[st.top()]
    - 栈中元素可以被弹出。此时弹出栈顶元素 top
    - 计算当前元素和栈顶元素的距离，进行填充操作 distance = current - st.top() - 1
    - 找出界定高度 bounded_height = min(height[current], height[st.top()]) - height[top]
    - 答案累加积水量 ans += distance \* bounded_height
  - 将当前索引下标入栈
  - current++

```cpp
int trap(vector<int> &height) {
    int ans = 0, current = 0;
    stack<int> st;
    while (current < height.size()) {
        while (!st.empty() && height[current] > height[st.top()]) {
            int top = st.top();
            st.pop();
            if (st.empty())
                break;
            int distance = current - st.top() - 1;
            int bounded_height =
                min(height[current], height[st.top()]) - height[top];
            ans += distance * bounded_height;
        }
        st.push(current++);
    }
    return ans;
}
```

## [26. 删除排序数组中的重复项](https://leetcode-cn.com/problems/remove-duplicates-from-sorted-array/)

```cpp
int removeDuplicates(vector<int> &nums) {
    if (nums.size() == 0)
        return 0;
    int p = 0;
    for (int num : nums)
        if (nums[p] != num)
            nums[++p] = num;
    return p + 1;
}
```

## [75. 颜色分类](https://leetcode-cn.com/problems/sort-colors/) - TOP 100

```cpp
void sortColors(vector<int> &nums) {
    int l = 0, r = nums.size() - 1;
    for (int i = 0; i <= r; i++) {
        if (nums[i] == 0)
            swap(nums[l++], nums[i]);
        if (nums[i] == 2)
            swap(nums[i--], nums[r--]);
    }
}
```

## [283. 移动零](https://leetcode-cn.com/problems/move-zeroes/) - TOP 100

![](../img/algo/move-zeros-01.gif)

```cpp
void moveZeroes(vector<int> &nums) {
    int p = 0;
    for (int num : nums)
        if (num != 0)
            nums[p++] = num;
    while (p < nums.size())
        nums[p++] = 0;
}
```

![](../img/algo/move-zeros-02.gif)

```cpp
void moveZeros(vector<int> &nums) {
    for (int a = 0, b = 0; a < nums.size(); a++)
        if (nums[a] != 0)
            swap(nums[a], nums[b++]);
}
```

