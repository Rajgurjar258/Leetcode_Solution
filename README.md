LeetCode Solutions — Topic Wise (C++)

Solving LeetCode problems daily in C++, organized by topic.

Each solution includes time & space complexity and a short explanation.


Progress

TopicSolvedArrays & Hashing0Two Pointers0Sliding Window0Stack0Binary Search0Linked List0Trees0Graphs0Dynamic Programming0Greedy0Total0


Folder Structure

leetcode-solutions/
├── README.md
├── 01-arrays-hashing/
│   ├── 0001-two-sum.cpp
│   └── 0049-group-anagrams.cpp
├── 02-two-pointers/
│   ├── 0125-valid-palindrome.cpp
│   └── 0167-two-sum-ii.cpp
├── 03-sliding-window/
│   └── 0003-longest-substring.cpp
├── 04-stack/
│   └── 0020-valid-parentheses.cpp
├── 05-binary-search/
│   └── 0704-binary-search.cpp
├── 06-linked-list/
│   └── 0206-reverse-linked-list.cpp
├── 07-trees/
│   └── 0104-max-depth-binary-tree.cpp
├── 08-graphs/
│   └── 0200-number-of-islands.cpp
├── 09-dynamic-programming/
│   └── 0070-climbing-stairs.cpp
└── 10-greedy/
    └── 0455-assign-cookies.cpp



Solution Template

/*
 * Problem   : Two Sum
 * Number    : #1
 * Topic     : Arrays & Hashing
 * Difficulty: Easy
 * Link      : https://leetcode.com/problems/two-sum/
 * Time      : O(n)
 * Space     : O(n)
 *
 * Approach  :
 * Use a hash map to store each number and its index.
 * For each element, check if (target - num) already exists.
 */

#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> seen;
        for (int i = 0; i < nums.size(); i++) {
            int diff = target - nums[i];
            if (seen.count(diff)) return {seen[diff], i};
            seen[nums[i]] = i;
        }
        return {};
    }
};





Problem Index

01 — Arrays & Hashing

#ProblemDifficultySolutionTimeSpace1Two SumEasyC++O(n)O(n)

02 — Two Pointers

#ProblemDifficultySolutionTimeSpace-Coming soon----

03 — Sliding Window

#ProblemDifficultySolutionTimeSpace-Coming soon----

04 — Stack

#ProblemDifficultySolutionTimeSpace-Coming soon----

05 — Binary Search

#ProblemDifficultySolutionTimeSpace-Coming soon----

06 — Linked List

#ProblemDifficultySolutionTimeSpace-Coming soon----

07 — Trees

#ProblemDifficultySolutionTimeSpace-Coming soon----

08 — Graphs

#ProblemDifficultySolutionTimeSpace-Coming soon----

09 — Dynamic Programming

#ProblemDifficultySolutionTimeSpace-Coming soon----

10 — Greedy

#ProblemDifficultySolutionTimeSpace-Coming soon----


How to Run Locally

bash# Clone the repo
git clone https://github.com/YOUR_USERNAME/leetcode-solutions.git
cd leetcode-solutions

# Compile any solution
g++ 01-arrays-hashing/0001-two-sum.cpp -o solution
./solution


About Me


Computer Science student
Practicing DSA daily for technical interviews
Connect: LinkedIn | GitHub



Updated regularly — one problem at a time.
