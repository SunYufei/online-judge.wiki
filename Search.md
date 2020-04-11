---
title: LeetCode 搜索
slug: leetcode-search
date: 2020-04-10
status: hidden
---

## [200. 岛屿数量](https://leetcode-cn.com/problems/number-of-islands/) - TOP 100

- DFS

```cpp
int numIslands(vector<vector<char>> &grid) {
    int res = 0;
    for (int i = 0; i < grid.size(); i++)
        for (int j = 0; j < grid[0].size(); j++)
            if (grid[i][j] == '1') {
                ++res;
                dfs(i, j, grid);
            }
    return res;
}

void dfs(int x, int y, vector<vector<char>> &grid) {
    int m = grid.size();
    int n = grid[0].size();
    if (x < 0 || x >= m || y < 0 || y >= n || grid[x][y] == '0')
        return;
    grid[x][y] = '0';
    dfs(x + 1, y, grid);
    dfs(x - 1, y, grid);
    dfs(x, y + 1, grid);
    dfs(x, y - 1, grid);
}
```

- UnionFind

```cpp
class UnionFind {
  private:
    int count;
    vector<int> parent;

  public:
    UnionFind(vector<vector<char>> &grid) {
        int m = grid.size(), n = grid[0].size();
        count = 0;
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                if (grid[i][j] == '1') {
                    parent.push_back(i * n + j);
                    ++count;
                } else
                    parent.push_back(-1);
    }

    int find(int p) {
        if (parent[p] != p)
            parent[p] = find(parent[p]);
        return parent[p];
    }

    void merge(int p, int q) {
        int rp = find(p);
        int rq = find(q);
        if (rp != rq) {
            parent[rp] = rq;
            --count;
        }
    }

    int get_count() { return count; }
};

int numIslands(vector<vector<char>> &grid) {
    int m = grid.size();
    if (m == 0)
        return 0;
    int n = grid[0].size();
    UnionFind uf(grid);
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == '1') {
                grid[i][j] = '0';
                if (i - 1 >= 0 && grid[i - 1][j] == '1')
                    uf.merge(i * n + j, (i - 1) * n + j);
                if (i + 1 < m && grid[i + 1][j] == '1')
                    uf.merge(i * n + j, (i + 1) * n + j);
                if (j - 1 >= 0 && grid[i][j - 1] == '1')
                    uf.merge(i * n + j, i * n + j - 1);
                if (j + 1 < n && grid[i][j + 1] == '1')
                    uf.merge(i * n + j, i * n + j + 1);
            }
    return uf.get_count();
}
```

### [130. 被围绕的区域](https://leetcode-cn.com/problems/surrounded-regions/)

- DFS

```cpp
void solve(vector<vector<char>> &board) {
    if (board.size() == 0)
        return;
    int m = board.size(), n = board[0].size();
    for (int i = 0; i < m; i++) {
        if (board[i][0] == 'O')
            dfs(board, i, 0);
        if (board[i][n - 1] == 'O')
            dfs(board, i, n - 1);
    }
    for (int j = 0; j < n; j++) {
        if (board[0][j] == 'O')
            dfs(board, 0, j);
        if (board[m - 1][j] == 'O')
            dfs(board, m - 1, j);
    }
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (board[i][j] == 'O')
                board[i][j] = 'X';
            else if (board[i][j] == '#')
                board[i][j] = 'O';
        }
}

void dfs(vector<vector<char>> &board, int i, int j) {
    if (i < 0 || j < 0 
        || i >= board.size() || j >= board[0].size() 
        || board[i][j] == 'X' || board[i][j] == '#')
        return;
    board[i][j] = '#';
    dfs(board, i - 1, j);
    dfs(board, i + 1, j);
    dfs(board, i, j - 1);
    dfs(board, i, j + 1);
}
```

### [695. 岛屿的最大面积](https://leetcode-cn.com/problems/max-area-of-island/)

- DFS

```cpp
int maxAreaOfIsland(vector<vector<int>> &grid) {
    int res = 0;
    for (int i = 0; i < grid.size(); i++)
        for (int j = 0; j < grid[0].size(); j++)
            if (grid[i][j] == 1)
                res = max(res, dfs(i, j, grid));
    return res;
}

int dfs(int i, int j, vector<vector<int>> &grid) {
    if (i < 0 || j < 0 || i >= grid.size() || j >= grid[0].size() || grid[i][j] == 0)
        return 0;
    grid[i][j] = 0;
    int res = 1;
    res += dfs(i + 1, j, grid);
    res += dfs(i - 1, j, grid);
    res += dfs(i, j - 1, grid);
    res += dfs(i, j + 1, grid);
    return res;
}
```

