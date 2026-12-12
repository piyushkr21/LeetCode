# 371: Sum of Two Integers

[View on LeetCode](https://leetcode.com/problems/sum-of-two-integers/)

## Description

<p>Given two integers <code>a</code> and <code>b</code>, return <em>the sum of the two integers without using the operators</em> <code>+</code> <em>and</em> <code>-</code>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<pre><strong>Input:</strong> a = 1, b = 2
<strong>Output:</strong> 3
</pre><p><strong class="example">Example 2:</strong></p>
<pre><strong>Input:</strong> a = 2, b = 3
<strong>Output:</strong> 5
</pre>
<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>-1000 &lt;= a, b &lt;= 1000</code></li>
</ul>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    int getSum(int a, int b) {
        int carry =0 ;int ans =0;
        for(int i =0 ;i<32;i++){
            int ai =(a>>i)&1;
            int bi =(b>>i)&1;
            int ci;
            if(ai^bi){
               if(carry==0) {
                ans|=1<<i;
               }
               else carry=1;
            }
            else{ 
                if(ai){
                    if(carry)ans|=1<<i;
                     carry=1; 
                }else{
                    if(carry)ans|=1<<i;
                    carry=0;
                }
            }
        }
        return ans ; 
    }
};
```
