# 2: Add Two Numbers

[View on LeetCode](https://leetcode.com/problems/add-two-numbers/)

## Description

<p>You are given two <strong>non-empty</strong> linked lists representing two non-negative integers. The digits are stored in <strong>reverse order</strong>, and each of their nodes contains a single digit. Add the two numbers and return the sum&nbsp;as a linked list.</p>

<p>You may assume the two numbers do not contain any leading zero, except the number 0 itself.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2020/10/02/addtwonumber1.jpg" style="width: 483px; height: 342px;" />
<pre>
<strong>Input:</strong> l1 = [2,4,3], l2 = [5,6,4]
<strong>Output:</strong> [7,0,8]
<strong>Explanation:</strong> 342 + 465 = 807.
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> l1 = [0], l2 = [0]
<strong>Output:</strong> [0]
</pre>

<p><strong class="example">Example 3:</strong></p>

<pre>
<strong>Input:</strong> l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]
<strong>Output:</strong> [8,9,9,9,0,0,0,1]
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li>The number of nodes in each linked list is in the range <code>[1, 100]</code>.</li>
	<li><code>0 &lt;= Node.val &lt;= 9</code></li>
	<li>It is guaranteed that the list represents a number that does not have leading zeros.</li>
</ul>

## Accepted solution (c)

```c
	//int N;
	//printf("enter the positive integer :");
	//scanf("%d",&N);
    struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2) {
    struct ListNode sum = {0, NULL};
    int carry = 0;
    struct ListNode* current = &sum;
    while(l1 && l2){
        int digit = l1->val + l2->val + carry;
        carry = digit/10;
        digit %= 10;
        struct ListNode* temp = malloc(sizeof(struct ListNode));
        temp->val = digit;
        temp->next = NULL;
        current->next = temp;
        current = current->next;
        l1 = l1->next;
        l2 = l2->next;
    }
    while(l1){
        if(carry == 0){
            current->next = l1;
            return sum.next;
        }
        int digit = l1->val + carry;
        carry = digit/10;
        digit %= 10;
        struct ListNode* temp = malloc(sizeof(struct ListNode));
        temp->val = digit;
        temp->next = NULL;
        current->next = temp;
        current = current->next;
        l1 = l1->next;
    }
    while(l2){
        if(carry == 0){
            current->next = l2;
            return sum.next;
        }
        int digit = l2->val + carry;
        carry = digit/10;
        digit %= 10;
        struct ListNode* temp = malloc(sizeof(struct ListNode));
        temp->val = digit;
        temp->next = NULL;
        current->next = temp;
        current = current->next;
        l2 = l2->next;
    }
    if(carry){
        struct ListNode* temp = malloc(sizeof(struct ListNode));
        temp->val = 1;
        temp->next = NULL;
        current->next = temp;
        current = current->next;
    }
    return sum.next;
}
```