- BFS

```cpp
int maxAreaOfIsland(vector<vector<int>> &grid) {
    int res = 0;
    int dx[] = {0, 0, 1, -1}, dy[] = {1, -1, 0, 0};
    for (int i = 0; i < grid.size(); i++)
        for (int j = 0; j < grid[0].size(); j++) {
            int area = 0;
            queue<int> qi, qj;
            qi.push(i);
            qj.push(j);
            while (!qi.empty()) {
                int ci = qi.front();
                qi.pop();
                int cj = qj.front();
                qj.pop();
                if (ci < 0 || cj < 0 || ci == grid.size() || cj == grid[0].size() || grid[ci][cj] == 0)
                    continue;
                grid[ci][cj] = 0;
                ++area;
                for (int k = 0; k < 4; k++) {
                    qi.push(ci + dx[k]);
                    qj.push(cj + dy[k]);
                }
            }
            res = max(res, area);
        }
    return res;
}
```

## [515. 在每个树行中找最大值](https://leetcode-cn.com/problems/find-largest-value-in-each-tree-row/)

- DFS

```cpp
vector<int> res;

vector<int> largestValues(TreeNode *root) {
    dfs(root, 0);
    return res;
}

void dfs(TreeNode *root, int level) {
    if (root == nullptr)
        return;
    if (res.size() == level)
        res.push_back(INT_MIN);
    res[level] = max(res[level], root->val);
    dfs(root->left, level + 1);
    dfs(root->right, level + 1);
}
```

- BFS

```cpp
vector<int> largestValues(TreeNode *root) {
    if (root == nullptr)
        return {};
    vector<int> res;
    queue<TreeNode *> q;
    q.push(root);
    while (!q.empty()) {
        int level = INT_MIN;
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto t = q.front();
            q.pop();
            level = max(level, t->val);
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

## [529. 扫雷游戏](https://leetcode-cn.com/problems/minesweeper/)

```cpp
vector<vector<char>> updateBoard(vector<vector<char>> &board, vector<int> &click) {
    int m = board.size(), n = board[0].size();
    int x = click[0], y = click[1];
    if (board[x][y] == 'M' || board[x][y] == 'X') {
        board[x][y] = 'X';
        return board;
    }

    int num = 0;
    for (auto dir : dirs) {
        int nx = x + dir[0];
        int ny = y + dir[1];
        if (check(nx, ny, m, n) && board[nx][ny] == 'M')
            ++num;
    }
    if (num > 0) {
        board[x][y] = '0' + num;
        return board;
    }

    board[x][y] = 'B';

    for (auto dir : dirs) {
        int nx = x + dir[0];
        int ny = y + dir[1];
        if (check(nx, ny, m, n) && board[nx][ny] == 'E') {
            vector<int> pos = {nx, ny};
            updateBoard(board, pos);
        }
    }

    return board;
}

bool check(int x, int y, int m, int n) {
    return x >= 0 && x < m && y >= 0 && y < n;
}

int dirs[8][2] = {{0, -1}, {0, 1},  {1, 0},  {-1, 0},
                  {1, 1},  {1, -1}, {-1, 1}, {-1, -1}};
```

## [547. 朋友圈](https://leetcode-cn.com/problems/friend-circles/)

- UnionFind

```cpp
class UnionFind {
  private:
    vector<int> parent;
    int count;

    int find(int p) {
        if (parent[p] != p)
            parent[p] = find(parent[p]);
        return parent[p];
    }

  public:
    UnionFind(int n) {
        count = n;
        for (int i = 0; i < n; i++)
            parent.push_back(i);
    }

    void merge(int p, int q) {
        int rp = find(p);
        int rq = find(q);
        if (rp != rq) {
            parent[rp] = rq;
            --count;
        }
    }

    int get_count() { return count; }
};

class Solution {
  public:
    int findCircleNum(vector<vector<int>> &M) {
        int n = M.size();
        if (n == 0)
            return 0;
        UnionFind uf(n);
        for (int i = 0; i < n - 1; i++)
            for (int j = i + 1; j < n; j++)
                if (M[i][j] == 1)
                    uf.merge(i, j);
        return uf.get_count();
    }
};
```

