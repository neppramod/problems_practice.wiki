# Java Snippets
* [[Java Util|Java Util]]
* [[Nashorn Javascript|https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.2.3/11/Solution.java]]
    1. For more see [[Winterbe Java 8 Nashorn Tutorial|http://winterbe.com/posts/2014/04/05/java8-nashorn-tutorial/]]
* [[Integer Change Radix|https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.2.3/09/Solution.java]]
* [[StringBuilder char replace|https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.3.3/01-se/01-uva-00272-TEX_Quotes/Solution.java]]

# Disucssion about some algorithms
* [[Recursion|Recursion]] using subset problem (Combination)

    1.  Create a list only once, by making index reach to size of list
    2.  Recursively get the global list and loop through it and add current item to each items of the list to create a new list
    3.  Add the newely created list back to global list and return to the previous caller

* [[Another Recursion Solution using Permutation|https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.2.3/07/Solution.java]]

    1.  Start with full list and empty prefix
    2.  When the list becomes empty prefix is full (same size as original list), print the prefix  (Ordering matters)
    3.  At each stack frame (when the list is not empty), loop through each item of the list, create a new list without the current item in the list, but attach current item to suffix of prefix

* [[Another permutation/combination discussion|https://github.com/c4cheats/Competitive-Programming/wiki/Permutations-and-combinations]]

