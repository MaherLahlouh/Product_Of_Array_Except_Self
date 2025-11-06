Product of Array Except Self
Problem Statement
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

Constraints
The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer
Must run in O(n) time complexity
Cannot use division operation
Array length: 2 <= nums.length <= 10^5
Element values: -30 <= nums[i] <= 30
Result is guaranteed to fit in a 32-bit integer
Examples
Example 1


1
2
Input: nums = [1,2,3,4]
Output: [24,12,8,6]
Example 2


1
2
Input: nums = [-1,1,0,-3,3]
Output: [0,0,9,0,0]
Approach
Intuition
The key insight is to recognize that the product of all elements except nums[i] can be broken down into:

Product of all elements to the left of index i
Product of all elements to the right of index i
The final result is the product of these two values.

Algorithm
Left Pass: Create an array where each element contains the product of all elements to its left
Right Pass: Traverse from right to left, maintaining a running product of elements to the right, and multiply it with the corresponding left product
Step-by-step Process
For nums = [1,2,3,4]:

Left Products:

left[0] = 1 (no elements to the left)
left[1] = 1 (product of elements left of index 1)
left[2] = 1 * 2 = 2
left[3] = 1 * 2 * 3 = 6
Right Products (calculated on-the-fly):

Start with right_product = 1
result[3] = left[3] * right_product = 6 * 1 = 6, then right_product *= nums[3] = 4
result[2] = left[2] * right_product = 2 * 4 = 8, then right_product *= nums[2] = 12
result[1] = left[1] * right_product = 1 * 12 = 12, then right_product *= nums[1] = 24
result[0] = left[0] * right_product = 1 * 24 = 24
Solution
python


1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
⌄
⌄
⌄
def productExceptSelf(nums):
n = len(nums)
result = [1] * n

    # First pass: calculate left products
    for i in range(1, n):
        result[i] = result[i - 1] * nums[i - 1]
    
    # Second pass: multiply by right products
    right_product = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_product
        right_product *= nums[i]
    
    return result
Complexity Analysis
Time Complexity: O(n) - We make exactly two passes through the array
Space Complexity: O(1) - Only using the output array and a constant amount of extra space (not counting the output array as per problem constraints)
Edge Cases Handled
Arrays containing zero: The algorithm naturally handles zeros since it doesn't use division
Negative numbers: Works correctly with negative values
Single zero: Results in all zeros except at the zero's position
Multiple zeros: Results in all zeros
Follow-up Achievement
This solution achieves O(1) extra space complexity by:

Using the output array to store intermediate left products
Using a single variable to track the running right product
Avoiding any additional arrays or data structures
Key Takeaways
Prefix/Suffix Product Pattern: This problem demonstrates a classic technique of using prefix and suffix products
Space Optimization: Shows how to reuse the output array for intermediate calculations
Division-Free Solution: Essential when dealing with zeros or when division is prohibited
Two-Pass Strategy: Many array problems can be solved efficiently with multiple passes rather than trying to solve everything in one pass