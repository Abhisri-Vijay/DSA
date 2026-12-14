Problem 1: First Unique Character in a String
Problem: Find the index of the first non-repeating character in a given string. If no unique character exists, return -1.
Approach:
Create an integer array of size 26 to count character frequencies.
Traverse the string and count each character.
Traverse the string again.
Return the index of the first character whose frequency is 1.
If no unique character is found, return -1.
Language: Java 
Time Complexity: O(n) 
Space Complexity: O(1) 
Platform: LeetCode

Sample Input and Output

Example 1:
- Input: `s = "leetcode"`
- Output: `0`
- Explanation: First unique character is `l` at index 0.

Example 2:
- Input: `s = "loveleetcode"`
- Output: `2`
- Explanation: First unique character is `v` at index 2.
