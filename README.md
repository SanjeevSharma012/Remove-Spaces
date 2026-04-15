Remove Spaces in String (Java)
📌 Problem Statement

Given a string s, remove all extra spaces and return a new string without any spaces.

🚀 Approach
Use trim() to remove leading and trailing spaces.
Use split("\\s+") to break the string into words (handles multiple spaces).
Use String.join() to combine the words without spaces.
✅ Solution Code
class Solution {
    String removeSpaces(String s) {
        String[] words = s.trim().split("\\s+");
        return String.join("", words);
    }
}
🧠 Explanation
trim() → Removes spaces from start and end
split("\\s+") → Splits string by one or more spaces
String.join("", words) → Joins all words without spaces
🔥 Example
Input:
"  hello   world  "
Output:
"helloworld"
⏱️ Complexity Analysis
Time Complexity: O(n)
Space Complexity: O(n)
🎯 Alternative (Without join())
class Solution {
    String removeSpaces(String s) {
        String[] words = s.trim().split("\\s+");
        String result = "";
        for (String word : words) {
            result += word;
        }
        return result;
    }
}
⚠️ Notes
Using + in loop is less efficient (creates new strings repeatedly)
Prefer StringBuilder for better performance in real-world scenarios
💡 Optimized Alternative Using StringBuilder
class Solution {
    String removeSpaces(String s) {
        String[] words = s.trim().split("\\s+");
        StringBuilder sb = new StringBuilder();
        for (String word : words) {
            sb.append(word);
        }
        return sb.toString();
    }
}
📚 Summary
Best approach: split + join
Most optimized: StringBuilder
Handles multiple spaces efficiently

Author
Sanjeev Sharma
