---
title: LeetCode 链表
slug: leetcode-linklist
date: 2020-04-10
status: hidden
---

## [2. 两数相加](https://leetcode-cn.com/problems/add-two-numbers/) - TOP 100

```cpp
ListNode *addTwoNumbers(ListNode *l1, ListNode *l2) {
    ListNode head(-1);
    ListNode *p = &head, *t;
    int carry = 0;
    while (l1 && l2) {
        carry += l1->val + l2->val;
        t = new ListNode(carry % 10);
        carry /= 10;
        t->next = p->next;
        p->next = t;
        p = p->next;
        t = l1;
        l1 = l1->next;
        delete t;
        t = l2;
        l2 = l2->next;
        delete t;
    }
    p->next = l1 ? l1 : l2;
    t = p;
    p = p->next;
    while (p) {
        carry += p->val;
        p->val = carry % 10;
        carry /= 10;
        t = t->next;
        p = p->next;
    }
    if (carry != 0)
        t->next = new ListNode(carry);
    return head.next;
}
```

## [19. 删除链表的倒数第N个节点](https://leetcode-cn.com/problems/remove-nth-node-from-end-of-list/) - TOP 100 U

## [21. 合并两个有序链表](https://leetcode-cn.com/problems/merge-two-sorted-lists/) - TOP 100

```cpp
ListNode *mergeTwoLists(ListNode *l1, ListNode *l2) {
    ListNode *head = new ListNode(-1);
    ListNode *p = head;
    while (l1 && l2) {
        ListNode *t;
        if (l1->val < l2->val) {
            t = l1;
            l1 = l1->next;
        } else {
            t = l2;
            l2 = l2->next;
        }
        t->next = p->next;
        p->next = t;
        p = p->next;
    }
    p->next = l1 ? l1 : l2;
    while (l1) {
        l1 = l1->next;
        p = p->next;
    }
    while (l2) {
        l2 = l2->next;
        p = p->next;
    }
    p = head;
    head = head->next;
    delete p;
    return head;
}
```

### [23. 合并 K 个排序链表](https://leetcode-cn.com/problems/merge-k-sorted-lists/) - TOP 100

- priority_queue + merge

```cpp
struct cmp {
    bool operator()(ListNode *a, ListNode *b) { 
        return a->val > b->val;
    }
};

ListNode *mergeKLists(vector<ListNode *> &lists) {
    priority_queue<ListNode *, vector<ListNode *>, cmp> pq;
    for (auto head : lists)
        while (head) {
            pq.push(head);
            head = head->next;
        }
    ListNode *head = new ListNode(-1);
    ListNode *p = head;
    while (!pq.empty()) {
        ListNode *t = pq.top();
        pq.pop();
        t->next = p->next;
        p->next = t;
        p = t;
    }
    p = head;
    head = head->next;
    delete p;
    return head;
}
```

### [88. 合并两个有序数组](https://leetcode-cn.com/problems/merge-sorted-array/)

```cpp
void merge(vector<int> &nums1, int m, vector<int> &nums2, int n) {
    int p = m + n - 1;
    int i = m - 1, j = n - 1;
    while (i >= 0 && j >= 0)
        nums1[p--] = nums1[i] > nums2[j] ? nums1[i--] : nums2[j--];
    while (j >= 0)
        nums1[p--] = nums2[j--];
}
```

### [148. 排序链表](https://leetcode-cn.com/problems/sort-list/) - TOP 100

```cpp
ListNode *sortList(ListNode *head) {
    if (head == nullptr || head->next == nullptr)
        return head;
    // split
    ListNode *slow = head, *fast = head->next, *p;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    p = slow;
    slow = slow->next;
    p->next = nullptr;
    // sort
    ListNode *left = sortList(head);
    ListNode *right = sortList(slow);
    // merge
    ListNode *res = new ListNode(-1);
    p = res;
    while (left && right) {
        if (left->val <= right->val) {
            p->next = left;
            left = left->next;
        } else {
            p->next = right;
            right = right->next;
        }
        p = p->next;
    }
    p->next = left ? left : right;
    p = res;
    res = res->next;
    delete p;
    return res;
}
```

## [24. 两两交换链表中的节点](https://leetcode-cn.com/problems/swap-nodes-in-pairs/)

