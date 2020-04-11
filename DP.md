---
title: LeetCode 动态规划
slug: leetcode-dp
date: 2020-04-10
status: hidden
---

[TOC]

## [3. 无重复字符的最长子串](https://leetcode-cn.com/problems/longest-substring-without-repeating-characters/) - TOP 100 U

## [4. 寻找两个有序数组的中位数](https://leetcode-cn.com/problems/median-of-two-sorted-arrays/) - TOP 100 U

### [647. 回文子串](https://leetcode-cn.com/problems/palindromic-substrings/) - TOP 100 U

## [10. 正则表达式匹配](https://leetcode-cn.com/problems/regular-expression-matching/) - TOP 100 U

## [48. 旋转图像](https://leetcode-cn.com/problems/rotate-image/) - TOP 100 U

## [53. 最大子序和](https://leetcode-cn.com/problems/maximum-subarray/) - TOP 100

```cpp
int maxSubArray(vector<int> &nums) {
    int res = nums[0], sum = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        sum = max(sum + nums[i], nums[i]);
        res = max(res, sum);
    }
    return res;
}
```

```cpp
int maxSubArray(vector<int> &nums) {
    int res = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        if (nums[i - 1] > 0)
            nums[i] += nums[i - 1];
        res = max(res, nums[i]);
    }
    return res;
}
```

### [121. 买卖股票的最佳时机](https://leetcode-cn.com/problems/best-time-to-buy-and-sell-stock/) - TOP 100 U

### [152. 乘积最大子数组](https://leetcode-cn.com/problems/maximum-product-subarray/) - TOP 100 U

### [238. 除自身以外数组的乘积](https://leetcode-cn.com/problems/product-of-array-except-self/) - TOP 100

```cpp
vector<int> productExceptSelf(vector<int> &nums) {
    vector<int> res;
    int t = 1;
    for (int num : nums) {
        res.push_back(t);
        t *= num;
    }
    t = 1;
    for (int i = nums.size() - 1; i >= 0; --i) {
        res[i] *= t;
        t *= nums[i];
    }
    return res;
}
```

## [55. 跳跃游戏](https://leetcode-cn.com/problems/jump-game/) - TOP 100

```cpp
bool canJump(vector<int> &nums) {
    int max_pos = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (i > max_pos)
            return false;
        max_pos = max(max_pos, i + nums[i]);
    }
    return true;
}
```

## [56. 合并区间](https://leetcode-cn.com/problems/merge-intervals/) - TOP 100 U

## [62. 不同路径](https://leetcode-cn.com/problems/unique-paths/) - TOP 100

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n));
    for (int i = 0; i < m; i++)
        dp[i][0] = 1;
    for (int j = 0; j < n; j++)
        dp[0][j] = 1;
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
    return dp[m - 1][n - 1];
}
```

```cpp
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[j] += dp[j - 1];
    return dp[n - 1];
}
```

### [64. 最小路径和](https://leetcode-cn.com/problems/minimum-path-sum/) - TOP 100

```cpp
int minPathSum(vector<vector<int>> &grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> dp(m, vector<int>(n, 0));
    for (int i = m - 1; i >= 0; --i)
        for (int j = n - 1; j >= 0; --j) {
            dp[i][j] = grid[i][j];
            if (i == m - 1 && j < n - 1)
                dp[i][j] += dp[i][j + 1];
            else if (j == n - 1 && i < m - 1)
                dp[i][j] += dp[i + 1][j];
            else if (i < m - 1 && j < n - 1)
                dp[i][j] += min(dp[i + 1][j], dp[i][j + 1]);
        }
    return dp[0][0];
}
```

## [66. 加一](https://leetcode-cn.com/problems/plus-one/)

```cpp
vector<int> plusOne(vector<int> &digits) {
    int carry = 1;
    int len = digits.size();
    for (int i = len - 1; i >= 0; --i) {
        int t = carry + digits[i];
        digits[i] = t % 10;
        carry = t / 10;
    }
    if (carry != 0)
        digits.insert(digits.begin(), carry);
    return digits;
}
```

## [70. 爬楼梯](https://leetcode-cn.com/problems/climbing-stairs/) - TOP 100

$$
f(n)=\begin{cases}n,&n\leq2 \cr f(n-1)+f(n-2),&n>2\end{cases}
$$

```cpp
int climbStairs(int n) {
    if (n <= 2)
        return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        b = a + b;
        a = b - a;
    }
    return b;
}
```

## [72. 编辑距离](https://leetcode-cn.com/problems/edit-distance/) - TOP 100

- 双向 BFS

- 动态规划，$dp[i][j]\rightarrow word_1[0..i]$ 与 $word_2[0..j]$ 的编辑距离

$$
dp[i][j]=\begin{cases}i,&j=0 \cr j,&i=0 \cr dp[i-1][j-1],&w_1[i]=w_2[j] \cr 1+\min(dp[i-1][j-1],dp[i][j-1],dp[i-1][j]),&w_1[i]\neq w_2[j]\end{cases}
$$

```cpp
int minDistance(string word1, string word2) {
    int m = word1.length(), n = word2.length();
    if (m * n == 0)
        return m + n;
    vector<vector<int>> dp;
    for (int i = 0; i <= m; i++)
        dp.push_back(vector<int>(n + 1, 0));
    for (int i = 0; i <= m; i++)
        dp[i][0] = i;
    for (int j = 0; j <= n; j++)
        dp[0][j] = j;
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1])
                dp[i][j] = dp[i - 1][j - 1];
            else
                dp[i][j] = 1 + min(min(dp[i - 1][j - 1], dp[i - 1][j]), dp[i][j - 1]);
        }
    return dp[m][n];
}
```

## [76. 最小覆盖子串](https://leetcode-cn.com/problems/minimum-window-substring/) - TOP 100 U

### [155. 最小栈](https://leetcode-cn.com/problems/min-stack/) - TOP 100

```cpp
class MinStack {
  private:
    stack<int> s1, s2;

