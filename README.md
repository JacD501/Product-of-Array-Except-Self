# Product-of-Array-Except-Self

We already have the skills to do a medium Leetcode problem.  We are going to do Problem 238, Product of Array Except Self, also on the Blind 75 list.  The task is to write a function with the signature:

std::vector<int> productExceptSelf(const std::vector<int>& nums)
The goal is to return a std::vector result of the same size as nums such that result[i] is the product of all the integers in nums except for the ith one.  We will not call your function on an empty vector or a vector of size 1.  Your code can return an arbitrary vector in this case.

Examples:

1) If nums = {1, 2} then result = {2, 1}.

2) If nums = {2, 0, 3} then result = {0, 6, 0}.

3) If nums = {2, 4, 0, 5, 0} then result = {0, 0, 0, 0, 0}.
