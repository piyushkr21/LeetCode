# 3348: Smallest Divisible Digit Product II

[View on LeetCode](https://leetcode.com/problems/smallest-divisible-digit-product-ii/)

## Description

<p>You are given a string <code>num</code> which represents a <strong>positive</strong> integer, and an integer <code>t</code>.</p>

<p>A number is called <strong>zero-free</strong> if <em>none</em> of its digits are 0.</p>

<p>Return a string representing the <strong>smallest</strong> <strong>zero-free</strong> number greater than or equal to <code>num</code> such that the <strong>product of its digits</strong> is divisible by <code>t</code>. If no such number exists, return <code>&quot;-1&quot;</code>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">num = &quot;1234&quot;, t = 256</span></p>

<p><strong>Output:</strong> <span class="example-io">&quot;1488&quot;</span></p>

<p><strong>Explanation:</strong></p>

<p>The smallest zero-free number that is greater than 1234 and has the product of its digits divisible by 256 is 1488, with the product of its digits equal to 256.</p>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">num = &quot;12355&quot;, t = 50</span></p>

<p><strong>Output:</strong> <span class="example-io">&quot;12355&quot;</span></p>

<p><strong>Explanation:</strong></p>

<p>12355 is already zero-free and has the product of its digits divisible by 50, with the product of its digits equal to 150.</p>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">num = &quot;11111&quot;, t = 26</span></p>

<p><strong>Output:</strong> <span class="example-io">&quot;-1&quot;</span></p>

<p><strong>Explanation:</strong></p>

<p>No number greater than 11111 has the product of its digits divisible by 26.</p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>2 &lt;= num.length &lt;= 2 * 10<sup>5</sup></code></li>
	<li><code>num</code> consists only of digits in the range <code>[&#39;0&#39;, &#39;9&#39;]</code>.</li>
	<li><code>num</code> does not contain leading zeros.</li>
	<li><code>1 &lt;= t &lt;= 10<sup>14</sup></code></li>
</ul>

## Accepted solution (python3)

```python
import collections

FACTOR_COUNTS = {
    0: collections.Counter(),
    1: collections.Counter(),
    2: collections.Counter([2]),
    3: collections.Counter([3]),
    4: collections.Counter([2, 2]),
    5: collections.Counter([5]),
    6: collections.Counter([2, 3]),
    7: collections.Counter([7]),
    8: collections.Counter([2, 2, 2]),
    9: collections.Counter([3, 3])
}


class Solution:
    def smallestNumber(self, num: str, t: int) -> str:

        # Factorize t
        primeCount = collections.Counter()

        for prime in [2, 3, 5, 7]:
            while t % prime == 0:
                t //= prime
                primeCount[prime] += 1

        # If t contains any other prime factor
        if t != 1:
            return "-1"

        # Convert required prime factors into digits
        factorCount = self.getFactorCount(primeCount)

        # If we need more digits than num has,
        # answer must have one more digit
        if sum(factorCount.values()) > len(num):
            return ''.join(
                digit * count
                for digit, count in factorCount.items()
            )

        # Count factors present in num
        primeCountPrefix = sum(
            (FACTOR_COUNTS[int(c)] for c in num),
            start=collections.Counter()
        )

        # Find first zero
        firstZeroIndex = next(
            (i for i, c in enumerate(num) if c == '0'),
            len(num)
        )

        # If num itself is valid
        if firstZeroIndex == len(num):

            if all(
                primeCountPrefix[p] >= primeCount[p]
                for p in [2, 3, 5, 7]
            ):
                return num

        # Try changing digits from right to left
        for i in range(len(num) - 1, -1, -1):

            digit = int(num[i])

            # Remove current digit's factors
            primeCountPrefix -= FACTOR_COUNTS[digit]

            spaceAfter = len(num) - 1 - i

            # We cannot keep a zero in the prefix
            if i <= firstZeroIndex:

                # Try a larger digit
                for biggerDigit in range(digit + 1, 10):

                    # Factors still required
                    remaining = (
                        primeCount
                        - primeCountPrefix
                        - FACTOR_COUNTS[biggerDigit]
                    )

                    factors = self.getFactorCount(remaining)

                    requiredDigits = sum(factors.values())

                    # We have enough space
                    if requiredDigits <= spaceAfter:

                        ones = spaceAfter - requiredDigits

                        return (
                            num[:i]
                            + str(biggerDigit)
                            + '1' * ones
                            + ''.join(
                                d * c
                                for d, c in factors.items()
                            )
                        )

        # No answer with same length.
        # Create a number with one extra digit.
        factorCount = self.getFactorCount(primeCount)

        return (
            '1' * (
                len(num) + 1 - sum(factorCount.values())
            )
            + ''.join(
                d * c
                for d, c in factorCount.items()
            )
        )

    def getFactorCount(self, count):

        # 2^3 = 8
        count8, remaining2 = divmod(count[2], 3)

        # 3^2 = 9
        count9, count3 = divmod(count[3], 2)

        # 2^2 = 4
        count4, count2 = divmod(remaining2, 2)

        # 2 * 3 = 6
        if count2 == 1 and count3 == 1:
            count2 = 0
            count3 = 0
            count6 = 1
        else:
            count6 = 0

        # 3 * 4 = 12 -> 2 * 6
        if count3 == 1 and count4 == 1:
            count2 = 1
            count6 = 1
            count3 = 0
            count4 = 0

        return {
            '2': count2,
            '3': count3,
            '4': count4,
            '5': count[5],
            '6': count6,
            '7': count[7],
            '8': count8,
            '9': count9
        }
```