  public:
    MinStack() { s2.push(INT_MAX); }

    void push(int x) {
        s1.push(x);
        s2.push(x < s2.top() ? x : s2.top());
    }

    void pop() {
        s1.pop();
        s2.pop();
    }

    int top() { return s1.top(); }

    int getMin() { return s2.top(); }
};
```

### [239. 滑动窗口最大值](https://leetcode-cn.com/problems/sliding-window-maximum/) - TOP 100

> 滑动窗口的题目，使用双端队列做

- 队列不空且当前队头索引不在窗口内，$pop\_front()$
- 队列不空且队尾索引对应值小于当前值，$pop\_back()$ 
- 当前索引插入队尾
- 返回队首元素为此时窗口内的最大值索引

```cpp
deque<int> dq;

vector<int> maxSlidingWindow(vector<int> &nums, int k) {
    vector<int> res;
    for (int i = 0; i < k; i++)
        clean_queue(i - k, i, nums);
    res.push_back(nums[dq.front()]);
    for (int i = k; i < nums.size(); i++) {
        clean_queue(i - k, i, nums);
        res.push_back(nums[dq.front()]);
    }
    return res;
}

void clean_queue(int idx, int i, vector<int> &nums) {
    if (!dq.empty() && idx == dq.front())
        dq.pop_front();
    while (!dq.empty() && nums[dq.back()] < nums[i])
        dq.pop_back();
    dq.push_back(i);
}
```

## [78. 子集](https://leetcode-cn.com/problems/subsets/) - TOP 100 U

## [79. 单词搜索](https://leetcode-cn.com/problems/word-search/) - TOP 100 U

## [121. 买卖股票的最佳时机](https://leetcode-cn.com/problems/best-time-to-buy-and-sell-stock/) - TOP 100 U

### [309. 最佳买卖股票时机含冷冻期](https://leetcode-cn.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) - TOP 100 U

## [124. 二叉树中的最大路径和](https://leetcode-cn.com/problems/binary-tree-maximum-path-sum/) - TOP 100 U

### [437. 路径总和 III](https://leetcode-cn.com/problems/path-sum-iii/) - TOP 100 U

## [128. 最长连续序列](https://leetcode-cn.com/problems/longest-consecutive-sequence/) - TOP 100 U

## [139. 单词拆分](https://leetcode-cn.com/problems/word-break/) - TOP 100 U

## [146. LRU缓存机制](https://leetcode-cn.com/problems/lru-cache/) - TOP 100 U

- 有序字典法（Java LinkedHashMap）

```java
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private int capacity;
    public LRUCache(int capacity) {
        super(capacity, 0.75F, true);
        this.capacity = capacity;
    }
    public int get(int key) {
        return super.getOrDefault(key, -1);
    }
    public void put(int key, int value) {
        super.put(key, value);
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

- HashTable + Double-Linked List

```cpp

```

### [460. LFU 缓存](https://leetcode-cn.com/problems/lfu-cache/)

```cpp
class LFUCache {
  private:
    struct Node {
        int count, time, key, value;
        Node(int c, int t, int k, int v)
            : count(c), time(t), key(k), value(v) {}
        bool operator<(const Node &a) const {
            return count == a.count ? time < a.time : count < a.count;
        }
    };

    int capacity, time;
    unordered_map<int, Node> key_table;
    set<Node> s;

  public:
    LFUCache(int capacity) {
        this->capacity = capacity;
        time = 0;
        key_table.clear();
        s.clear();
    }

    int get(int key) {
        if (capacity == 0)
            return -1;
        auto it = key_table.find(key);
        if (it == key_table.end())
            return -1;
        Node cache = it->second;
        s.erase(cache);
        cache.count += 1;
        cache.time = ++time;
        s.insert(cache);
        it->second = cache;
        return cache.value;
    }

    void put(int key, int value) {
        if (capacity == 0)
            return;
        auto it = key_table.find(key);
        if (it == key_table.end()) {
            if (key_table.size() == capacity) {
                key_table.erase(s.begin()->key);
                s.erase(s.begin());
            }
            Node cache = Node(1, ++time, key, value);
            key_table.insert(make_pair(key, cache));
            s.insert(cache);
        } else {
            Node cache = it->second;
            s.erase(cache);
            cache.count += 1;
            cache.time = ++time;
            cache.value = value;
            s.insert(cache);
            it->second = cache;
        }
    }
};
```

## [169. 多数元素](https://leetcode-cn.com/problems/majority-element/) - TOP 100

- sort + 取中间值

```cpp
int majorityElement(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    return nums[nums.size() / 2];
}
```

- map 计数

```cpp
int majorityElement(vector<int>& nums) {
	unordered_map<int, int> count;
    int res = 0, c = 0;
    for (int num : nums) {
        ++count[num];
        if (count[num] > c) {
            res = num;
            c = count[num];
        }
    }
    return res;
}
```

## [189. 旋转数组](https://leetcode-cn.com/problems/rotate-array/)

- 环状替换

![](../img/algo/q189.png)

```cpp
void rotate(vector<int> &nums, int k) {
    int n = nums.size();
    k %= n;
    int count = 0;
    for (int start = 0; count < n; ++start) {
        int current = start;
        int prev = nums[start];
        do {
            int next = (current + k) % n;
            swap(nums[next], prev);
            current = next;
            ++count;
        } while (start != current);
    }
}
```

- 三次旋转，$[0,n),[0,k),[k,n)$

```cpp
void rotate(vector<int> &nums, int k) {
    int n = nums.size();
    k %= n;
    reverse(nums, 0, n - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, n - 1);
}

void reverse(vector<int> &nums, int left, int right) {
    while (left < right)
        swap(nums[left++], nums[right--]);
}
```

## [198. 打家劫舍](https://leetcode-cn.com/problems/house-robber/) - TOP 100

```cpp
int rob(vector<int> &nums) {
    int n = nums.size();
    if (n == 0)
        return 0;
    vector<vector<int>> dp(n, vector<int>(2, 0));
    dp[0][0] = 0, dp[0][1] = nums[0];
    for (int i = 1; i < n; i++) {
        dp[i][0] = max(dp[i - 1][0], dp[i - 1][1]);
        dp[i][1] = dp[i - 1][0] + nums[i];
    }
    return max(dp[n - 1][0], dp[n - 1][1]);
}
```

```cpp
int rob(vector<int> &nums) {
    int n = nums.size();
    if (n == 0)
        return 0;
    if (n == 1)
        return nums[0];
    vector<int> dp(n, 0);
    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);
    int res = dp[1];
    for (int i = 2; i < n; i++) {
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
        res = max(res, dp[i]);
    }
    return res;
}
```

### [337. 打家劫舍 III](https://leetcode-cn.com/problems/house-robber-iii/) - TOP 100 U

## [207. 课程表](https://leetcode-cn.com/problems/course-schedule/) - TOP 100 U

## [215. 数组中的第 K 个最大元素](https://leetcode-cn.com/problems/kth-largest-element-in-an-array/) - TOP 100 U

### [347. 前 K 个高频元素](https://leetcode-cn.com/problems/top-k-frequent-elements/) - TOP 100 U

## [221. 最大正方形](https://leetcode-cn.com/problems/maximal-square/) - TOP 100 U

## [279. 完全平方数](https://leetcode-cn.com/problems/perfect-squares/) - TOP 100

```cpp
int numSquares(int n) {
    vector<int> dp(n + 1);
    for (int i = 1; i <= n; i++) {
        dp[i] = i;
        for (int j = 1; j * j <= i; ++j)
            dp[i] = min(dp[i], dp[i - j * j] + 1);
    }
    return dp[n];
}
```

## [300. 最长上升子序列](https://leetcode-cn.com/problems/longest-increasing-subsequence/) - TOP 100 U

## [312. 戳气球](https://leetcode-cn.com/problems/burst-balloons/) - TOP 100 U

## [322. 零钱兑换](https://leetcode-cn.com/problems/coin-change/) - TOP 100 U

## [367. 有效的完全平方数](https://leetcode-cn.com/problems/valid-perfect-square/)

- $n^2=1+3+5+...+(2n-1)$

```cpp
bool isPerfectSquare(int num) {
    int t = 1;
    while (num > 0) {
        num -= t;
        t += 2;
    }
    return num == 0;
}
```

## [394. 字符串解码](https://leetcode-cn.com/problems/decode-string/) - TOP 100 U

## [399. 除法求值](https://leetcode-cn.com/problems/evaluate-division/) - TOP 100 U

## [406. 根据身高重建队列](https://leetcode-cn.com/problems/queue-reconstruction-by-height/) - TOP 100 U

## [416. 分割等和子集](https://leetcode-cn.com/problems/partition-equal-subset-sum/) - TOP 100 U

## [494. 目标和](https://leetcode-cn.com/problems/target-sum/) - TOP 100 U

## [560. 和为K的子数组](https://leetcode-cn.com/problems/subarray-sum-equals-k/) - TOP 100 U

## [581. 最短无序连续子数组](https://leetcode-cn.com/problems/shortest-unsorted-continuous-subarray/) - TOP 100 U

## [621. 任务调度器](https://leetcode-cn.com/problems/task-scheduler/) - TOP 100 U

## [739. 每日温度](https://leetcode-cn.com/problems/daily-temperatures/) - TOP 100 U
