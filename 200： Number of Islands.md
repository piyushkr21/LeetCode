# 200: Number of Islands

[View on LeetCode](https://leetcode.com/problems/number-of-islands/)

## Description

<p>Given an <code>m x n</code> 2D binary grid <code>grid</code> which represents a map of <code>&#39;1&#39;</code>s (land) and <code>&#39;0&#39;</code>s (water), return <em>the number of islands</em>.</p>

<p>An <strong>island</strong> is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre>
<strong>Input:</strong> grid = [
  [&quot;1&quot;,&quot;1&quot;,&quot;1&quot;,&quot;1&quot;,&quot;0&quot;],
  [&quot;1&quot;,&quot;1&quot;,&quot;0&quot;,&quot;1&quot;,&quot;0&quot;],
  [&quot;1&quot;,&quot;1&quot;,&quot;0&quot;,&quot;0&quot;,&quot;0&quot;],
  [&quot;0&quot;,&quot;0&quot;,&quot;0&quot;,&quot;0&quot;,&quot;0&quot;]
]
<strong>Output:</strong> 1
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> grid = [
  [&quot;1&quot;,&quot;1&quot;,&quot;0&quot;,&quot;0&quot;,&quot;0&quot;],
  [&quot;1&quot;,&quot;1&quot;,&quot;0&quot;,&quot;0&quot;,&quot;0&quot;],
  [&quot;0&quot;,&quot;0&quot;,&quot;1&quot;,&quot;0&quot;,&quot;0&quot;],
  [&quot;0&quot;,&quot;0&quot;,&quot;0&quot;,&quot;1&quot;,&quot;1&quot;]
]
<strong>Output:</strong> 3
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>m == grid.length</code></li>
	<li><code>n == grid[i].length</code></li>
	<li><code>1 &lt;= m, n &lt;= 300</code></li>
	<li><code>grid[i][j]</code> is <code>&#39;0&#39;</code> or <code>&#39;1&#39;</code>.</li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
    void dfs(std::vector<std::vector<char>> &grid, int y, int x, std::vector<std::vector<bool>> &seen) {
        if (y < 0 || y >= grid.size() || x < 0 || x >= grid[0].size() || seen[y][x] || grid[y][x] == '0') return;
        seen[y][x] = true;
        dfs(grid, y + 1, x, seen); dfs(grid, y - 1, x, seen); dfs(grid, y, x + 1, seen); dfs(grid, y, x - 1, seen);        
    }
public:
    int numIslands(vector<vector<char>>& grid) {
        std::size_t number_of_islands{};
        std::vector<std::vector<bool>> seen(grid.size(), std::vector<bool>(grid[0].size(), bool{}));
        for (std::size_t y{}; y < grid.size(); ++y) {
            for (std::size_t x{}; x < grid[0].size(); ++x) {
                if (!seen[y][x] && grid[y][x] != '0') {
                    dfs(grid, y, x, seen);
                    ++number_of_islands;
                }
            }
        }
        return number_of_islands;
    }
};
```