```cpp
ListNode *swapPairs(ListNode *head) {
    if (head == nullptr || head->next == nullptr)
        return head;
    ListNode *a = head, *b = head->next;
    ListNode *t = b->next;
    b->next = a;
    a->next = swapPairs(t);
    return b;
}
```

### [25. K​ 个一组翻转链表](https://leetcode-cn.com/problems/reverse-nodes-in-k-group/)

- 先实现定区间的链表反转
- 然后使用递归实现

![](../img/algo/q25.png)

```cpp
ListNode *reverseKGroup(ListNode *head, int k) {
    if (head == nullptr)
        return nullptr;
    ListNode *a = head, *b = head;
    for (int i = 0; i < k; i++) {
        if (b == nullptr)
            return head;
        b = b->next;
    }
    ListNode *new_head = reverse(a, b);
    a->next = reverseKGroup(b, k);
    return new_head;
}

ListNode *reverse(ListNode *a, ListNode *b) {
    ListNode *pre = nullptr, *cur = a, *t;
    while (cur != b) {
        t = cur->next;
        cur->next = pre;
        pre = cur;
        cur = t;
    }
    return pre;
}
```

## [141. 环形链表](https://leetcode-cn.com/problems/linked-list-cycle/) - TOP 100

- 快慢指针

```cpp
bool hasCycle(ListNode *head) {
    if (head == nullptr || head->next == nullptr)
        return false;
    ListNode *slow = head, *fast = head->next;
    while (fast != nullptr && fast->next != nullptr) {
        if (slow == fast)
            return true;
        slow = slow->next;
        fast = fast->next->next;
    }
    return false;
}
```

### [142. 环形链表 II](https://leetcode-cn.com/problems/linked-list-cycle-ii/) - TOP 100

- 哈希表存储已经访问过的指针

```cpp
ListNode *detectCycle(ListNode *head) {
    ListNode *p = head;
    unordered_set<ListNode *> s;
    while (p) {
        if (s.insert(p).second == false)
            return p;
        p = p->next;
    }
    return nullptr;
}
```

## [143. 重排链表](https://leetcode-cn.com/problems/reorder-list/)

- 快慢指针确定中点
- 反转插入链表

```cpp
void reorderList(ListNode *head) {
    if (head == nullptr || head->next == nullptr)
        return;
    ListNode *right, *p, *t;
    // split
    right = head, p = head;
    while (p && p->next) {
        right = right->next;
        p = p->next->next;
    }
    p = right;
    right = right->next;
    p->next = nullptr;
    // reverse
    p = nullptr;
    while (right) {
        t = right->next;
        right->next = p;
        p = right;
        right = t;
    }
    right = p;
    // insert
    p = head;
    while (p && right) {
        t = right;
        right = right->next;
        t->next = p->next;
        p->next = t;
        p = t->next;
    }
}
```

## [206. 反转链表](https://leetcode-cn.com/problems/reverse-linked-list/) - TOP 100

- 递归

```cpp
ListNode *reverseList(ListNode *head) {
    if (head == nullptr)
        return nullptr;
    if (head->next == nullptr)
        return head;
    ListNode *last = reverseList(head->next);
    head->next->next = head;
    head->next = nullptr;
    return last;
}
```

- 新链表头插

```cpp
ListNode *reverseList(ListNode *head) {
    ListNode *p = new ListNode(-1);
    ListNode *t;
    while (head != nullptr) {
        t = head;
        head = head->next;
        t->next = p->next;
        p->next = t;
    }
    t = p;
    p = p->next;
    delete t;
    return p;
}
```

- 遍历修改指针

![](../img/algo/reverse-linked-list.gif)

```cpp
ListNode *reverseList(ListNode *head) {
    ListNode *pre = nullptr;
    ListNode *cur = head;
    while (cur != nullptr) {
        ListNode *t = cur->next;
        cur->next = pre;
        pre = cur;
        cur = t;
    }
    return pre;
}
```

### [234. 回文链表](https://leetcode-cn.com/problems/palindrome-linked-list/) - TOP 100 U

## [876. 链表的中间结点](https://leetcode-cn.com/problems/middle-of-the-linked-list/)

- 快慢指针

```cpp
ListNode *middleNode(ListNode *head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;
}
```
