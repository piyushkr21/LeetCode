# 47: Permutations II

[View on LeetCode](https://leetcode.com/problems/permutations-ii/)

## Description

<p>Given a collection of numbers, <code>nums</code>,&nbsp;that might contain duplicates, return <em>all possible unique permutations <strong>in any order</strong>.</em></p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre>
<strong>Input:</strong> nums = [1,1,2]
<strong>Output:</strong>
[[1,1,2],
 [1,2,1],
 [2,1,1]]
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> nums = [1,2,3]
<strong>Output:</strong> [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 8</code></li>
	<li><code>-10 &lt;= nums[i] &lt;= 10</code></li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    vector<vector<int>> permuteUnique(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int n = nums.size();
        vector<vector<int>> result;
        vector<int> currentPermutation(n);
        vector<bool> visited(n, false);
        function<void(int)> backtrack = [&](int position) {
            if (position == n) {
                result.push_back(currentPermutation);
                return;
            }
            for (int i = 0; i < n; ++i) {
                if (visited[i]) continue;
                if (i > 0 && nums[i] == nums[i - 1] && !visited[i - 1])
                    continue;
                currentPermutation[position] = nums[i];
                visited[i] = true;
                backtrack(position + 1);
                visited[i] = false;
            }
        };
        backtrack(0);
        return result;
    }
};
```
