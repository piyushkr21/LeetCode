# 43: Multiply Strings

[View on LeetCode](https://leetcode.com/problems/multiply-strings/)

## Description

<p>Given two non-negative integers <code>num1</code> and <code>num2</code> represented as strings, return the product of <code>num1</code> and <code>num2</code>, also represented as a string.</p>

<p><strong>Note:</strong>&nbsp;You must not use any built-in BigInteger library or convert the inputs to integer directly.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<pre><strong>Input:</strong> num1 = "2", num2 = "3"
<strong>Output:</strong> "6"
</pre><p><strong class="example">Example 2:</strong></p>
<pre><strong>Input:</strong> num1 = "123", num2 = "456"
<strong>Output:</strong> "56088"
</pre>
<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= num1.length, num2.length &lt;= 200</code></li>
	<li><code>num1</code> and <code>num2</code> consist of digits only.</li>
	<li>Both <code>num1</code> and <code>num2</code>&nbsp;do not contain any leading zero, except the number <code>0</code> itself.</li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    string multiply(string num1, string num2) {
        if(num1 == "0" || num2 == "0") return "0";

        int n1 = num1.size();
        int n2 = num2.size();

        vector<int> hash(n1 + n2, 0);
        int ind = 0; // starting ind
        int maxm = 0; // maxm ind;

        for(int j = n2 - 1; j >= 0; j--){
            int st = ind;
            int carry = 0;
            int a = num2[j] - '0';

            for(int i = n1 - 1; i >= 0; i--){
                int b = num1[i] - '0';

                int sum = hash[st] + a*b + carry;
                hash[st] = sum % 10;

                carry = sum / 10;

                maxm = max(maxm , st);
                st++;
            }
            while(carry){
                int sum = hash[st] + carry;
                hash[st] = sum % 10;

                carry  = sum / 10;
                maxm = max(maxm , st);
                
                st++;
            }

            ind++;
        }
        vector<char> ch = {'0', '1','2', '3', '4', '5','6','7','8','9'};

        string ans = "";
        for(int i = maxm; i >= 0; i--){
            ans.push_back(ch[hash[i]]);
        }

        return ans;

    }
};
```
