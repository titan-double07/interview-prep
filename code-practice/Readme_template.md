# LeetCode Practice – JavaScript/TypeScript

This repository contains my solutions to selected LeetCode problems, solved in JavaScript/TypeScript.  
The goal is to build consistent problem-solving skills for technical interviews and strengthen data structures & algorithms knowledge.  

---

## 📂 Structure
- Each file = one problem solution (e.g., `two-sum.js`).
- Comments at the top of each file include:
  - Problem link
  - Approach explanation

---

## 📋 Problem Index

### Arrays & Hashmaps
1. [Two Sum](https://leetcode.com/problems/two-sum/) → [Solution](./two-sum.js)
2. [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) → [Solution](./best-time-to-buy-sell-stock.js)

### Strings
3. [Valid Anagram](https://leetcode.com/problems/valid-anagram/) → [Solution](./valid-anagram.js)

### Stacks
4. [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) → [Solution](./valid-parentheses.js)

### Linked Lists
5. [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) → [Solution](./merge-two-sorted-lists.js)

---

## 🚀 How I Practice
- Warm-up: 10–15 min on CodeWars/Exercism for syntax and speed.
- Main block: 1–2 LeetCode problems (Easy → Medium).
- Reflection: Note approach, challenges, and alternative solutions in code comments.

---

## 🎯 Goals
- Strengthen core problem-solving (arrays, strings, hashmaps).
- Build confidence for frontend developer interviews.
- Maintain consistency by committing solutions weekly.

/**
 * Problem: [Problem Title]
 * Link: [LeetCode URL]
 * Difficulty: [Easy | Medium | Hard]
 * Category: [Array | String | Stack | Linked List | Hashmap | etc.]
 * 
 * Approach:
 * - Step 1: [Brief description of first step]
 * - Step 2: [Brief description of next step]
 * - Step 3: [Any optimization or key idea]
 * 
 * Time Complexity: O(?) → [e.g., O(n), O(n log n)]
 * Space Complexity: O(?) → [e.g., O(1), O(n)]
 * 
 * Notes:
 * - [Optional: mention where you struggled or an alternative approach you found]
 */

// Example template for a problem solution file
/**
 * Problem: Two Sum
 * Link: https://leetcode.com/problems/two-sum/
 * Difficulty: Easy
 * Category: Array, Hashmap
 * 
 * Approach:
 * - Use a hashmap to store numbers and their indices.
 * - For each number, check if its complement exists in the map.
 * - If found, return the indices of the two numbers.
 * 
 * Time Complexity: O(n)
 * Space Complexity: O(n)
 * 
 * Notes:
 * - First tried brute force O(n^2), then optimized to hashmap O(n).
 */

function twoSum(nums, target) {
  const map = new Map();
  for (let i = 0; i < nums.length; i++) {
    let complement = target - nums[i];
    if (map.has(complement)) return [map.get(complement), i];
    map.set(nums[i], i);
  }
}
