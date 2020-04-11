---
title: LeetCode 栈与队列
slug: leetcode-stack
date: 2020-04-10
status: hidden
---

## [20. 有效的括号](https://leetcode-cn.com/problems/valid-parentheses/) - TOP 100

```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(')
            st.push(')');
        else if (c == '[')
            st.push(']');
        else if (c == '{')
            st.push('}');
        else if (c == ')' || c == ']' || c == '}') {
            if (!st.empty() && c == st.top())
                st.pop();
            else
                return false;
        }
    }
    return st.empty();
}
```

### [32. 最长有效括号](https://leetcode-cn.com/problems/longest-valid-parentheses/) - TOP 100 U

### [301. 删除无效的括号](https://leetcode-cn.com/problems/remove-invalid-parentheses/) - TOP 100 U

## [84. 柱状图中最大的矩形](https://leetcode-cn.com/problems/largest-rectangle-in-histogram/) - TOP 100 U

### [85. 最大矩形](https://leetcode-cn.com/problems/maximal-rectangle/) - TOP 100 U

## [641. 设计循环双端队列](https://leetcode-cn.com/problems/design-circular-deque/)

注意下标移动公式，$front$ 指向队首元素，$rear$ 指向队尾元素的下一个元素

- InsertFront: $(front-1+capacity)\%capacity$
- DeleteFront: $(front+1)\%capacity$
- InsertLast: $(rear+1)\%capacity$ 
- DeleteLast / GetLast: $(rear-1+capacity)\%capacity$

```cpp
class MyCircularDeque {
  private:
    vector<int> q;
    int front;
    int rear;
    int size;
    int capacity;

  public:
    MyCircularDeque(int k) {
        q.resize(k);
        front = 0;
        rear = 0;
        size = 0;
        capacity = k;
    }

    bool insertFront(int value) {
        if (isFull())
            return false;
        else {
            front = (front + capacity - 1) % capacity;
            q[front] = value;
            ++size;
            return true;
        }
    }

    bool insertLast(int value) {
        if (isFull())
            return false;
        else {
            q[rear] = value;
            rear = (rear + 1) % capacity;
            ++size;
            return true;
        }
    }

    bool deleteFront() {
        if (isEmpty())
            return false;
        else {
            front = (front + 1) % capacity;
            --size;
            return true;
        }
    }

    bool deleteLast() {
        if (isEmpty())
            return false;
        else {
            rear = (rear - 1 + capacity) % capacity;
            --size;
            return true;
        }
    }

    int getFront() {
        if (isEmpty())
            return -1;
        else
            return q[front];
    }

    int getRear() {
        if (isEmpty())
            return -1;
        else
            return q[(rear - 1 + capacity) % capacity];
    }

    bool isEmpty() { return rear == front && size == 0; }

    bool isFull() { return rear == front && size == capacity; }
};
```
