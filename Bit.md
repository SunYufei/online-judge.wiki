---
title: LeetCode 位运算
slug: leetcode-bit
date: 2020-04-10
status: hidden
---

## [136. 只出现一次的数字](https://leetcode-cn.com/problems/single-number/) - TOP 100

```cpp
int singleNumber(vector<int> &nums) {
    int res = 0;
    for (int num : nums)
        res ^= num;
    return res;
}
```

### [287. 寻找重复数](https://leetcode-cn.com/problems/find-the-duplicate-number/) - TOP 100

### [448. 找到所有数组中消失的数字](https://leetcode-cn.com/problems/find-all-numbers-disappeared-in-an-array/) - TOP 100 U

## [160. 相交链表](https://leetcode-cn.com/problems/intersection-of-two-linked-lists/) - TOP 100 U

## [190. 颠倒二进制位](https://leetcode-cn.com/problems/reverse-bits/)

- $n\&1,n>>1$ 取最低位
- $res+=(n\&1),res<<1$ 依次相加

```cpp
uint32_t reverseBits(uint32_t n) {
    uint32_t res = 0;
    for (int i = 0; i < 32; i++) {
        res = (res << 1) + (n & 1);
        n >>= 1;
    }
    return res;
}
```

## [231. 2 的幂](https://leetcode-cn.com/problems/power-of-two/)

- 2 的幂只有一位 1

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

## [338. 比特位计数](https://leetcode-cn.com/problems/counting-bits/) - TOP 100

- $bits[i]=bits[i\&(i-1)]+1,i\in[0,num]$

```cpp
vector<int> countBits(int num) {
    vector<int> bits(num + 1, 0);
    for (int i = 1; i <= num; i++)
        bits[i] = bits[i & (i - 1)] + 1;
    return bits;
}
```

### [191. 位 1 的个数](https://leetcode-cn.com/problems/number-of-1-bits/)

- $n=n\&(n-1)$ 依次去掉最低位 0

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) {
        n = n & (n - 1);
        ++count;
    }
    return count;
}
```

### [461. 汉明距离](https://leetcode-cn.com/problems/hamming-distance/) - TOP 100

```cpp
int hammingDistance(int x, int y) {
	int t = x ^ y, res = 0;
    while (t) {
        t &= t - 1;
        ++res;
    }
    return res;
}
```
