# 22: Generate Parentheses

[View on LeetCode](https://leetcode.com/problems/generate-parentheses/)

## Description

<p>Given <code>n</code> pairs of parentheses, write a function to <em>generate all combinations of well-formed parentheses</em>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<pre><strong>Input:</strong> n = 3
<strong>Output:</strong> ["((()))","(()())","(())()","()(())","()()()"]
</pre><p><strong class="example">Example 2:</strong></p>
<pre><strong>Input:</strong> n = 1
<strong>Output:</strong> ["()"]
</pre>
<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= n &lt;= 8</code></li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    vector<string> ans;
    void helper(string s,int open,int close) {
        if(open==0 && close==0) {
            ans.push_back(s);
            return;
        }
        if(open>0) {
            s+='(';
            helper(s,open-1,close);
            s.pop_back();
        }
        if(close>0) {
            if(open<close) {
                s+=')';
                helper(s,open,close-1);
                s.pop_back();
            }
        }
        return;
    }
    vector<string> generateParenthesis(int n) {
        helper("",n,n);
        return ans;
    }
};
```
