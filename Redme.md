Longest Valid Parentheses

Problem Statement

In this problem, we are given a string containing only `'('` and `')'`. The task is to find the length of the longest valid parentheses substring.

Solution

I solved this problem using the stack approach. While traversing the string, I store the indices of opening brackets in the stack. Whenever a closing bracket is found, I remove the top element from the stack. If the stack becomes empty, I push the current index so that it can be used as the starting point for the next valid substring. Otherwise, I calculate the current valid length and update the maximum answer if needed.

This approach works in a single traversal of the string and handles all edge cases correctly.

Time Complexity

The time complexity of this solution is O(n) because the string is visited only once.

 Space Complexity

The space complexity is O(n) because a stack is used to store indices.

 Programming Language

Java

 File

`LongestValidParentheses.java`
