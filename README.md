# Longest-Palindrome
409. Longest Palindrome Solved Easy Topics premium lock icon Companies Given a string s which consists of lowercase or uppercase letters, return the length of the longest palindrome that can be built with those letters.  Letters are case sensitive, for example, "Aa" is not considered a palindrome.

Code:
class Solution {
    public int longestPalindrome(String s) {
        HashMap<Character, Integer> map = new HashMap<>();
        for (char c : s.toCharArray()) {
            map.put(c, map.getOrDefault(c, 0) + 1);
        }
        int length = 0;
        boolean oddFound = false;
        for (int freq : map.values()) {
            if (freq % 2 == 0) {
                length += freq;  
            } else {
                length += freq - 1; 
                oddFound = true;   
            }
        }
        if (oddFound) {
            length += 1;
        }
        return length;
    }
}
