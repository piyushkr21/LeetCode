# 405: Convert a Number to Hexadecimal

[View on LeetCode](https://leetcode.com/problems/convert-a-number-to-hexadecimal/)

## Description

<p>Given a 32-bit integer <code>num</code>, return <em>a string representing its hexadecimal representation</em>. For negative integers, <a href="https://en.wikipedia.org/wiki/Two%27s_complement" target="_blank">two&rsquo;s complement</a> method is used.</p>

<p>All the letters in the answer string should be lowercase characters, and there should not be any leading zeros in the answer except for the zero itself.</p>

<p><strong>Note:&nbsp;</strong>You are not allowed to use any built-in library method to directly solve this problem.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<pre><strong>Input:</strong> num = 26
<strong>Output:</strong> "1a"
</pre><p><strong class="example">Example 2:</strong></p>
<pre><strong>Input:</strong> num = -1
<strong>Output:</strong> "ffffffff"
</pre>
<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>-2<sup>31</sup> &lt;= num &lt;= 2<sup>31</sup> - 1</code></li>
</ul>

## Accepted solution (c)

```c
char* toHex(int num) {
    if (num == 0) return "0"; 

    char * ans = (char *)malloc(9); 
    if (!ans) return NULL; 
    
    unsigned int num1 = num; 
    int index = 0; 

    while (num1) {
        int temp = num1 % 16; 
        num1 /= 16; 

        if (temp < 10) {
            ans[index++] = '0' + temp; 
        } else {
            ans[index++] = 'a' + (temp - 10); 
        }
    }

    ans[index] = '\0'; 

    for (int i = 0; i < strlen(ans) / 2; i++) {
        char temp = ans[i]; 
        ans[i] = ans[strlen(ans) - 1 - i]; 
        ans[strlen(ans) - 1 - i] = temp; 
    }

    return ans; 
}
```
