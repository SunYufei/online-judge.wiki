---
title: LeetCode 树
slug: leetcode-tree
date: 2020-04-10
status: hidden
---


## [94. 二叉树的中序遍历](https://leetcode-cn.com/problems/binary-tree-inorder-traversal/) - TOP 100

```cpp
vector<int> res;

vector<int> inorderTraversal(TreeNode *root) {
    inOrder(root);
    return res;
}

void inOrder(TreeNode *root) {
    if (root == nullptr)
        return;
    inOrder(root->left);
    res.push_back(root->val);
    inOrder(root->right);
}
```

### [102. 二叉树的层序遍历](https://leetcode-cn.com/problems/binary-tree-level-order-traversal/) - TOP 100

- 递归

```cpp
vector<vector<int>> res;

vector<vector<int>> levelOrder(TreeNode *root) {
    dfs(root, 0);
    return res;
}

void dfs(TreeNode *root, int level) {
    if (root == nullptr)
        return;
    if (level == res.size())
        res.push_back({});
    res[level].push_back(root->val);
    dfs(root->left, level + 1);
    dfs(root->right, level + 1);
}
```

- BFS

```cpp
vector<vector<int>> levelOrder(TreeNode *root) {
    if (root == nullptr)
        return {};
    vector<vector<int>> res;
    queue<TreeNode *> q;
    q.push(root);
    while (!q.empty()) {
        vector<int> level;
        int size = q.size();
        for (int i = 0; i < size; i++) {
            TreeNode *t = q.front();
            q.pop();
            level.push_back(t->val);
            if (t->left)
                q.push(t->left);
            if (t->right)
                q.push(t->right);
        }
        res.push_back(level);
    }
    return res;
}
```

### [104. 二叉树的最大深度](https://leetcode-cn.com/problems/maximum-depth-of-binary-tree/) - TOP 100

```cpp
int maxDepth(TreeNode *root) {
    if (root == nullptr)
        return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}
```

### [144. 二叉树的前序遍历](https://leetcode-cn.com/problems/binary-tree-preorder-traversal/)

```cpp
vector<int> res;

vector<int> preorderTraversal(TreeNode *root) {
    pre(root);
    return res;
}

void pre(TreeNode *root) {
    if (root == nullptr)
        return;
    res.push_back(root->val);
    pre(root->left);
    pre(root->right);
}
```

### [145. 二叉树的后序遍历](https://leetcode-cn.com/problems/binary-tree-postorder-traversal/)

```cpp
vector<int> postorderTraversal(TreeNode *root) {
    post(root);
    return res;
}

vector<int> res;

void post(TreeNode *root) {
    if (root == nullptr)
        return;
    post(root->left);
    post(root->right);
    res.push_back(root->val);
}
```

### [429. N 叉树的层序遍历](https://leetcode-cn.com/problems/n-ary-tree-level-order-traversal/)

- BFS

```cpp
vector<vector<int>> levelOrder(Node *root) {
    if (root == nullptr)
        return {};
    vector<vector<int>> res;
    queue<Node *> q;
    q.push(root);
    while (!q.empty()) {
        vector<int> level;
        int size = q.size();
        for (int i = 0; i < size; i++) {
            Node *t = q.front();
            q.pop();
            level.push_back(t->val);
            for (auto child : t->children)
                if (child)
                    q.push(child);
        }
        res.push_back(level);
    }
    return res;
}
```

### [589. N 叉树的前序遍历](https://leetcode-cn.com/problems/n-ary-tree-preorder-traversal/)

- 递归

```cpp
vector<int> res;

vector<int> preorder(Node *root) {
    pre(root);
    return res;
}

void pre(Node *root) {
    if (root == nullptr)
        return;
    res.push_back(root->val);
    for (auto child : root->children)
        pre(child);
}
```

- Stack

```cpp
vector<int> preorder(Node *root) {
    if (root == nullptr)
        return {};
    vector<int> res;
    stack<Node *> st;
    st.push(root);
    while (!st.empty()) {
        Node *t = st.top();
        st.pop();
        res.push_back(t->val);
        for (int i = t->children.size() - 1; i >= 0; --i)
            if (t->children[i])
                st.push(t->children[i]);
    }
    return res;
}
```

### [590. N 叉树的后序遍历](https://leetcode-cn.com/problems/n-ary-tree-postorder-traversal/)

```cpp
vector<int> res;

vector<int> postorder(Node *root) {
    post(root);
    return res;
}

void post(Node *root) {
    if (root == nullptr)
        return;
    for (auto child : root->children)
        post(child);
    res.push_back(root->val);
}
```

### [617. 合并二叉树](https://leetcode-cn.com/problems/merge-two-binary-trees/) - TOP 100 U

## [96. 不同的二叉搜索树](https://leetcode-cn.com/problems/unique-binary-search-trees/) - TOP 100 U

### [98. 验证二叉搜索树](https://leetcode-cn.com/problems/validate-binary-search-tree/) - TOP 100 U

## [101. 对称二叉树](https://leetcode-cn.com/problems/symmetric-tree/) - TOP 100

```cpp
bool isSymmetric(TreeNode *root) {
    return check(root, root);
}

bool check(TreeNode *t1, TreeNode *t2) {
    if (t1 == nullptr && t2 == nullptr)
        return true;
    if (t1 == nullptr || t2 == nullptr)
        return false;
    return t1->val == t2->val && check(t1->left, t2->right) && check(t1->right, t2->left);
}
```

## [105. 从前序与中序遍历序列构造二叉树](https://leetcode-cn.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) - TOP 100 U

## [114. 二叉树展开为链表](https://leetcode-cn.com/problems/flatten-binary-tree-to-linked-list/) - TOP 100 U

## [208. 实现 Trie (前缀树)](https://leetcode-cn.com/problems/implement-trie-prefix-tree/) - TOP 100 U

## [226. 翻转二叉树](https://leetcode-cn.com/problems/invert-binary-tree/) - TOP 100

```cpp
TreeNode *invertTree(TreeNode *root) {
    if (root == nullptr)
        return nullptr;
    TreeNode *left = invertTree(root->left);
    TreeNode *right = invertTree(root->right);
    root->left = right;
    root->right = left;
    return root;
}
```

## [236. 二叉树的最近公共祖先](https://leetcode-cn.com/problems/lowest-common-ancestor-of-a-binary-tree/) - TOP 100 U

## [297. 二叉树的序列化与反序列化](https://leetcode-cn.com/problems/serialize-and-deserialize-binary-tree/) - TOP 100 U

## [538. 把二叉搜索树转换为累加树](https://leetcode-cn.com/problems/convert-bst-to-greater-tree/) - TOP 100 U

## [543. 二叉树的直径](https://leetcode-cn.com/problems/diameter-of-binary-tree/) - TOP 100 U
