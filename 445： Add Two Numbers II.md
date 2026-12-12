# 445: Add Two Numbers II

[View on LeetCode](https://leetcode.com/problems/add-two-numbers-ii/)

## Description

<p>You are given two <strong>non-empty</strong> linked lists representing two non-negative integers. The most significant digit comes first and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.</p>

<p>You may assume the two numbers do not contain any leading zero, except the number 0 itself.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2021/04/09/sumii-linked-list.jpg" style="width: 523px; height: 342px;" />
<pre>
<strong>Input:</strong> l1 = [7,2,4,3], l2 = [5,6,4]
<strong>Output:</strong> [7,8,0,7]
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> l1 = [2,4,3], l2 = [5,6,4]
<strong>Output:</strong> [8,0,7]
</pre>

<p><strong class="example">Example 3:</strong></p>

<pre>
<strong>Input:</strong> l1 = [0], l2 = [0]
<strong>Output:</strong> [0]
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li>The number of nodes in each linked list is in the range <code>[1, 100]</code>.</li>
	<li><code>0 &lt;= Node.val &lt;= 9</code></li>
	<li>It is guaranteed that the list represents a number that does not have leading zeros.</li>
</ul>

<p>&nbsp;</p>
<p><strong>Follow up:</strong>&nbsp;Could you solve it without reversing the input lists?</p>

## Accepted solution (cpp)

```cpp
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        vector<int>v1;
        vector<int>v2;
        ListNode* temp = l1;
        while(temp){
            v1.push_back(temp->val);
            temp = temp->next;
        }
        temp = l2;
        while(temp){
            v2.push_back(temp->val);
            temp = temp->next;
        }
        vector<int>ans;
        int carry = 0;
        reverse(v1.begin(),v1.end());
        reverse(v2.begin(),v2.end());
        int i=0;
        int j=0;
        while(i<v1.size() and j<v2.size()){
            int x = v1[i] + v2[j] + carry;
            int p = x/10;
            if(x<9) ans.push_back(x);
            else ans.push_back(x-p*10);
            carry = p;
            i++;
            j++;
        }
        while(i<v1.size()){
            int x = v1[i] + carry;
            int p = x/10;
            if(x<9) ans.push_back(x);
            else ans.push_back(x-p*10);
            carry = p;
            i++;
        }
        while(j<v2.size()){
            int x = v2[j] + carry;
            int p = x/10;
            if(x<9) ans.push_back(x);
            else ans.push_back(x-p*10);
            carry = p;
            j++;
        }
        if(carry!=0)ans.push_back(carry);
        reverse(ans.begin(),ans.end());
        ListNode* root = new ListNode(ans[0]);
        temp = root;
        for(int k=1;k<ans.size();k++){
            temp->next = new ListNode(ans[k]);
            temp = temp->next;
        }
        return root;
    }
};
```
