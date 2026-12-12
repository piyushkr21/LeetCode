# 423: Reconstruct Original Digits from English

[View on LeetCode](https://leetcode.com/problems/reconstruct-original-digits-from-english/)

## Description

<p>Given a string <code>s</code> containing an out-of-order English representation of digits <code>0-9</code>, return <em>the digits in <strong>ascending</strong> order</em>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<pre><strong>Input:</strong> s = "owoztneoer"
<strong>Output:</strong> "012"
</pre><p><strong class="example">Example 2:</strong></p>
<pre><strong>Input:</strong> s = "fviefuro"
<strong>Output:</strong> "45"
</pre>
<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= s.length &lt;= 10<sup>5</sup></code></li>
	<li><code>s[i]</code> is one of the characters <code>[&quot;e&quot;,&quot;g&quot;,&quot;f&quot;,&quot;i&quot;,&quot;h&quot;,&quot;o&quot;,&quot;n&quot;,&quot;s&quot;,&quot;r&quot;,&quot;u&quot;,&quot;t&quot;,&quot;w&quot;,&quot;v&quot;,&quot;x&quot;,&quot;z&quot;]</code>.</li>
	<li><code>s</code> is <strong>guaranteed</strong> to be valid.</li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    string originalDigits(string s) {
        int n = s.size();
        vector<string> words = {"zero","two","four","six","eight","one","three","five","seven","nine"};
        vector<char>num = {'0', '2', '4', '6', '8', '1', '3', '5', '7', '9'};
        vector<char>identity = {'z', 'w', 'u', 'x', 'g', 'o', 'r', 'f', 'v', 'i'};
        vector<int>count(26,0);
        
        for(int i = 0; i < n; i++)
            count[s[i] - 'a']++;
        
        string ans = "";
        for(int i = 0; i < 10; i++)
        {
            int cnt = count[identity[i] - 'a'];
            for(int j = 0; j < words[i].size(); j++)
                count[words[i][j] - 'a'] -= cnt;
            while(cnt--)
                ans.push_back(num[i]);
        }
        sort(ans.begin(), ans.end());
        return ans;
     }
};
```
